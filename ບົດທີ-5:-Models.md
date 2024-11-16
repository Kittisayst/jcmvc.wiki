# ບົດທີ 5: Models

## 5.1 ການສ້າງ Model

### ໂຄງສ້າງພື້ນຖານ:

```php
// models/User.php
class User extends Model
{
    // ຕັ້ງຊື່ຕາຕະລາງ (ບໍ່ບັງຄັບ, ຖ້າບໍ່ຕັ້ງຈະໃຊ້ຊື່ class ເປັນຕົວພິມນ້ອຍ + s)
    protected string $table = 'users';

    // ກຳນົດ primary key (ຄ່າເລີ່ມຕົ້ນແມ່ນ 'id')
    protected string $primaryKey = 'id';

    // ກຳນົດ fields ທີ່ອະນຸຍາດໃຫ້ປ່ຽນແປງ
    protected array $fillable = [
        'username', 
        'email', 
        'password', 
        'first_name', 
        'last_name'
    ];

    // fields ທີ່ບໍ່ອະນຸຍາດໃຫ້ປ່ຽນແປງ
    protected array $guarded = ['id'];

    // fields ທີ່ບໍ່ຕ້ອງການໃຫ້ສະແດງເວລາແປງເປັນ array/json
    protected array $hidden = ['password'];

    // ການແປງປະເພດຂໍ້ມູນອັດຕະໂນມັດ
    protected array $casts = [
        'is_active' => 'boolean',
        'settings' => 'array',
        'last_login' => 'datetime'
    ];

    // ຕັ້ງຄ່າ timestamp fields
    protected bool $timestamps = true;  // ເປີດໃຊ້ created_at ແລະ updated_at
}
```

### ການເພີ່ມ Business Logic:

```php
class User extends Model
{
    // Methods ສຳລັບຈັດການກັບ password
    public function setPasswordAttribute($value)
    {
        $this->attributes['password'] = password_hash($value, PASSWORD_DEFAULT);
    }

    public function verifyPassword($password): bool
    {
        return password_verify($password, $this->password);
    }

    // Methods ສຳລັບດຶງຂໍ້ມູນ
    public function getFullName(): string
    {
        return $this->first_name . ' ' . $this->last_name;
    }

    public function isActive(): bool
    {
        return $this->is_active === true;
    }
}
```

## 5.2 ການເຊື່ອມຕໍ່ກັບຖານຂໍ້ມູນ

### 1. ການດຶງຂໍ້ມູນ:

```php
class Product extends Model
{
    // ດຶງຂໍ້ມູນທັງໝົດ
    public static function getAllProducts()
    {
        return static::all();
    }

    // ດຶງຂໍ້ມູນດ້ວຍເງື່ອນໄຂ
    public static function getActiveProducts()
    {
        return static::where('status', 'active')
            ->where('stock', '>', 0)
            ->orderBy('created_at', 'DESC')
            ->get();
    }

    // ດຶງຂໍ້ມູນດຽວ
    public static function findBySlug($slug)
    {
        return static::where('slug', $slug)->first();
    }
}
```

### 2. ການບັນທຶກຂໍ້ມູນ:

```php
class Order extends Model
{
    // ບັນທຶກ order ພ້ອມກັບ items
    public function createOrder(array $data, array $items)
    {
        try {
            $this->db->beginTransaction();

            // ບັນທຶກ order
            $this->fill($data);
            $this->save();

            // ບັນທຶກ order items
            foreach ($items as $item) {
                $orderItem = new OrderItem();
                $orderItem->order_id = $this->id;
                $orderItem->fill($item);
                $orderItem->save();
            }

            $this->db->commit();
            return true;

        } catch (Exception $e) {
            $this->db->rollback();
            throw $e;
        }
    }
}
```

## 5.3 ການ Query ຂໍ້ມູນ

### 1. ການໃຊ້ Query Builder:

```php
// ການ Query ພື້ນຖານ
$users = User::where('status', 'active')
    ->where('age', '>', 18)
    ->orderBy('created_at', 'DESC')
    ->limit(10)
    ->get();

// ການ Query ແບບຊັບຊ້ອນ
$products = Product::where(function($query) {
    $query->where('status', 'active')
          ->orWhere('featured', true);
})
->whereIn('category_id', [1, 2, 3])
->whereBetween('price', [100, 1000])
->get();

// ການນັບຈຳນວນ
$total = Order::where('status', 'completed')
    ->whereDate('created_at', date('Y-m-d'))
    ->count();

// ການຄຳນວນ
$stats = Order::select([
    'COUNT(*) as total_orders',
    'SUM(total_amount) as total_sales',
    'AVG(total_amount) as average_order'
])
->whereMonth('created_at', date('m'))
->first();
```

### 2. ການໃຊ້ Raw SQL:

```php
class Report extends Model
{
    public function getCustomReport($startDate, $endDate)
    {
        $sql = "
            SELECT 
                DATE(created_at) as date,
                COUNT(*) as total_orders,
                SUM(total_amount) as total_sales
            FROM orders
            WHERE created_at BETWEEN ? AND ?
            GROUP BY DATE(created_at)
            ORDER BY date DESC
        ";

        return $this->db->query($sql, [$startDate, $endDate]);
    }
}
```

## 5.4 Relationships

### 1. ການກຳນົດ Relationships:

```php
class User extends Model
{
    // One to Many
    public function posts()
    {
        return $this->hasMany(Post::class);
    }

    // One to One
    public function profile()
    {
        return $this->hasOne(Profile::class);
    }

    // Many to One
    public function department()
    {
        return $this->belongsTo(Department::class);
    }
}

class Post extends Model
{
    // Many to One (Inverse)
    public function author()
    {
        return $this->belongsTo(User::class, 'user_id');
    }
}
```

