# Mini ERP System

## 1. Business Requirements
Q1.
1. aku ingin menyelesaikan masakah human error yang sering terjadi pada pekerjaan manual
2. menjadikan suatu data akurat dengan waktu yang dibuat
3. manage money dan report lebih efisien
4. menghubungkan banyak data sehingga bisnis lebih mudah di manage

## 2. User Roles
Q2.
Selain Admin, Warehouse Staff, dan Manager, tambahkan Procurement / Purchasing.
- Kenapa perlu? Biar orang yang beli barang ke vendor (dan urus budget/uang di poin 3) beda dengan orang yang hitung fisik barang masuk/keluar di gudang. Ini juga mencegah satu orang bisa bikin order sekaligus meloloskan stok masuk tanpa kontrol.

## 3. Core Modules
Q3.
Modul inti yang masuk akal:
1. Auth & RBAC — user, role, permission.
2. Master Data — produk, gudang, vendor.
3. Purchasing (PO) — pengajuan pembelian, status draft/approved, budget order.
4. Inventory & Stock Ledger — saldo stok per gudang + catatan mutasi barang.
5. Reporting & Audit Log — rekap stok/biaya + jejak siapa mengubah apa dan kapan (menjawab poin 2 & 3).
Alur dependensi:
- Auth dipakai semua modul.
- Master Data harus ada dulu sebelum Purchasing dan Inventory jalan (PO dan stok butuh referensi produk & gudang).
- Purchasing yang sudah approved memicu penambahan di Inventory.
- Inventory & Purchasing menyuplai data ke Reporting & Audit Log.

## 4. Business Rules
Q4. 
1. BR-001: Stok per produk per gudang tidak boleh kurang dari 0 (stock >= 0).
2. BR-002: Mutasi stok (stock movement) bersifat append-only—tidak boleh di-UPDATE atau dihapus sembarangan, koreksi harus lewat transaksi penyesuaian baru.
3. BR-003: Purchase Order hanya bisa memicu stock-in pembelian setelah statusnya APPROVED oleh Manager.
4. BR-004: Setiap perubahan data krusial (stok, PO, harga) wajib mencatat actor_id, action, dan timestamp (menjaga akurasi waktu & jejak audit).
5. BR-005: Pemindahan stok antar-gudang harus dieksekusi dalam satu transaksi atomik (kurang di gudang asal dan tambah di gudang tujuan harus sukses bareng atau gagal semua).

## 5. Technical Constraints
Q5. 
Concurrent Transactions (Race Condition): Dua warehouse staff memotong stok barang yang sama secara bersamaan (misal sisa 10 unit, masing-masing ambil 7). Tanpa penguncian yang tepat di database, keduanya bisa membaca stok yang sama lalu menimpa hasil update sehingga stok jadi minus atau lost update.

Database Consistency: Satu alur bisnis bisa menyentuh banyak tabel atau mutasi (misal pemotongan stok, pencatatan stock movement, atau transfer antar-gudang). Jika gagal di tengah jalan tanpa transaksi atomik, data antar-tabel atau saldo dengan riwayat mutasi bisa tidak sinkron.

Authorization & Workflow Enforcement: Hak akses per role serta transisi status (misal PO belum approved tetapi dipaksa masuk ke stok, atau staff memanggil endpoint approval) harus dijaga ketat di lapisan backend agar tidak ada celah manipulasi data.


## 6. Database Design

### 6.1 Entities

Berikut 13 entitas relasional (PostgreSQL) yang dirancang untuk mendukung kebutuhan sistem (multi-gudang, separation of duties, partial goods receipt, append-only stock ledger, atomic transfer, dan audit trail):

1. **`Role` (`roles`)** — Master peran pengguna untuk RBAC dan separation of duties.
   - `id` (UUID, PK)
   - `name` (VARCHAR, UNIQUE, NOT NULL — `ADMIN`, `MANAGER`, `PROCUREMENT`, `WAREHOUSE_STAFF`)
   - `description` (TEXT)
   - `created_at` (TIMESTAMPTZ, NOT NULL)

2. **`User` (`users`)** — Akun pengguna sistem (admin, manager, procurement staff, warehouse staff).
   - `id` (UUID, PK)
   - `role_id` (UUID, FK -> `roles.id`, NOT NULL)
   - `full_name` (VARCHAR, NOT NULL)
   - `email` (VARCHAR, UNIQUE, NOT NULL)
   - `password_hash` (VARCHAR, NOT NULL)
   - `is_active` (BOOLEAN, DEFAULT `true`, NOT NULL)
   - `created_at` (TIMESTAMPTZ, NOT NULL)
   - `updated_at` (TIMESTAMPTZ, NOT NULL)

