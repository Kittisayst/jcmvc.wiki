# ບົດທີ 8: Database

## 8.1 ການເຊື່ອມຕໍ່ຖານຂໍ້ມູນ

### ການຕັ້ງຄ່າການເຊື່ອມຕໍ່:

```php
// config/database.php
return [
    'default' => [
        'driver' => 'mysql',
        'host' => getenv('DB_HOST', 'localhost'),
        'port' => getenv('DB_PORT', '3306'),
        'database' => getenv('DB_DATABASE', 'jcmvc'),
        'username' => getenv('DB_USERNAME', 'root'),
        'password' => getenv('DB_PASSWORD', ''),
        'charset' => 'utf8mb4',
        'collation' => 'utf8mb4_unicode_ci',
        'prefix' => '',
        'persistent' => false,
    ]
];
```

### ການໃຊ້ງານພື້ນຖານ:

```php
// ການດຶງ instance ຂອງຖານຂໍ້ມູນ
$db = Database::getInstance();

// ການ query ຂໍ້ມູນ
$users = $db->query("SELECT * FROM users WHERE status = ?", ['active']);

// ການ execute ຄຳສັ່ງ
$db->execute("UPDATE users SET status = ? WHERE id = ?", ['inactive', 1]);
```

## 8.2 Query Builder

### 1. ການ Select ຂໍ້ມູນ:

```php
// ການ select ພື້ນຖານ
$users = QueryBuilder::table('users')
    ->select('id', 'name', 'email')
    ->where('status', 'active')
    ->get();

// ການໃຊ້ joins
$orders = QueryBuilder::table('orders')
    ->select('orders.*', 'users.name as user_name')
    ->join('users', 'orders.user_id', '=', 'users.id')
    ->where('orders.status', 'pending')
    ->orderBy('orders.created_at', 'DESC')
    ->get();

// ການໃຊ້ aggregates
$stats = QueryBuilder::table('orders')
    ->select([
        'COUNT(*) as total_orders',
        'SUM(amount) as total_amount',
        'AVG(amount) as average_amount'
    ])
    ->where('status', 'completed')
    ->first();
```

### 2. ການ Insert ຂໍ້ມູນ:

```php
// ການ insert ຂໍ້ມູນດຽວ
$id = QueryBuilder::table('users')
    ->insert([
        'name' => 'John Doe',
        'email' => 'john@example.com',
        'created_at' => date('Y-m-d H:i:s')
    ]);

// ການ insert ຫຼາຍຂໍ້ມູນ
$success = QueryBuilder::table('products')
    ->insertBatch([
        [
            'name' => 'Product 1',
            'price' => 100
        ],
        [
            'name' => 'Product 2',
            'price' => 200
        ]
    ]);
```

### 3. ການ Update ຂໍ້ມູນ:

```php
// ການ update ຂໍ້ມູນ
$affected = QueryBuilder::table('users')
    ->where('id', 1)
    ->update([
        'status' => 'inactive',
        'updated_at' => date('Y-m-d H:i:s')
    ]);

// ການ update ພ້ອມເງື່ອນໄຂຫຼາຍອັນ
$affected = QueryBuilder::table('products')
    ->where('category_id', 1)
    ->where('price', '>', 1000)
    ->update(['featured' => true]);
```

### 4. ການ Delete ຂໍ້ມູນ:

```php
// ການລຶບຂໍ້ມູນ
$deleted = QueryBuilder::table('users')
    ->where('id', 1)
    ->delete();

// ການລຶບຂໍ້ມູນດ້ວຍເງື່ອນໄຂຫຼາຍອັນ
$deleted = QueryBuilder::table('orders')
    ->where('status', 'cancelled')
    ->where('created_at', '<', date('Y-m-d', strtotime('-30 days')))
    ->delete();
```

## 8.3 Raw SQL Queries

### 1. ການໃຊ້ Raw SQL:

```php
// ການ query ພື້ນຖານ
$results = $db->query("
    SELECT * 
    FROM products 
    WHERE category_id = ? 
    AND price > ?
", [1, 1000]);

// ການ execute ຄຳສັ່ງພິເສດ
$success = $db->execute("
    UPDATE products 
    SET stock = stock - ? 
    WHERE id = ? 
    AND stock >= ?
", [1, 123, 1]);
```

### 2. ການໃຊ້ Transactions:

```php
try {
    $db->beginTransaction();

    // ດຳເນີນການຫຼາຍຄຳສັ່ງ
    $db->execute("UPDATE accounts SET balance = balance - ? WHERE id = ?", 
        [100, 1]);
    $db->execute("UPDATE accounts SET balance = balance + ? WHERE id = ?", 
        [100, 2]);
    
    $db->commit();
    return true;
    
} catch (Exception $e) {
    $db->rollback();
    throw $e;
}
```

## 8.4 ການຈັດການ Relationships

### 1. ການກຳນົດ Relationships:

```php
class User extends Model
{
    // One-to-One
    public function profile()
    {
        return $this->hasOne(Profile::class);
    }

    // One-to-Many
    public function posts()
    {
        return $this->hasMany(Post::class);
    }

    // Many-to-Many
    public function roles()
    {
        return $this->belongsToMany(Role::class, 'user_roles');
    }
}
```