### 2. ການໃຊ້ງານ Relationships:

```php
// ດຶງຂໍ້ມູນຜ່ານ relationship
$user = User::find(1);
$posts = $user->posts;  // ດຶງ posts ຂອງ user

// ການດຶງຂໍ້ມູນພ້ອມກັນ (Eager Loading)
$users = User::with(['posts', 'profile'])->get();
foreach ($users as $user) {
    echo $user->profile->address;
    foreach ($user->posts as $post) {
        echo $post->title;
    }
}
```

## 5.5 Validation

### 1. ການກຳນົດກົດການ Validation:

```php
class User extends Model
{
    protected array $rules = [
        'username' => 'required|alpha_num|min:3|max:20|unique:users',
        'email' => 'required|email|unique:users',
        'password' => 'required|min:8',
        'age' => 'numeric|min:18'
    ];

    protected array $messages = [
        'username.required' => 'ກະລຸນາປ້ອນຊື່ຜູ້ໃຊ້',
        'username.alpha_num' => 'ຊື່ຜູ້ໃຊ້ຕ້ອງເປັນຕົວອັກສອນຫຼືຕົວເລກເທົ່ານັ້ນ',
        'email.email' => 'ກະລຸນາປ້ອນອີເມວໃຫ້ຖືກຕ້ອງ',
        'password.min' => 'ລະຫັດຜ່ານຕ້ອງມີຢ່າງໜ້ອຍ 8 ຕົວອັກສອນ'
    ];

    public function validate($data): bool
    {
        $validator = new Validator($data, $this->rules, $this->messages);
        return $validator->validate();
    }
}
```

### 2. ການໃຊ້ງານ Validation:

```php
class UserController extends Controller
{
    public function store()
    {
        $data = $this->request->getPost();
        $user = new User();

        if (!$user->validate($data)) {
            return $this->json([
                'status' => 'error',
                'errors' => $validator->getErrors()
            ], 422);
        }

        $user->fill($data);
        $user->save();

        return $this->json([
            'status' => 'success',
            'message' => 'ລົງທະບຽນສຳເລັດ'
        ]);
    }
}
```

## 5.6 ຕົວຢ່າງ Model ແບບສົມບູນ

```php
class Order extends Model
{
    protected string $table = 'orders';
    protected array $fillable = [
        'user_id', 
        'total_amount', 
        'status',
        'shipping_address', 
        'payment_method'
    ];

    protected array $casts = [
        'total_amount' => 'float',
        'shipping_address' => 'array',
        'completed_at' => 'datetime'
    ];

    // Relationships
    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function items()
    {
        return $this->hasMany(OrderItem::class);
    }

    // Scopes
    public function scopePending($query)
    {
        return $query->where('status', 'pending');
    }

    public function scopeCompleted($query)
    {
        return $query->where('status', 'completed');
    }

    // Methods
    public function complete()
    {
        $this->status = 'completed';
        $this->completed_at = new DateTime();
        return $this->save();
    }

    public function cancel()
    {
        if ($this->status === 'completed') {
            throw new Exception('ບໍ່ສາມາດຍົກເລີກອໍເດີທີ່ສຳເລັດແລ້ວ');
        }

        $this->status = 'cancelled';
        return $this->save();
    }

    public function calculateTotal()
    {
        $total = 0;
        foreach ($this->items as $item) {
            $total += $item->price * $item->quantity;
        }
        $this->total_amount = $total;
    }

    // Events
    protected function afterSave()
    {
        if ($this->status === 'completed') {
            // ສົ່ງອີເມວຫາລູກຄ້າ
            Helper::sendMail('orders.completed', [
                'order' => $this,
                'user' => $this->user
            ]);
        }
    }

    // Static Methods
    public static function getDailySales(): array
    {
        return static::select([
            'DATE(created_at) as date',
            'COUNT(*) as total_orders',
            'SUM(total_amount) as total_sales'
        ])
        ->where('status', 'completed')
        ->groupBy('date')
        ->orderBy('date', 'DESC')
        ->limit(30)
        ->get();
    }
}
```

## 5.7 ຂໍ້ແນະນຳແລະວິທີປະຕິບັດທີ່ດີ

1. **ການຈັດການ Business Logic**
   - ເກັບ business logic ໄວ້ໃນ Model
   - ໃຊ້ methods ທີ່ມີຄວາມໝາຍຊັດເຈນ
   - ແຍກ complex logic ເປັນ methods ຍ່ອຍ

2. **ການຈັດການ Database**
   - ໃຊ້ transactions ເມື່ອມີການອັບເດດຫຼາຍຕາຕະລາງ
   - ລະວັງການ N+1 query problem
   - ໃຊ້ indexes ເພື່ອເພີ່ມປະສິດທິພາບ

3. **ການຈັດການ Relationships**
   - ໃຊ້ eager loading ເມື່ອຈຳເປັນ
   - ຫຼີກລ່ຽງການ cascade operations ທີ່ຊັບຊ້ອນ
   - ກຳນົດ foreign keys ໃຫ້ຊັດເຈນ

4. **ການ Validate ຂໍ້ມູນ**
   - Validate ຂໍ້ມູນກ່ອນບັນທຶກສະເໝີ
   - ໃຊ້ custom validation rules ເມື່ອຈຳເປັນ
   - ເກັບ error messages ໄວ້ໃນ Model