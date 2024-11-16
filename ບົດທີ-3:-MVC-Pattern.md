# ບົດທີ 3: MVC Pattern

## 3.1 ພື້ນຖານຂອງ Model-View-Controller

### ຫຼັກການ MVC
MVC ແມ່ນຮູບແບບການອອກແບບ (Design Pattern) ທີ່ແບ່ງແອັບພລິເຄຊັນອອກເປັນ 3 ສ່ວນຫຼັກ:

1. **Model (ແບບຈຳລອງຂໍ້ມູນ)**
   - ຈັດການກັບຂໍ້ມູນແລະຕາຕະລາງໃນຖານຂໍ້ມູນ
   - ມີກົດເກນທຸລະກິດ (Business Logic)
   - ບໍ່ຮູ້ຈັກ View ຫຼື Controller

2. **View (ສ່ວນສະແດງຜົນ)**
   - ສະແດງຂໍ້ມູນໃຫ້ຜູ້ໃຊ້
   - ຮັບຂໍ້ມູນຈາກ Controller
   - ບໍ່ມີການປະມວນຜົນຂໍ້ມູນໂດຍກົງ

3. **Controller (ສ່ວນຄວບຄຸມ)**
   - ຮັບ Request ຈາກຜູ້ໃຊ້
   - ປະສານງານລະຫວ່າງ Model ແລະ View
   - ຈັດການກັບການໄຫຼຂອງຂໍ້ມູນ

### ຂໍ້ດີຂອງ MVC
- ແຍກໜ້າທີ່ການເຮັດວຽກຢ່າງຊັດເຈນ
- ງ່າຍຕໍ່ການບຳລຸງຮັກສາ
- ສາມາດພັດທະນາແຕ່ລະສ່ວນແຍກກັນໄດ້
- ນຳກັບມາໃຊ້ໃໝ່ໄດ້ງ່າຍ

## 3.2 ການເຮັດວຽກຂອງ MVC ໃນ JCMVC

### ຂັ້ນຕອນການເຮັດວຽກ:

1. **ການຮັບ Request**
```php
// index.php
$app = App::getInstance();
$app->run();
```

2. **ການຈັດການ Route**
```php
// routes/web.php
$router->get('/users', 'UserController', 'index');
```

3. **Controller ປະມວນຜົນ**
```php
// controllers/UserController.php
class UserController extends Controller 
{
    public function index()
    {
        // ດຶງຂໍ້ມູນຈາກ Model
        $users = User::all();
        
        // ສົ່ງຂໍ້ມູນໄປ View
        $this->render('users/index', [
            'users' => $users
        ]);
    }
}
```

4. **Model ຈັດການຂໍ້ມູນ**
```php
// models/User.php
class User extends Model 
{
    protected string $table = 'users';
    
    // ຕົວຢ່າງການດຶງຂໍ້ມູນຜູ້ໃຊ້ທີ່ active
    public function getActiveUsers()
    {
        return $this->where('status', 'active')->get();
    }
}
```

5. **View ສະແດງຜົນ**
```php
<!-- views/users/index.php -->
<h1>ລາຍຊື່ຜູ້ໃຊ້</h1>
<ul>
<?php foreach($users as $user): ?>
    <li><?= $user->name ?></li>
<?php endforeach; ?>
</ul>
```

## 3.3 ໂຄງສ້າງຂອງ Component ຕ່າງໆ

### 1. Model Component
```php
abstract class Model 
{
    // Properties
    protected string $table;
    protected string $primaryKey = 'id';
    protected array $fillable = [];
    protected array $guarded = ['id'];
    
    // Methods
    public function find($id) { }
    public function where($column, $value) { }
    public function save() { }
    public function delete() { }
}
```

### 2. View Component
```php
class View 
{
    private array $data = [];
    private string $layout = 'default';
    
    public function render(string $view, array $data = []) { }
    public function partial(string $name, array $data = []) { }
    public function escape(string $string) { }
}
```

### 3. Controller Component
```php
abstract class Controller 
{
    protected View $view;
    protected Request $request;
    protected Response $response;
    
    public function render(string $view, array $data = []) { }
    public function redirect(string $url) { }
    public function json($data) { }
}
```

