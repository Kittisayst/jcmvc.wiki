# ບົດທີ 4: Controllers

## 4.1 ການສ້າງ Controller

### ໂຄງສ້າງພື້ນຖານຂອງ Controller:

```php
// controllers/UserController.php
class UserController extends Controller
{
    // Properties
    protected ?string $layout = 'default';
    protected array $middleware = [];

    // Constructor ແລະ initialization
    public function __construct()
    {
        parent::__construct();
        // ຕັ້ງຄ່າເພີ່ມເຕີມຖ້າຕ້ອງການ
    }

    // Action methods
    public function index()
    {
        $users = User::all();
        $this->render('users/index', ['users' => $users]);
    }
}
```

### ການເພີ່ມ Middleware:

```php
class UserController extends Controller
{
    protected array $middleware = [
        'auth' => ['except' => ['index', 'show']],
        'csrf' => ['only' => ['store', 'update', 'delete']]
    ];
}
```

## 4.2 ພື້ນຖານການໃຊ້ງານ Controller

### 1. Action Methods:

```php
class ProductController extends Controller
{
    // GET /products
    public function index()
    {
        $products = Product::all();
        $this->render('products/index', ['products' => $products]);
    }

    // GET /products/create
    public function create()
    {
        $this->render('products/create');
    }

    // POST /products
    public function store()
    {
        $data = $this->request->getPost();
        
        $product = new Product();
        $product->fill($data);
        
        if ($product->save()) {
            $this->setFlash('success', 'ບັນທຶກສິນຄ້າສຳເລັດ');
            return $this->redirect('/products');
        }
        
        $this->setFlash('error', 'ເກີດຂໍ້ຜິດພາດ');
        $this->render('products/create', ['data' => $data]);
    }
}
```

### 2. ການເຮັດວຽກກັບ Request Data:

```php
public function update($id)
{
    // ດຶງຂໍ້ມູນຈາກ POST
    $data = $this->request->getPost();
    
    // ດຶງຂໍ້ມູນຈາກ GET
    $page = $this->request->getQuery('page', 1);
    
    // ດຶງຂໍ້ມູນຈາກ Files
    $image = $this->request->getFile('image');
    
    // ກວດສອບ request method
    if ($this->request->isPost()) {
        // ດຳເນີນການ
    }
}
```

### 3. ການສົ່ງ Response:

```php
public function show($id)
{
    $product = Product::find($id);
    
    // ສົ່ງ HTML response
    $this->render('products/show', ['product' => $product]);
    
    // ຫຼື ສົ່ງ JSON response
    $this->json([
        'status' => 'success',
        'data' => $product
    ]);
    
    // ຫຼື redirect
    $this->redirect('/products');
}
```

## 4.3 Controller Methods

### 1. ການຈັດການກັບ Views:

```php
class HomeController extends Controller
{
    // ສະແດງ view ພ້ອມຂໍ້ມູນ
    public function index()
    {
        $this->render('home/index', [
            'title' => 'ໜ້າຫຼັກ',
            'data' => $this->getData()
        ]);
    }
    
    // ປ່ຽນ layout
    public function custom()
    {
        $this->setLayout('custom');
        $this->render('home/custom');
    }
    
    // ສະແດງ partial view
    public function widget()
    {
        return $this->renderPartial('widgets/stats');
    }
}
```

### 2. ການຈັດການກັບ Data:

```php
class ArticleController extends Controller
{
    public function store()
    {
        // ກວດສອບ CSRF token
        if (!$this->validateCsrf()) {
            return $this->json([
                'error' => 'Invalid token'
            ], 403);
        }
        
        // Validation
        $validator = new Validator($this->request->getPost(), [
            'title' => 'required|min:3',
            'content' => 'required'
        ]);
        
        if (!$validator->validate()) {
            return $this->json([
                'errors' => $validator->getErrors()
            ], 422);
        }
        
        // ບັນທຶກຂໍ້ມູນ
        try {
            $article = new Article();
            $article->fill($this->request->getPost());
            $article->save();
            
            return $this->json([
                'message' => 'ບັນທຶກສຳເລັດ',
                'data' => $article
            ]);
            
        } catch (Exception $e) {
            return $this->json([
                'error' => $e->getMessage()
            ], 500);
        }
    }
}
```

## 4.4 ການຈັດການ Request & Response

### 1. Request Handling:

```php
class ApiController extends Controller
{
    public function handleRequest()
    {
        // ດຶງ headers
        $token = $this->request->getHeader('Authorization');
        
        // ດຶງ request method
        $method = $this->request->getMethod();
        
        // ດຶງ client IP
        $ip = $this->request->getClientIp();
        
        // ກວດສອບ AJAX request
        if ($this->request->isAjax()) {
            // ດຳເນີນການ
        }
    }
}
```