3. **`Vendor` (`vendors`)** — Master data supplier/pemasok barang.
   - `id` (UUID, PK)
   - `code` (VARCHAR, UNIQUE, NOT NULL)
   - `name` (VARCHAR, NOT NULL)
   - `contact_email` (VARCHAR)
   - `phone` (VARCHAR)
   - `address` (TEXT)
   - `is_active` (BOOLEAN, DEFAULT `true`, NOT NULL)
   - `created_at` (TIMESTAMPTZ, NOT NULL)
   - `updated_at` (TIMESTAMPTZ, NOT NULL)

4. **`Warehouse` (`warehouses`)** — Master lokasi gudang penyimpanan barang.
   - `id` (UUID, PK)
   - `code` (VARCHAR, UNIQUE, NOT NULL)
   - `name` (VARCHAR, NOT NULL)
   - `location` (TEXT)
   - `is_active` (BOOLEAN, DEFAULT `true`, NOT NULL)
   - `created_at` (TIMESTAMPTZ, NOT NULL)
   - `updated_at` (TIMESTAMPTZ, NOT NULL)

5. **`Product` (`products`)** — Master katalog produk (tanpa kolom jumlah stok).
   - `id` (UUID, PK)
   - `sku` (VARCHAR, UNIQUE, NOT NULL)
   - `name` (VARCHAR, NOT NULL)
   - `description` (TEXT)
   - `unit` (VARCHAR, NOT NULL — mis. `pcs`, `unit`, `box`, `kg`, `liter`, `meter`)
   - `allow_decimal` (BOOLEAN, DEFAULT `false`, NOT NULL — `false` untuk unit diskrit seperti `pcs`/`unit`, `true` untuk `kg`/`liter`/`meter`)
   - `base_price` (NUMERIC(15, 2), NOT NULL, `CHECK (base_price >= 0)`)
   - `min_stock_threshold` (NUMERIC(15, 4), DEFAULT `0`, NOT NULL, `CHECK (min_stock_threshold >= 0)`)
   - `is_active` (BOOLEAN, DEFAULT `true`, NOT NULL)
   - `created_at` (TIMESTAMPTZ, NOT NULL)
   - `updated_at` (TIMESTAMPTZ, NOT NULL)

6. **`InventoryStock` (`inventory_stocks`)** — *Stock Balance* terkini untuk setiap kombinasi unik produk dan gudang.
   - `id` (UUID, PK)
   - `warehouse_id` (UUID, FK -> `warehouses.id`, NOT NULL)
   - `product_id` (UUID, FK -> `products.id`, NOT NULL)
   - `quantity_on_hand` (NUMERIC(15, 4), DEFAULT `0`, NOT NULL, `CHECK (quantity_on_hand >= 0)`)
   - `updated_at` (TIMESTAMPTZ, NOT NULL)
   - Constraint: `UNIQUE (warehouse_id, product_id)`

7. **`PurchaseOrder` (`purchase_orders`)** — Header dokumen pesanan pembelian ke vendor.
   - `id` (UUID, PK)
   - `po_number` (VARCHAR, UNIQUE, NOT NULL)
   - `vendor_id` (UUID, FK -> `vendors.id`, NOT NULL)
   - `target_warehouse_id` (UUID, FK -> `warehouses.id`, NOT NULL)
   - `created_by` (UUID, FK -> `users.id`, NOT NULL — Procurement Staff)
   - `approved_by` (UUID, FK -> `users.id`, NULLABLE — Manager)
   - `status` (ENUM/VARCHAR, NOT NULL — `DRAFT`, `SUBMITTED`, `APPROVED`, `PARTIALLY_RECEIVED`, `COMPLETED`, `REJECTED`, `CANCELLED`)
   - `total_amount` (NUMERIC(15, 2), DEFAULT `0`, NOT NULL, `CHECK (total_amount >= 0)`)
   - `approved_at` (TIMESTAMPTZ, NULLABLE)
   - `created_at` (TIMESTAMPTZ, NOT NULL)
   - `updated_at` (TIMESTAMPTZ, NOT NULL)
   - Constraint: `UNIQUE (id, target_warehouse_id)` (untuk menegakkan konsistensi warehouse di `goods_receipts` via composite FK)