## 3.4 ການເຊື່ອມໂຍງລະຫວ່າງ Components

### 1. Model ກັບ Controller
```php
class UserController extends Controller 
{
    public function show($id)
    {
        // Controller ໃຊ້ Model
        $user = User::find($id);
        if (!$user) {
            return $this->redirect('/404');
        }
        
        // ສົ່ງຂໍ້ມູນໄປ View
        $this->render('users/show', ['user' => $user]);
    }
}
```

### 2. View ກັບ Controller
```php
class ProductController extends Controller 
{
    public function index()
    {
        // Controller ສົ່ງຂໍ້ມູນໄປ View
        $this->render('products/index', [
            'products' => Product::all(),
            'categories' => Category::all()
        ]);
    }
}
```

### 3. Model Relationships
```php
class User extends Model 
{
    // ກຳນົດຄວາມສຳພັນກັບ Model ອື່ນ
    public function posts()
    {
        return $this->hasMany(Post::class);
    }
    
    public function profile()
    {
        return $this->hasOne(Profile::class);
    }
}
```

## 3.5 ຕົວຢ່າງການໃຊ້ງານແບບສົມບູນ

### 1. ກຳນົດ Model:
```php
// models/Product.php
class Product extends Model 
{
    protected $table = 'products';
    protected $fillable = ['name', 'price', 'category_id'];
    
    // ຄວາມສຳພັນກັບ Category
    public function category()
    {
        return $this->belongsTo(Category::class);
    }
    
    // Business Logic
    public function calculateDiscount($percentage)
    {
        return $this->price * (1 - ($percentage / 100));
    }
}
```

### 2. ສ້າງ Controller:
```php
// controllers/ProductController.php
class ProductController extends Controller 
{
    public function index()
    {
        $products = Product::all();
        $this->render('products/index', ['products' => $products]);
    }
    
    public function show($id)
    {
        $product = Product::find($id);
        if (!$product) {
            $this->setFlash('error', 'ບໍ່ພົບສິນຄ້າ');
            return $this->redirect('/products');
        }
        
        $this->render('products/show', [
            'product' => $product,
            'discounted_price' => $product->calculateDiscount(10)
        ]);
    }
}
```

### 3. ສ້າງ Views:
```php
<!-- views/products/index.php -->
<?php $this->setLayout('default'); ?>

<h1>ລາຍການສິນຄ້າ</h1>

<?php if ($this->getFlash('error')): ?>
    <div class="alert alert-danger">
        <?= $this->escape($this->getFlash('error')) ?>
    </div>
<?php endif; ?>

<div class="product-grid">
    <?php foreach ($products as $product): ?>
        <div class="product-card">
            <h3><?= $this->escape($product->name) ?></h3>
            <p>ລາຄາ: <?= number_format($product->price) ?> ກີບ</p>
            <p>ໝວດໝູ່: <?= $product->category->name ?></p>
            <a href="/products/<?= $product->id ?>" class="btn">
                ເບິ່ງລາຍລະອຽດ
            </a>
        </div>
    <?php endforeach; ?>
</div>
```

## 3.6 ຄຳແນະນຳແລະຫຼັກການທີ່ດີ

1. **ຫຼັກການ Single Responsibility**
   - ແຕ່ລະ class ຄວນມີໜ້າທີ່ດຽວ
   - ແຍກ business logic ອອກຈາກ presentation logic

2. **Fat Model, Skinny Controller**
   - ເກັບ logic ສ່ວນຫຼາຍໄວ້ໃນ Model
   - Controller ຄວນມີແຕ່ການຈັດການ flow ຂອງຂໍ້ມູນ

3. **ການໃຊ້ View ທີ່ດີ**
   - ຫຼີກລ່ຽງການຂຽນ logic ຊັບຊ້ອນໃນ View
   - ໃຊ້ helper functions ເພື່ອຈັດການກັບການສະແດງຜົນ

4. **ການຈັດການ Dependencies**
   - ໃຊ້ dependency injection ເມື່ອເໝາະສົມ
   - ຫຼີກລ່ຽງການສ້າງ tight coupling