### 2. Response Handling:

```php
class DownloadController extends Controller
{
    public function download($id)
    {
        $file = File::find($id);
        
        // ສົ່ງ file
        $this->response->download(
            $file->path,
            $file->original_name
        );
    }
    
    public function customResponse()
    {
        // ກຳນົດ header
        $this->response->setHeader('Content-Type', 'application/pdf');
        
        // ກຳນົດ status code
        $this->response->setStatusCode(201);
        
        // ສົ່ງ response
        $this->response->send();
    }
}
```

## 4.5 ການໃຊ້ Middleware ໃນ Controller

### 1. ການກຳນົດ Middleware:

```php
class AdminController extends Controller
{
    protected array $middleware = [
        'auth',                    // ໃຊ້ກັບທຸກ action
        'admin' => [               // ສະເພາະ admin middleware
            'only' => ['dashboard', 'settings']
        ],
        'csrf' => [                // CSRF protection
            'except' => ['logout']
        ]
    ];
}
```

### 2. Custom Middleware:

```php
class RoleMiddleware implements Middleware
{
    public function handle(Request $request, Closure $next, string $role)
    {
        if (!Helper::hasRole($role)) {
            if ($request->isAjax()) {
                return Response::json([
                    'error' => 'Unauthorized'
                ], 403);
            }
            return redirect('/login');
        }
        
        return $next($request);
    }
}
```

## 4.6 ຕົວຢ່າງ Controller ແບບສົມບູນ

```php
class OrderController extends Controller
{
    protected array $middleware = [
        'auth',
        'csrf' => ['except' => ['index', 'show']]
    ];
    
    public function __construct()
    {
        parent::__construct();
        $this->setLayout('shop');
    }
    
    public function index()
    {
        $page = $this->request->getQuery('page', 1);
        $perPage = 20;
        
        $orders = Order::where('user_id', $this->getCurrentUser()->id)
            ->orderBy('created_at', 'DESC')
            ->paginate($perPage, $page);
            
        $this->render('orders/index', [
            'orders' => $orders,
            'page' => $page
        ]);
    }
    
    public function store()
    {
        try {
            $this->db->beginTransaction();
            
            // Validate input
            $validator = new Validator($this->request->getPost(), [
                'items' => 'required|array',
                'address' => 'required|string'
            ]);
            
            if (!$validator->validate()) {
                return $this->json([
                    'errors' => $validator->getErrors()
                ], 422);
            }
            
            // Create order
            $order = new Order();
            $order->fill($this->request->getPost());
            $order->user_id = $this->getCurrentUser()->id;
            $order->save();
            
            // Save order items
            foreach ($this->request->getPost('items') as $item) {
                $orderItem = new OrderItem();
                $orderItem->order_id = $order->id;
                $orderItem->fill($item);
                $orderItem->save();
            }
            
            $this->db->commit();
            
            // Send email
            Helper::sendMail('orders.new', [
                'order' => $order,
                'user' => $this->getCurrentUser()
            ]);
            
            return $this->json([
                'message' => 'ສັ່ງຊື້ສຳເລັດ',
                'order_id' => $order->id
            ]);
            
        } catch (Exception $e) {
            $this->db->rollback();
            Helper::log($e->getMessage(), 'error');
            
            return $this->json([
                'error' => 'ເກີດຂໍ້ຜິດພາດ, ກະລຸນາລອງໃໝ່'
            ], 500);
        }
    }
}
```

## 4.7 ຂໍ້ແນະນຳແລະວິທີປະຕິບັດທີ່ດີ

1. **ຮັກສາ Controllers ໃຫ້ບາງ**
   - ຍ້າຍ business logic ໄປໄວ້ໃນ Models ຫຼື Services
   - ໃຊ້ Middleware ສຳລັບ logic ທີ່ໃຊ້ຮ່ວມກັນ

2. **ການຈັດການ Errors**
   - ໃຊ້ try-catch blocks ສຳລັບ operations ທີ່ອາດຜິດພາດ
   - ສົ່ງ error responses ທີ່ເໝາະສົມ

3. **ການ Validate Input**
   - ກວດສອບຂໍ້ມູນເຂົ້າສະເໝີ
   - ໃຊ້ Validator class ສຳລັບການກວດສອບທີ່ຊັບຊ້ອນ

4. **ການຈັດການ Response**
   - ຮັກສາຮູບແບບ response ໃຫ້ສອດຄ່ອງກັນ
   - ໃຊ້ status codes ທີ່ເໝາະສົມ