8. **`PurchaseOrderItem` (`purchase_order_items`)** — Detail baris produk pada sebuah Purchase Order.
   - `id` (UUID, PK)
   - `purchase_order_id` (UUID, FK -> `purchase_orders.id`, NOT NULL)
   - `product_id` (UUID, FK -> `products.id`, NOT NULL)
   - `quantity_ordered` (NUMERIC(15, 4), NOT NULL, `CHECK (quantity_ordered > 0)`)
   - `unit_price` (NUMERIC(15, 2), NOT NULL, `CHECK (unit_price >= 0)`)
   - `quantity_received` (NUMERIC(15, 4), DEFAULT `0`, NOT NULL, `CHECK (quantity_received >= 0 AND quantity_received <= quantity_ordered)`)
   - Constraint: `UNIQUE (purchase_order_id, product_id)`

9. **`GoodsReceipt` (`goods_receipts`)** — Header Goods Receipt Note (GRN) sebagai bukti pemeriksaan & penerimaan fisik barang di gudang dari PO yang sudah approved.
   - `id` (UUID, PK)
   - `grn_number` (VARCHAR, UNIQUE, NOT NULL)
   - `purchase_order_id` (UUID, FK -> `purchase_orders.id`, NOT NULL)
   - `warehouse_id` (UUID, FK -> `warehouses.id`, NOT NULL)
   - `received_by` (UUID, FK -> `users.id`, NOT NULL — Warehouse Staff)
   - `received_at` (TIMESTAMPTZ, NOT NULL)
   - `notes` (TEXT)
   - `created_at` (TIMESTAMPTZ, NOT NULL)
   - Constraint: `FOREIGN KEY (purchase_order_id, warehouse_id) REFERENCES purchase_orders(id, target_warehouse_id)` (menjamin gudang penerimaan selalu sama dengan gudang tujuan PO)

10. **`GoodsReceiptItem` (`goods_receipt_items`)** — Detail jumlah fisik barang yang benar-benar diterima per item pada GRN (mendukung *partial delivery*). Kolom `product_id` dihilangkan untuk mencegah inkonsistensi; identitas produk diambil dari `po_item_id -> purchase_order_items.product_id`.
    - `id` (UUID, PK)
    - `goods_receipt_id` (UUID, FK -> `goods_receipts.id`, NOT NULL)
    - `po_item_id` (UUID, FK -> `purchase_order_items.id`, NOT NULL)
    - `quantity_received` (NUMERIC(15, 4), NOT NULL, `CHECK (quantity_received > 0)`)
    - `condition_notes` (TEXT)
    - Constraint: `UNIQUE (goods_receipt_id, po_item_id)`

11. **`StockTransfer` (`stock_transfers`)** — Dokumen perpindahan stok antar-gudang dalam satu transaksi atomik (BR-005).
    - `id` (UUID, PK)
    - `transfer_number` (VARCHAR, UNIQUE, NOT NULL)
    - `from_warehouse_id` (UUID, FK -> `warehouses.id`, NOT NULL)
    - `to_warehouse_id` (UUID, FK -> `warehouses.id`, NOT NULL)
    - `product_id` (UUID, FK -> `products.id`, NOT NULL)
    - `quantity` (NUMERIC(15, 4), NOT NULL, `CHECK (quantity > 0)`)
    - `created_by` (UUID, FK -> `users.id`, NOT NULL)
    - `notes` (TEXT)
    - `created_at` (TIMESTAMPTZ, NOT NULL)
    - Constraint: `CHECK (from_warehouse_id <> to_warehouse_id)`

12. **`StockMovement` (`stock_movements`)** — *Append-only Stock Ledger* yang merekam seluruh riwayat mutasi stok. Tidak boleh di-`UPDATE` atau `DELETE`. Menggunakan *explicit nullable Foreign Keys (Exclusive Arc)* alih-alih polymorphic `reference_type`/`reference_id` agar referential integrity terjaga di level PostgreSQL.
    - `id` (UUID, PK)
    - `warehouse_id` (UUID, FK -> `warehouses.id`, NOT NULL)
    - `product_id` (UUID, FK -> `products.id`, NOT NULL)
    - `movement_type` (ENUM/VARCHAR, NOT NULL — `PURCHASE_IN`, `TRANSFER_OUT`, `TRANSFER_IN`, `ADJUSTMENT_IN`, `ADJUSTMENT_OUT`, `STOCK_OUT`)
    - `quantity_delta` (NUMERIC(15, 4), NOT NULL, `CHECK (quantity_delta <> 0)` — positif untuk masuk, negatif untuk keluar)
    - `balance_after` (NUMERIC(15, 4), NOT NULL, `CHECK (balance_after >= 0)` — snapshot saldo setelah mutasi)
    - `goods_receipt_item_id` (UUID, FK -> `goods_receipt_items.id`, NULLABLE)
    - `stock_transfer_id` (UUID, FK -> `stock_transfers.id`, NULLABLE)
    - `created_by` (UUID, FK -> `users.id`, NOT NULL)
    - `notes` (TEXT)
    - `created_at` (TIMESTAMPTZ, NOT NULL)
    - Constraint (*Exclusive Arc*):
      - `PURCHASE_IN` wajib mengisi `goods_receipt_item_id` (`stock_transfer_id IS NULL`).
      - `TRANSFER_OUT` / `TRANSFER_IN` wajib mengisi `stock_transfer_id` (`goods_receipt_item_id IS NULL`).
      - `ADJUSTMENT_IN` / `ADJUSTMENT_OUT` / `STOCK_OUT` memiliki keduanya `NULL` dan wajib mengisi `notes` sebagai alasan mutasi.