### 2. ການໃຊ້ງານ Relationships:

```php
// ການດຶງຂໍ້ມູນທີ່ກ່ຽວຂ້ອງ
$user = User::find(1);
$profile = $user->profile;
$posts = $user->posts;

// ການບັນທຶກຂໍ້ມູນທີ່ກ່ຽວຂ້ອງ
$post = new Post([
    'title' => 'New Post',
    'content' => 'Content here'
]);
$user->posts()->save($post);

// ການອັບເດດຂໍ້ມູນທີ່ກ່ຽວຂ້ອງ
$user->profile()->update([
    'phone' => '1234567890'
]);
```

## 8.5 ການຈັດການ Cache

### 1. ການຕັ້ງຄ່າ Cache:

```php
// config/cache.php
return [
    'enabled' => true,
    'ttl' => 3600,  // Time To Live in seconds
    'prefix' => 'db_cache_',
    'driver' => 'file'  // file, redis, memcached
];
```

### 2. ການໃຊ້ງານ Cache:

```php
// ການໃຊ້ cache ກັບ queries
$users = QueryBuilder::table('users')
    ->where('status', 'active')
    ->cache(3600)  // cache for 1 hour
    ->get();

// ການລຶບ cache
$db->clearCache('users');
$db->clearAllCache();
```

## 8.6 ຕົວຢ່າງການໃຊ້ງານແບບສົມບູນ

### 1. ການຈັດການ Orders:

```php
class OrderService
{
    private $db;
    
    public function __construct()
    {
        $this->db = Database::getInstance();
    }
    
    public function createOrder(array $data, array $items)
    {
        try {
            $this->db->beginTransaction();
            
            // Create order
            $orderId = QueryBuilder::table('orders')
                ->insert([
                    'user_id' => $data['user_id'],
                    'total_amount' => $data['total_amount'],
                    'status' => 'pending',
                    'created_at' => date('Y-m-d H:i:s')
                ]);
            
            // Create order items
            foreach ($items as $item) {
                QueryBuilder::table('order_items')
                    ->insert([
                        'order_id' => $orderId,
                        'product_id' => $item['product_id'],
                        'quantity' => $item['quantity'],
                        'price' => $item['price']
                    ]);
                    
                // Update product stock
                QueryBuilder::table('products')
                    ->where('id', $item['product_id'])
                    ->update([
                        'stock' => $this->db->raw('stock - ' . $item['quantity'])
                    ]);
            }
            
            $this->db->commit();
            return $orderId;
            
        } catch (Exception $e) {
            $this->db->rollback();
            throw $e;
        }
    }
    
    public function getOrderDetails($orderId)
    {
        return QueryBuilder::table('orders')
            ->select([
                'orders.*',
                'users.name as user_name',
                'users.email as user_email'
            ])
            ->join('users', 'orders.user_id', '=', 'users.id')
            ->where('orders.id', $orderId)
            ->with(['items' => function($query) {
                $query->select([
                    'order_items.*',
                    'products.name as product_name'
                ])
                ->join('products', 'order_items.product_id', '=', 'products.id');
            }])
            ->first();
    }
    
    public function getDailySales($startDate = null, $endDate = null)
    {
        $query = QueryBuilder::table('orders')
            ->select([
                $this->db->raw('DATE(created_at) as date'),
                $this->db->raw('COUNT(*) as total_orders'),
                $this->db->raw('SUM(total_amount) as total_sales')
            ])
            ->where('status', 'completed');
            
        if ($startDate) {
            $query->where('created_at', '>=', $startDate);
        }
        if ($endDate) {
            $query->where('created_at', '<=', $endDate);
        }
        
        return $query->groupBy('date')
            ->orderBy('date', 'DESC')
            ->cache(3600)  // Cache for 1 hour
            ->get();
    }
}
```

## 8.7 ຂໍ້ແນະນຳແລະວິທີປະຕິບັດທີ່ດີ

1. **ການຈັດການ Connections**
   - ໃຊ້ connection pooling
   - ປິດການເຊື່ອມຕໍ່ເມື່ອບໍ່ໄດ້ໃຊ້
   - ຈຳກັດຈຳນວນການເຊື່ອມຕໍ່

2. **ການ Query ຂໍ້ມູນ**
   - ໃຊ້ prepared statements ສະເໝີ
   - ຫຼີກລ່ຽງການ query ຊ້ອນກັນ
   - ໃຊ້ indexes ຢ່າງເໝາະສົມ

3. **ການຈັດການ Cache**
   - Cache ຂໍ້ມູນທີ່ບໍ່ປ່ຽນແປງເລື້ອຍໆ
   - ກຳນົດ cache invalidation strategy
   - ໃຊ້ cache tags ເພື່ອຈັດການກຸ່ມ cache

4. **ຄວາມປອດໄພ**
   - Sanitize input data
   - Escape output data
   - ໃຊ້ transactions ເມື່ອຈຳເປັນ

5. **Performance**
   - Optimize queries
   - ໃຊ້ pagination
   - ຫຼີກລ່ຽງການ select ຂໍ້ມູນທີ່ບໍ່ຈຳເປັນ

6. **Error Handling**
   - ຈັດການ database errors ຢ່າງເໝາະສົມ
   - Log database errors
   - ມີ fallback strategies