1. roles
- `id` (UUID, PK)
- `name` (VARCHAR, UNIQUE, NOT NULL — `ADMIN`, `MANAGER`, `PROCUREMENT`, `WAREHOUSE_STAFF`)
- `description` (TEXT)
- `created_at` (TIMESTAMPTZ, NOT NULL)

2. users
- `id` (UUID, PK)
- `role_id` (UUID, FK -> `roles.id`, NOT NULL)
- `full_name` (VARCHAR, NOT NULL)
- `email` (VARCHAR, UNIQUE, NOT NULL)
- `password_hash` (VARCHAR, NOT NULL)
- `is_active` (BOOLEAN, DEFAULT `true`, NOT NULL)
- `created_at` (TIMESTAMPTZ, NOT NULL)
- `updated_at` (TIMESTAMPTZ, NOT NULL)

3. vendors
   - `id` (UUID, PK)
   - `code` (VARCHAR, UNIQUE, NOT NULL)
   - `name` (VARCHAR, NOT NULL)
   - `contact_email` (VARCHAR)
   - `phone` (VARCHAR)
   - `address` (TEXT)
   - `is_active` (BOOLEAN, DEFAULT `true`, NOT NULL)
   - `created_at` (TIMESTAMPTZ, NOT NULL)
   - `updated_at` (TIMESTAMPTZ, NOT NULL)


4. warehouses
   - `id` (UUID, PK)
   - `code` (VARCHAR, UNIQUE, NOT NULL)
   - `name` (VARCHAR, NOT NULL)
   - `location` (TEXT)
   - `is_active` (BOOLEAN, DEFAULT `true`, NOT NULL)
   - `created_at` (TIMESTAMPTZ, NOT NULL)
   - `updated_at` (TIMESTAMPTZ, NOT NULL)

5. products
   - `id` (UUID, PK)
   - `sku` (VARCHAR, UNIQUE, NOT NULL)
   - `name` (VARCHAR, NOT NULL)
   - `description` (TEXT)
   - `unit` (VARCHAR, NOT NULL — mis. `pcs`, `unit`, `box`)
   - `base_price` (NUMERIC(15, 2), NOT NULL, `CHECK (base_price >= 0)`)
   - `min_stock_threshold` (INTEGER, DEFAULT `0`, NOT NULL, `CHECK (min_stock_threshold >= 0)`)
   - `is_active` (BOOLEAN, DEFAULT `true`, NOT NULL)
   - `created_at` (TIMESTAMPTZ, NOT NULL)
   - `updated_at` (TIMESTAMPTZ, NOT NULL)

6. inventory_stocks
   - `id` (UUID, PK)
   - `warehouse_id` (UUID, FK -> `warehouses.id`, NOT NULL)
   - `product_id` (UUID, FK -> `products.id`, NOT NULL)
   - `quantity_on_hand` (INTEGER, DEFAULT `0`, NOT NULL, `CHECK (quantity_on_hand >= 0)`)
   - `updated_at` (TIMESTAMPTZ, NOT NULL)
   - Constraint: `UNIQUE (warehouse_id, product_id)`

7. purchase_orders 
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


8. purchase_order_items
   - `id` (UUID, PK)
   - `purchase_order_id` (UUID, FK -> `purchase_orders.id`, NOT NULL)
   - `product_id` (UUID, FK -> `products.id`, NOT NULL)
   - `quantity_ordered` (INTEGER, NOT NULL, `CHECK (quantity_ordered > 0)`)
   - `unit_price` (NUMERIC(15, 2), NOT NULL, `CHECK (unit_price >= 0)`)
   - `quantity_received` (INTEGER, DEFAULT `0`, NOT NULL, `CHECK (quantity_received >= 0 AND quantity_received <= quantity_ordered)`)
   - Constraint: `UNIQUE (purchase_order_id, product_id)`

9. good_receipts
   - `id` (UUID, PK)
   - `grn_number` (VARCHAR, UNIQUE, NOT NULL)
   - `purchase_order_id` (UUID, FK -> `purchase_orders.id`, NOT NULL)
   - `warehouse_id` (UUID, FK -> `warehouses.id`, NOT NULL)
   - `received_by` (UUID, FK -> `users.id`, NOT NULL — Warehouse Staff)
   - `received_at` (TIMESTAMPTZ, NOT NULL)
   - `notes` (TEXT)
   - `created_at` (TIMESTAMPTZ, NOT NULL)

