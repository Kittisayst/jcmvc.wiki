# ບົດທີ 7: Routing

## 7.1 ການກຳນົດເສັ້ນທາງ (Routes)

### ພື້ນຖານການກຳນົດ Routes:

```php
// routes/web.php
return function($router) {
    // ພື້ນຖານ routes
    $router->get('/', 'HomeController', 'index');
    $router->get('/about', 'PageController', 'about');
    $router->get('/contact', 'PageController', 'contact');

    // Routes ທີ່ຕ້ອງການ parameters
    $router->get('/users/{id}', 'UserController', 'show');
    $router->get('/posts/{slug}', 'PostController', 'show');

    // Routes ສຳລັບ forms
    $router->post('/contact', 'PageController', 'sendContact');
    $router->post('/register', 'AuthController', 'register');
};
```

### HTTP Methods ທີ່ຮອງຮັບ:

```php
// GET request
$router->get('/products', 'ProductController', 'index');

// POST request
$router->post('/products', 'ProductController', 'store');

// PUT request
$router->put('/products/{id}', 'ProductController', 'update');

// DELETE request
$router->delete('/products/{id}', 'ProductController', 'destroy');

// PATCH request
$router->patch('/products/{id}/status', 'ProductController', 'updateStatus');

// ຮອງຮັບຫຼາຍ methods
$router->match(['GET', 'POST'], '/search', 'SearchController', 'index');
```

## 7.2 Route Parameters

### 1. Required Parameters:

```php
// ພື້ນຖານ parameter
$router->get('/users/{id}', 'UserController', 'show');

// ຫຼາຍ parameters
$router->get('/users/{id}/posts/{post_id}', 'UserController', 'showPost');

// Parameters ພ້ອມກັບ constraints
$router->get('/posts/{id}', 'PostController', 'show')
    ->where(['id' => '[0-9]+']);

$router->get('/articles/{slug}', 'ArticleController', 'show')
    ->where(['slug' => '[a-z0-9-]+']);
```

### 2. Optional Parameters:

```php
// Optional parameter
$router->get('/categories/{id?}', 'CategoryController', 'index');

// Optional ພ້ອມກັບຄ່າເລີ່ມຕົ້ນໃນ controller
public function index($id = null)
{
    if ($id === null) {
        return $this->showAllCategories();
    }
    return $this->showCategory($id);
}
```

## 7.3 Route Groups

### 1. ການຈັດກຸ່ມ Routes:

```php
// Admin Routes
$router->group('/admin', ['AuthMiddleware', 'AdminMiddleware'], function($router) {
    $router->get('/', 'Admin\DashboardController', 'index');
    $router->get('/users', 'Admin\UserController', 'index');
    $router->get('/settings', 'Admin\SettingController', 'index');
});

// API Routes
$router->group('/api', ['ApiMiddleware'], function($router) {
    $router->get('/users', 'Api\UserController', 'index');
    $router->post('/users', 'Api\UserController', 'store');
});
```

### 2. Nested Groups:

```php
$router->group('/admin', ['AuthMiddleware'], function($router) {
    // Dashboard routes
    $router->get('/', 'Admin\DashboardController', 'index');

    // User management routes
    $router->group('/users', [], function($router) {
        $router->get('/', 'Admin\UserController', 'index');
        $router->get('/create', 'Admin\UserController', 'create');
        $router->post('/', 'Admin\UserController', 'store');
    });

    // Settings routes
    $router->group('/settings', [], function($router) {
        $router->get('/', 'Admin\SettingController', 'index');
        $router->post('/update', 'Admin\SettingController', 'update');
    });
});
```

## 7.4 Route Names

### 1. ການກຳນົດຊື່ Routes:

```php
// ກຳນົດຊື່ route
$router->get('/posts/{id}', 'PostController', 'show')
    ->name('posts.show');

// ກຳນົດຊື່ route ພ້ອມ middleware
$router->get('/admin/dashboard', 'Admin\DashboardController', 'index')
    ->name('admin.dashboard')
    ->middleware(['auth', 'admin']);
```

### 2. ການໃຊ້ງານ Named Routes:

```php
// ໃນ View
<a href="<?= $router->generateUrl('posts.show', ['id' => $post->id]) ?>">
    <?= $post->title ?>
</a>

// ໃນ Controller
public function store()
{
    // ... ບັນທຶກຂໍ້ມູນ
    return $this->redirect(
        $router->generateUrl('posts.show', ['id' => $post->id])
    );
}
```

## 7.5 Route Middleware

### 1. ການກຳນົດ Middleware:

```php
// Single middleware
$router->get('/profile', 'UserController', 'profile')
    ->middleware('auth');

// Multiple middlewares
$router->get('/admin/users', 'Admin\UserController', 'index')
    ->middleware(['auth', 'admin']);

// Group middleware
$router->group('/admin', ['auth', 'admin'], function($router) {
    $router->get('/dashboard', 'Admin\DashboardController', 'index');
    $router->get('/settings', 'Admin\SettingController', 'index');
});
```

### 2. Middleware ພ້ອມ Parameters:

```php
$router->get('/posts/{id}', 'PostController', 'edit')
    ->middleware(['auth', 'can:edit,post']);

// ໃນ Middleware
class CanMiddleware implements Middleware
{
    public function handle(Request $request, Closure $next, $action, $resource)
    {
        if (!Auth::can($action, $resource)) {
            return redirect('/403');
        }
        return $next($request);
    }
}
```

## 7.6 RESTful Routing

### 1. Resource Routes:

```php
// ສ້າງ RESTful routes ທັງໝົດ
$router->resource('products', 'ProductController');

// ເທົ່າກັບການກຳນົດ routes ດັ່ງນີ້:
$router->get('/products', 'ProductController', 'index');
$router->get('/products/create', 'ProductController', 'create');
$router->post('/products', 'ProductController', 'store');
$router->get('/products/{id}', 'ProductController', 'show');
$router->get('/products/{id}/edit', 'ProductController', 'edit');
$router->put('/products/{id}', 'ProductController', 'update');
$router->delete('/products/{id}', 'ProductController', 'destroy');
```

### 2. Resource Routes ທີ່ກຳນົດເອງ:

```php
// ເລືອກສະເພາະ actions ທີ່ຕ້ອງການ
$router->resource('photos', 'PhotoController', [
    'only' => ['index', 'show']
]);

// ຍົກເວັ້ນບາງ actions
$router->resource('posts', 'PostController', [
    'except' => ['delete']
]);

// ເພີ່ມ routes ພິເສດ
$router->resource('orders', 'OrderController');
$router->get('/orders/{id}/cancel', 'OrderController', 'cancel');
$router->get('/orders/{id}/invoice', 'OrderController', 'invoice');
```

## 7.7 ຕົວຢ່າງການໃຊ້ງານແບບສົມບູນ

```php
// routes/web.php
return function($router) {
    // Public routes
    $router->get('/', 'HomeController', 'index')->name('home');
    $router->get('/about', 'PageController', 'about')->name('about');
    $router->get('/contact', 'PageController', 'contact')->name('contact');
    
    // Authentication routes
    $router->group('/auth', [], function($router) {
        $router->get('/login', 'AuthController', 'login')
            ->name('auth.login')
            ->middleware('guest');
            
        $router->post('/login', 'AuthController', 'doLogin')
            ->middleware(['guest', 'csrf']);
            
        $router->get('/register', 'AuthController', 'register')
            ->name('auth.register')
            ->middleware('guest');
            
        $router->post('/register', 'AuthController', 'doRegister')
            ->middleware(['guest', 'csrf']);
            
        $router->post('/logout', 'AuthController', 'logout')
            ->name('auth.logout')
            ->middleware(['auth', 'csrf']);
    });
    
    // User routes
    $router->group('/user', ['auth'], function($router) {
        $router->get('/profile', 'UserController', 'profile')
            ->name('user.profile');
            
        $router->post('/profile', 'UserController', 'updateProfile')
            ->middleware('csrf');
            
        $router->get('/orders', 'UserController', 'orders')
            ->name('user.orders');
    });
    
    // Admin routes
    $router->group('/admin', ['auth', 'admin'], function($router) {
        $router->get('/', 'Admin\DashboardController', 'index')
            ->name('admin.dashboard');
            
        // Users management
        $router->resource('users', 'Admin\UserController', [
            'names' => [
                'index' => 'admin.users.index',
                'create' => 'admin.users.create',
                'store' => 'admin.users.store',
                'show' => 'admin.users.show',
                'edit' => 'admin.users.edit',
                'update' => 'admin.users.update',
                'destroy' => 'admin.users.destroy'
            ]
        ]);
        
        // Products management
        $router->resource('products', 'Admin\ProductController');
        
        // Orders management
        $router->get('/orders', 'Admin\OrderController', 'index')
            ->name('admin.orders.index');
            
        $router->get('/orders/{id}', 'Admin\OrderController', 'show')
            ->name('admin.orders.show')
            ->where(['id' => '[0-9]+']);
            
        $router->post('/orders/{id}/status', 'Admin\OrderController', 'updateStatus')
            ->name('admin.orders.status.update')
            ->middleware('csrf');
    });
    
    // API routes
    $router->group('/api', ['api'], function($router) {
        $router->get('/products', 'Api\ProductController', 'index');
        $router->get('/products/{id}', 'Api\ProductController', 'show')
            ->where(['id' => '[0-9]+']);
        
        $router->group('/user', ['auth:api'], function($router) {
            $router->get('/profile', 'Api\UserController', 'profile');
            $router->put('/profile', 'Api\UserController', 'updateProfile');
        });
    });
    
    // Error pages
    $router->fallback('ErrorController', 'notFound');
});
```

## 7.8 ການຈັດການກັບ Route Caching

```php
// ການສ້າງ route cache
$router->cache();

// ການລຶບ route cache
$router->clearCache();

// ການໃຊ້ງານ route cache
if ($router->hasCache()) {
    $router->loadCache();
} else {
    $router->loadRoutes();
}
```

## 7.9 ຂໍ້ແນະນຳແລະວິທີປະຕິບັດທີ່ດີ

1. **ການຈັດລະບຽບ Routes**
   - ຈັດກຸ່ມ routes ທີ່ກ່ຽວຂ້ອງກັນ
   - ໃຊ້ຊື່ routes ທີ່ມີຄວາມໝາຍ
   - ຈັດລຽງ routes ຕາມລຳດັບຄວາມສຳຄັນ

2. **ການຮັກສາຄວາມປອດໄພ**
   - ໃຊ້ middleware ເພື່ອກວດສອບສິດ
   - ປ້ອງກັນ CSRF ສຳລັບ forms
   - ກວດສອບ parameters

3. **Performance**
   - ໃຊ້ route caching ໃນ production
   - ຫຼີກລ່ຽງການໃຊ້ regex ທີ່ຊັບຊ້ອນເກີນໄປ
   - ຈຳກັດຈຳນວນ parameters

4. **ການບຳລຸງຮັກສາ**
   - ແຍກ routes ເປັນຫຼາຍໄຟລ໌ຕາມຄວາມເໝາະສົມ
   - ໃຊ້ຄຳອະທິບາຍທີ່ຈະແຈ້ງ
   - ຮັກສາມາດຕະຖານການຕັ້ງຊື່