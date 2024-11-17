# ບົດທີ 10: Advanced Features ໃນ JCMVC Framework

## 10.1 Middleware System

Middleware ໃນ JCMVC ເປັນຊັ້ນກາງທີ່ຈັດການ request/response. 

### 10.1.1 ການສ້າງ Middleware

```php
class AuthMiddleware implements Middleware 
{
    public function handle(Request $request, Closure $next)
    {
        if (!isset($_SESSION['user'])) {
            return redirect('/login');
        }
        return $next($request);
    }
}
```

### 10.1.2 ການໃຊ້ງານ Middleware

```php
// ໃຊ້ກັບ route ໂດຍກົງ
$router->get('/admin', 'AdminController', 'index', ['AuthMiddleware']);

// ໃຊ້ກັບ route group
$router->group('/admin', ['AuthMiddleware'], function($router) {
    $router->get('/', 'AdminController', 'index');
    $router->get('/users', 'AdminController', 'users');
});
```

## 10.2 Caching System

### 10.2.1 File Cache

```php
// ການຕັ້ງຄ່າ cache
$cache = [
    'driver' => 'file',
    'path' => 'cache',
    'prefix' => 'jc_',
    'ttl' => 3600
];

// ການໃຊ້ງານ cache
$cache->set('key', 'value', 3600);
$value = $cache->get('key');
$cache->delete('key');
```

### 10.2.2 Database Query Cache

```php
// Cache ຜົນການ query
$users = $db->query("SELECT * FROM users", [], true); // ໃຊ້ cache

// ລຶບ cache
$db->clearCache();
```

## 10.3 Error Handling

### 10.3.1 Exception Handler

```php
// ການຈັດການ exceptions
try {
    // code ທີ່ອາດຈະເກີດຂໍ້ຜິດພາດ
} catch (DatabaseException $e) {
    $this->log($e->getMessage(), 'error');
    return $this->error('Database error occurred');
} catch (ValidationException $e) {
    return $this->error($e->getMessage(), 400);
} catch (Exception $e) {
    return $this->error('An unexpected error occurred');
}
```

### 10.3.2 Custom Error Pages

```php
// views/error/404.php
<div class="error-page">
    <h1>404 Not Found</h1>
    <p><?= $message ?></p>
</div>

// views/error/500.php
<div class="error-page">
    <h1>500 Server Error</h1>
    <p><?= $debug ? $error->getMessage() : 'An error occurred' ?></p>
</div>
```

## 10.4 Logging System

### 10.4.1 ການຕັ້ງຄ່າ Logger

```php
// config/services.php
'logger' => [
    'path' => 'logs',
    'default' => 'single',
    'channels' => [
        'single' => [
            'driver' => 'single',
            'path' => 'logs/app.log',
            'level' => 'debug'
        ],
        'daily' => [
            'driver' => 'daily',
            'path' => 'logs/app.log',
            'days' => 14
        ]
    ]
]
```

### 10.4.2 ການໃຊ້ງານ Logger

```php
// ບັນທຶກຂໍ້ຄວາມ
Helper::log('User logged in', 'info');
Helper::log('Database connection failed', 'error');

// ບັນທຶກຂໍ້ມູນເພີ່ມເຕີມ
Helper::log('Payment processed', 'info', [
    'user_id' => $userId,
    'amount' => $amount,
    'status' => $status
]);
```

## 10.5 File Upload System

### 10.5.1 ການຕັ້ງຄ່າ File Upload

```php
// config/app.php
'upload' => [
    'max_size' => 5242880, // 5MB
    'allowed_types' => ['jpg', 'png', 'pdf'],
    'upload_path' => 'uploads/',
    'encrypt_name' => true
]
```

### 10.5.2 ການຈັດການ File Upload

```php
public function upload(Request $request)
{
    if ($request->hasFile('document')) {
        $file = $request->file('document');
        
        // ກວດສອບຂະໜາດແລະປະເພດໄຟລ໌
        $validator = new FileValidator($file, [
            'size' => '5M',
            'types' => ['jpg', 'png', 'pdf']
        ]);
        
        if ($validator->validate()) {
            $fileName = $this->moveUploadedFile($file);
            return $this->success(['file' => $fileName]);
        }
        
        return $this->error($validator->getErrors());
    }
}

private function moveUploadedFile($file)
{
    $fileName = uniqid() . '.' . $file['extension'];
    $path = 'uploads/' . $fileName;
    
    move_uploaded_file($file['tmp_name'], $path);
    return $fileName;
}
```

## 10.6 Form Validation

### 10.6.1 ການສ້າງກົດການກວດສອບ