10. good_receipt_items
    - `id` (UUID, PK)
    - `goods_receipt_id` (UUID, FK -> `goods_receipts.id`, NOT NULL)
    - `po_item_id` (UUID, FK -> `purchase_order_items.id`, NOT NULL)
    - `product_id` (UUID, FK -> `products.id`, NOT NULL)
    - `quantity_received` (INTEGER, NOT NULL, `CHECK (quantity_received > 0)`)
    - `condition_notes` (TEXT)

   11. stock_movements
       - `id` (UUID, PK)
    - `warehouse_id` (UUID, FK -> `warehouses.id`, NOT NULL)
    - `product_id` (UUID, FK -> `products.id`, NOT NULL)
    - `movement_type` (ENUM/VARCHAR, NOT NULL — `PURCHASE_IN`, `TRANSFER_OUT`, `TRANSFER_IN`, `ADJUSTMENT_IN`, `ADJUSTMENT_OUT`, `STOCK_OUT`)
    - `quantity_delta` (INTEGER, NOT NULL, `CHECK (quantity_delta <> 0)` — positif untuk masuk, negatif untuk keluar)
    - `balance_after` (INTEGER, NOT NULL, `CHECK (balance_after >= 0)` — snapshot saldo setelah mutasi)
    - `reference_type` (VARCHAR, NOT NULL — `GOODS_RECEIPT`, `TRANSFER`, `ADJUSTMENT`, `ISSUE`)
    - `reference_id` (UUID, NOT NULL — ID dokumen sumber atau `transfer_group_id` untuk pasangan `TRANSFER_OUT`/`TRANSFER_IN`)
    - `created_by` (UUID, FK -> `users.id`, NOT NULL)
    - `notes` (TEXT)
    - `created_at` (TIMESTAMPTZ, NOT NULL)

    12. audit_logs
        - `id` (UUID, PK)
    - `actor_id` (UUID, FK -> `users.id`, NOT NULL)
    - `entity_type` (VARCHAR, NOT NULL — mis. `PurchaseOrder`, `GoodsReceipt`, `InventoryStock`, `Product`)
    - `entity_id` (UUID, NOT NULL)
    - `action` (VARCHAR, NOT NULL — mis. `CREATE`, `APPROVE`, `REJECT`, `RECEIVE_GOODS`, `TRANSFER`, `ADJUST`)
    - `old_values` (JSONB, NULLABLE)
    - `new_values` (JSONB, NULLABLE)
    - `created_at` (TIMESTAMPTZ, NOT NULL)



One to Many-
Role 1 ---- N User

User 1 ---- N PurchaseOrder (sebagai created_by / Procurement)
User 1 ---- N PurchaseOrder (sebagai approved_by / Manager)
User 1 ---- N GoodsReceipt (sebagai received_by / Warehouse Staff)
User 1 ---- N StockMovement (sebagai created_by)
User 1 ---- N AuditLog (sebagai actor_id)

Vendor 1 ---- N PurchaseOrder
Warehouse 1 ---- N PurchaseOrder (target_warehouse_id)
Warehouse 1 ---- N GoodsReceipt
Warehouse 1 ---- N InventoryStock
Warehouse 1 ---- N StockMovement

Product 1 ---- N InventoryStock
Product 1 ---- N StockMovement

PurchaseOrder 1 ---- N PurchaseOrderItem
PurchaseOrder 1 ---- N GoodsReceipt
PurchaseOrderItem 1 ---- N GoodsReceiptItem

GoodsReceipt 1 ---- N GoodsReceiptItem
Product 1 ---- N PurchaseOrderItem
Product 1 ---- N GoodsReceiptItem

Many to Many-
PurchaseOrder M ---- N Product       (melalui PurchaseOrderItem)
GoodsReceipt  M ---- N Product       (melalui GoodsReceiptItem)
Warehouse     M ---- N Product       (melalui InventoryStock untuk saldo terkini)

Data integrity-
1. Stok disimpan di tabel tersendiri, misalnya InventoryStock, yang isinya menghubungkan warehouse_id dan product_id beserta kolom quantity_on_hand. Supaya tidak ada data ganda untuk produk dan gudang yang sama, pasang constraint UNIQUE(warehouse_id, product_id), lalu tambahkan CHECK (quantity_on_hand >= 0) agar stok tidak pernah minus. Dengan begitu, tiap produk punya baris saldo masing-masing di setiap gudang.

2. Tidak cukup jika dipakai sendirian untuk operasional. StockMovement berguna sebagai riwayat mutasi (append-only), sedangkan tabel saldo seperti InventoryStock tetap dibutuhkan supaya cek stok cepat tanpa menghitung ulang SUM() dari semua riwayat, baris saldonya bisa dikunci (SELECT ... FOR UPDATE) untuk mencegah race condition, dan aturan stok >= 0 bisa dijaga langsung oleh database.

3. Gunakan pola header-detail dengan tabel perantara PurchaseOrderItem untuk memecah relasi Many-to-Many antara PurchaseOrder dan Product. Jadi ada 1 baris di PurchaseOrder untuk data header (vendor, gudang tujuan, status), dan 10 baris di PurchaseOrderItem yang masing-masing menyimpan product_id, quantity_ordered, dan unit_price.

Bonus challenge-
Buat tabel tersendiri (InventoryStock) per kombinasi produk dan gudang, bukan disimpan di tabel Product. Jika disimpan di Product, sistem hanya tahu total stok keseluruhan (45 unit) tanpa tahu rincian per gudang, atau memaksa kita menambah kolom baru di tabel Product setiap kali ada gudang baru. Memisahkannya juga menjaga tabel Product tidak ikut terkunci saat beberapa gudang memproses transaksi stok secara bersamaan.