13. **`AuditLog` (`audit_logs`)** — Jejak audit sistem (terpisah dari *Reporting*) untuk merekam perubahan data krusial dan aksi sensitif.
    - `id` (UUID, PK)
    - `actor_id` (UUID, FK -> `users.id`, NOT NULL)
    - `entity_type` (VARCHAR, NOT NULL — mis. `PurchaseOrder`, `GoodsReceipt`, `StockTransfer`, `InventoryStock`, `Product`)
    - `entity_id` (UUID, NOT NULL)
    - `action` (VARCHAR, NOT NULL — mis. `CREATE`, `APPROVE`, `REJECT`, `RECEIVE_GOODS`, `TRANSFER`, `ADJUST`)
    - `old_values` (JSONB, NULLABLE)
    - `new_values` (JSONB, NULLABLE)
    - `created_at` (TIMESTAMPTZ, NOT NULL)

### 6.2 Relationships

**Relasi One-to-Many (1 : N):**
```text
Role 1 ---- N User

User 1 ---- N PurchaseOrder (sebagai created_by / Procurement)
User 1 ---- N PurchaseOrder (sebagai approved_by / Manager)
User 1 ---- N GoodsReceipt (sebagai received_by / Warehouse Staff)
User 1 ---- N StockTransfer (sebagai created_by)
User 1 ---- N StockMovement (sebagai created_by)
User 1 ---- N AuditLog (sebagai actor_id)

Vendor 1 ---- N PurchaseOrder
Warehouse 1 ---- N PurchaseOrder (target_warehouse_id)
Warehouse 1 ---- N GoodsReceipt
Warehouse 1 ---- N StockTransfer (from_warehouse_id)
Warehouse 1 ---- N StockTransfer (to_warehouse_id)
Warehouse 1 ---- N InventoryStock
Warehouse 1 ---- N StockMovement

Product 1 ---- N InventoryStock
Product 1 ---- N StockTransfer
Product 1 ---- N StockMovement
Product 1 ---- N PurchaseOrderItem

PurchaseOrder 1 ---- N PurchaseOrderItem
PurchaseOrder 1 ---- N GoodsReceipt
PurchaseOrderItem 1 ---- N GoodsReceiptItem

GoodsReceipt 1 ---- N GoodsReceiptItem
GoodsReceiptItem 1 ---- N StockMovement
StockTransfer 1 ---- N StockMovement (sepasang TRANSFER_OUT dan TRANSFER_IN)
```

**Relasi Many-to-Many (M : N) via Tabel Penghubung / Junction:**
```text
PurchaseOrder M ---- N Product            (melalui PurchaseOrderItem)
GoodsReceipt  M ---- N PurchaseOrderItem  (melalui GoodsReceiptItem; produk dirujuk via PurchaseOrderItem)
Warehouse     M ---- N Product            (melalui InventoryStock untuk saldo terkini)
```

### 6.3 Data Integrity Rules

1. **Bagaimana menyimpan stok produk agar setiap gudang memiliki jumlah stok sendiri?**
   - Stok per gudang disimpan di tabel **`InventoryStock` (`inventory_stocks`)** dengan *composite unique key* `(warehouse_id, product_id)` dan kolom `quantity_on_hand` (`NUMERIC(15, 4)`, `CHECK (quantity_on_hand >= 0)`).
   - Untuk mencegah race condition saat baris `(warehouse_id, product_id)` belum ada ketika dua transaksi masuk berjalan bersamaan, backend menjalankan pola **UPSERT + Row Lock** dalam satu transaksi:
     1. `INSERT INTO inventory_stocks (warehouse_id, product_id, quantity_on_hand) VALUES (...) ON CONFLICT (warehouse_id, product_id) DO NOTHING`
     2. `SELECT ... FROM inventory_stocks WHERE warehouse_id = $1 AND product_id = $2 FOR UPDATE`
     3. Update `quantity_on_hand` dan insert `StockMovement`.