```php
// ການກຳນົດກົດການກວດສອບ
$rules = [
    'username' => 'required|alpha_num|min:3|max:20',
    'email' => 'required|email|unique:users',
    'password' => 'required|min:8|confirmed',
    'age' => 'required|integer|min:18'
];

// ຂໍ້ຄວາມສະເພາະ
$messages = [
    'username.required' => 'ກະລຸນາປ້ອນຊື່ຜູ້ໃຊ້',
    'email.unique' => 'ອີເມວນີ້ຖືກໃຊ້ງານແລ້ວ'
];
```

### 10.6.2 ການໃຊ້ງານ Validator

```php
public function register(Request $request)
{
    $validator = new Validator($request->all(), [
        'username' => 'required|alpha_num|min:3',
        'email' => 'required|email|unique:users',
        'password' => 'required|min:8|confirmed'
    ]);

    if (!$validator->validate()) {
        return $this->error($validator->getErrors(), 422);
    }

    // ດຳເນີນການລົງທະບຽນ
}
```

## 10.7 Authentication System

### 10.7.1 ການ Login

```php
public function login(Request $request)
{
    $credentials = $request->only(['email', 'password']);
    
    if (Auth::attempt($credentials)) {
        return $this->redirect('/dashboard');
    }
    
    return $this->error('Invalid credentials');
}
```

### 10.7.2 ການກວດສອບການ Login

```php
// ໃນ middleware
if (!Auth::check()) {
    return $this->redirect('/login');
}

// ດຶງຂໍ້ມູນຜູ້ໃຊ້ປັດຈຸບັນ
$user = Auth::user();
```

## 10.8 Authorization System

### 10.8.1 ການກຳນົດສິດ

```php
// ການກຳນົດບົດບາດ
class Roles
{
    const ADMIN = 'admin';
    const EDITOR = 'editor';
    const USER = 'user';
}

// ການກວດສອບສິດ
if (!$user->hasRole(Roles::ADMIN)) {
    return $this->error('Unauthorized', 403);
}
```

### 10.8.2 Permission System

```php
// ການກຳນົດສິດການເຂົ້າເຖິງ
$permissions = [
    'post.create' => ['admin', 'editor'],
    'post.edit' => ['admin', 'editor'],
    'post.delete' => ['admin']
];

// ການກວດສອບສິດການເຂົ້າເຖິງ
if (!$user->can('post.delete')) {
    return $this->error('Permission denied', 403);
}
```

## 10.9 Event System

### 10.9.1 ການກຳນົດ Events

```php
// ການສ້າງ event
class UserRegistered
{
    public $user;
    
    public function __construct($user)
    {
        $this->user = $user;
    }
}
```

### 10.9.2 Event Listeners

```php
// ການຈັດການ event
class SendWelcomeEmail
{
    public function handle(UserRegistered $event)
    {
        $user = $event->user;
        // ສົ່ງອີເມວຕ້ອນຮັບ
    }
}
```

## 10.10 Task Scheduling

### 10.10.1 ການຕັ້ງຄ່າ Cron Jobs

```php
// config/schedule.php
return [
    'tasks' => [
        [
            'command' => 'cleanup:logs',
            'schedule' => '0 0 * * *' // ທຸກມື້ເວລາທ່ຽງຄືນ
        ],
        [
            'command' => 'backup:run',
            'schedule' => '0 1 * * *' // ທຸກມື້ເວລາ 1 ໂມງເຊົ້າ
        ]
    ]
];
```

### 10.10.2 Task Implementation

```php
// ການສ້າງ task
class CleanupLogsTask
{
    public function handle()
    {
        // ລຶບ log files ເກົ່າ
        $files = glob('logs/*.log');
        foreach ($files as $file) {
            if (time() - filemtime($file) > 30 * 86400) {
                unlink($file);
            }
        }
    }
}
```

## ບົດສະຫຼຸບ

JCMVC Framework ມີ features ຂັ້ນສູງຫຼາຍຢ່າງທີ່ຊ່ວຍໃຫ້ການພັດທະນາເວັບແອັບພລິເຄຊັນມີປະສິດທິພາບ ແລະ ປອດໄພ. ການເຂົ້າໃຈແລະນຳໃຊ້ features ເຫຼົ່ານີ້ຢ່າງຖືກຕ້ອງຈະຊ່ວຍໃຫ້ການພັດທະນາເປັນໄປຢ່າງມີປະສິດທິພາບ ແລະ ສາມາດສ້າງແອັບພລິເຄຊັນທີ່ມີຄຸນນະພາບສູງໄດ້.