2. **Apakah tabel `StockMovement` cukup untuk mengetahui stok terkini, atau membutuhkan tabel tambahan? Mengapa?**
   - Tidak cukup untuk kebutuhan operasional real-time; **diperlukan dua tabel yang saling melengkapi**:
     - **`StockMovement` (Stock Ledger)**: bersifat *append-only* sebagai catatan histori transaksi yang bisa diaudit. Mengandalkan `SUM(quantity_delta)` setiap kali cek stok akan makin lambat (`O(N)`).
     - **`InventoryStock` (Stock Balance)**: menyimpan saldo terkini secara materialized per `(warehouse_id, product_id)` untuk read `O(1)`, *row-level locking* (`SELECT ... FOR UPDATE`), serta penegakan `CHECK (quantity_on_hand >= 0)` di level database.
   - Keduanya selalu diperbarui bersama dalam **satu database transaction atomik**.

3. **Jika satu Purchase Order memiliki 10 jenis produk, bagaimana struktur relasi database yang tepat?**
   - Menggunakan pola **Header–Detail** untuk memecah relasi Many-to-Many antara `PurchaseOrder` dan `Product`:
     - **1 baris di `PurchaseOrder`** menyimpan metadata transaksi (nomor PO, vendor, gudang tujuan, pembuat, penyetuju, status, total nilai).
     - **10 baris di `PurchaseOrderItem`** merujuk ke `purchase_order_id` yang sama (`UNIQUE (purchase_order_id, product_id)`).
   - **Refinement Konsistensi PO & Goods Receipt:**
     - **Menghilangkan `product_id` redundan pada `GoodsReceiptItem`**: item GRN cukup merujuk ke `po_item_id`, sehingga tidak mungkin terjadi penerimaan produk yang berbeda dengan baris PO-nya.
     - **Total received tidak boleh melebihi ordered**: selain constraint `CHECK (quantity_received >= 0 AND quantity_received <= quantity_ordered)` pada `PurchaseOrderItem`, saat memproses GRN backend mengunci baris `PurchaseOrderItem` (`SELECT ... FOR UPDATE`), memvalidasi `po_item.quantity_received + grn_item.quantity_received <= po_item.quantity_ordered`, lalu mengakumulasi `quantity_received` secara atomik. Hanya PO berstatus `APPROVED` atau `PARTIALLY_RECEIVED` yang dapat menerima GRN.
     - **Konsistensi warehouse PO dan GRN**: `GoodsReceipt` hanya boleh mencatat penerimaan pada gudang tujuan PO (`goods_receipts.warehouse_id = purchase_orders.target_warehouse_id`), yang dijaga di level aplikasi dan ditegakkan di PostgreSQL melalui composite FK `(purchase_order_id, warehouse_id) -> purchase_orders(id, target_warehouse_id)`.

4. **Keputusan Desain Stok: Tidak Menyimpan Stok di Tabel `Product` (Bonus Challenge)**
   - Jumlah stok **tidak boleh** disimpan langsung di tabel `Product`, melainkan di tabel tersendiri `InventoryStock` per `(warehouse_id, product_id)` agar mendukung multi-gudang secara normal (1NF/3NF), menghindari perubahan skema saat gudang bertambah, serta mencegah *row lock contention* pada tabel master `Product`.

5. **Tipe Data Kuantitas (`NUMERIC(15, 4)`) & Strategi Referensi `StockMovement`**
   - **Kuantitas menggunakan `NUMERIC(15, 4)`** (bukan `INTEGER`) agar sistem mendukung baik barang diskrit (`pcs`, `unit`) maupun barang pecahan (`kg`, `liter`, `meter`). Produk memiliki flag `allow_decimal` sehingga validasi aplikasi menolak angka desimal pada unit diskrit dan membatasi skala desimal sesuai aturan unit.
   - **Polymorphic reference diganti Exclusive Arc FK** pada `StockMovement` (`goods_receipt_item_id` dan `stock_transfer_id` nullable dengan `CHECK` constraint sesuai `movement_type`) sehingga PostgreSQL menjamin keutuhan foreign key tanpa risiko *orphan reference_id*.