# ບົດທີ 9: Security ໃນ JCMVC Framework

## 9.1 CSRF Protection

CSRF (Cross-Site Request Forgery) ແມ່ນການໂຈມຕີທີ່ບັງຄັບໃຫ້ຜູ້ໃຊ້ດຳເນີນການທີ່ບໍ່ຕ້ອງການ. JCMVC ມີລະບົບປ້ອງກັນ CSRF ດັ່ງນີ້:

### 9.1.1 ການໃຊ້ CSRF Token

```php
// ໃນ form HTML:
<form method="POST" action="/users/create">
    <?= $this->csrf() ?>
    <!-- form fields -->
</form>

// ໃນ Controller:
if (!$this->validateCsrf()) {
    throw new Exception('Invalid CSRF token');
}
```

### 9.1.2 CsrfMiddleware

```php
// ການຕັ້ງຄ່າ middleware ໃນ routes:
$router->post('/users/create', 'UserController', 'create', ['CsrfMiddleware']);
```

## 9.2 XSS Prevention

XSS (Cross-Site Scripting) ແມ່ນການໂຈມຕີໂດຍການສັກ script ທີ່ເປັນອັນຕະລາຍ. JCMVC ມີວິທີປ້ອງກັນດັ່ງນີ້:

### 9.2.1 HTML Escaping

```php
// ໃນ View:
<div class="user-content">
    <?= $this->escape($userContent) ?>
</div>

// ໃນ Controller:
$this->set('userContent', $this->escape($content));
```

### 9.2.2 Content Security Policy

```php
// ໃນ Response:
$response->setHeader('Content-Security-Policy', "default-src 'self'");
```

## 9.3 SQL Injection Prevention

SQL Injection ແມ່ນການໂຈມຕີໂດຍການສັກຄຳສັ່ງ SQL. JCMVC ມີກົນໄກປ້ອງກັນດັ່ງນີ້:

### 9.3.1 Prepared Statements

```php
// ການໃຊ້ Query Builder:
$users = User::where('username', $username)->first();

// ການໃຊ້ Database class:
$db = Database::getInstance();
$result = $db->query("SELECT * FROM users WHERE id = ?", [$id]);
```

### 9.3.2 Parameter Binding

```php
// ຕົວຢ່າງການ bind parameters:
$stmt = $db->prepare("INSERT INTO users (name, email) VALUES (?, ?)");
$stmt->execute([$name, $email]);
```

## 9.4 Session Security

### 9.4.1 Session Configuration

```php
// ການຕັ້ງຄ່າ session ໃນ config/session.php:
return [
    'name' => 'JCSESSID',
    'lifetime' => 7200,
    'path' => '/',
    'domain' => '',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax'
];
```

### 9.4.2 Session Management

```php
// ການໃຊ້ Session class:
$session = new Session();
$session->set('user_id', $userId);
$session->regenerate(); // ສ້າງ session ID ໃໝ່

// ການທຳລາຍ session:
$session->destroy();
```

## 9.5 Input Validation

### 9.5.1 ການໃຊ້ Validator Class

```php
$validator = new Validator($_POST, [
    'username' => 'required|alpha_num|min:3',
    'email' => 'required|email',
    'password' => 'required|min:8'
]);

if (!$validator->validate()) {
    $errors = $validator->getErrors();
    // ຈັດການກັບຂໍ້ຜິດພາດ
}
```

### 9.5.2 Sanitization

```php
// ການທຳຄວາມສະອາດຂໍ້ມູນ input:
$email = filter_var($_POST['email'], FILTER_SANITIZE_EMAIL);
$url = filter_var($_POST['url'], FILTER_SANITIZE_URL);
```

## 9.6 File Upload Security

### 9.6.1 ການກວດສອບໄຟລ໌

```php
// ຕົວຢ່າງການກວດສອບການອັບໂຫຼດໄຟລ໌:
if ($request->hasFile('document')) {
    $file = $request->file('document');
    
    // ກວດສອບຂະໜາດໄຟລ໌
    if ($file['size'] > 5242880) { // 5MB
        throw new Exception('File too large');
    }
    
    // ກວດສອບປະເພດໄຟລ໌
    $allowedTypes = ['jpg', 'png', 'pdf'];
    $extension = pathinfo($file['name'], PATHINFO_EXTENSION);
    if (!in_array($extension, $allowedTypes)) {
        throw new Exception('Invalid file type');
    }
    
    // ຍ້າຍໄຟລ໌ໄປບ່ອນປອດໄພ
    $newName = uniqid() . '.' . $extension;
    move_uploaded_file($file['tmp_name'], 'uploads/' . $newName);
}
```

## 9.7 Error Handling & Logging

### 9.7.1 Error Configuration

```php
// ການຕັ້ງຄ່າການຈັດການຂໍ້ຜິດພາດໃນ production:
error_reporting(0);
ini_set('display_errors', '0');
ini_set('log_errors', '1');
ini_set('error_log', 'logs/error.log');
```

### 9.7.2 Custom Error Handling

```php
// ການຈັດການຂໍ້ຜິດພາດໃນ ErrorController:
class ErrorController extends Controller
{
    public function notFound()
    {
        $this->response->setStatusCode(404);
        return $this->render('error/404');
    }
    
    public function serverError($exception)
    {
        $this->response->setStatusCode(500);
        $this->log($exception->getMessage(), 'error');
        return $this->render('error/500');
    }
}
```

## 9.8 Best Practices

1. ເປີດໃຊ້ HTTPS ສະເໝີ
2. ອັບເດດ dependencies ເປັນປະຈຳ
3. ເຂົ້າລະຫັດຂໍ້ມູນທີ່ສຳຄັນ
4. ຈຳກັດສິດການເຂົ້າເຖິງໄຟລ໌ແລະໂຟນເດີ
5. ບັນທຶກ log ການເຂົ້າເຖິງແລະການດຳເນີນການທີ່ສຳຄັນ
6. ກວດສອບການ authenticate ແລະ authorize ຢ່າງເຂັ້ມງວດ
7. ຮັກສາຂໍ້ມູນ configuration ໄວ້ໃນໄຟລ໌ .env
8. ໃຊ້ prepared statements ສະເໝີເມື່ອຕ້ອງການ query ຖານຂໍ້ມູນ
9. ຕັ້ງຄ່າ headers ດ້ານຄວາມປອດໄພທີ່ເໝາະສົມ
10. ມີແຜນຮັບມືກັບເຫດການດ້ານຄວາມປອດໄພ

## 9.9 Security Headers

```php
// ການຕັ້ງຄ່າ security headers:
$response->setHeaders([
    'X-Frame-Options' => 'SAMEORIGIN',
    'X-XSS-Protection' => '1; mode=block',
    'X-Content-Type-Options' => 'nosniff',
    'Referrer-Policy' => 'strict-origin-when-cross-origin',
    'Strict-Transport-Security' => 'max-age=31536000; includeSubDomains'
]);
```

## 9.10 ການຕິດຕາມແລະປ້ອງກັນການໂຈມຕີ

### 9.10.1 Rate Limiting

```php
// ການໃຊ້ RateLimitMiddleware:
$router->post('/api/login', 'AuthController', 'login', ['RateLimitMiddleware']);
```

### 9.10.2 Request Logging

```php
// ການບັນທຶກ request ທີ່ໜ້າສົງໄສ:
if ($this->isRequestSuspicious()) {
    $this->log(sprintf(
        'Suspicious request from IP %s to %s',
        $request->getClientIp(),
        $request->getPath()
    ), 'warning');
}
```

## ບົດສະຫຼຸບ

ການຮັກສາຄວາມປອດໄພແມ່ນສິ່ງສຳຄັນທີ່ສຸດໃນການພັດທະນາເວັບແອັບພລິເຄຊັນ. JCMVC Framework ໄດ້ສະໜອງເຄື່ອງມືແລະກົນໄກຫຼາຍຢ່າງເພື່ອຊ່ວຍປົກປ້ອງແອັບພລິເຄຊັນຂອງທ່ານ. ການນຳໃຊ້ເຄື່ອງມືເຫຼົ່ານີ້ຢ່າງຖືກຕ້ອງແລະປະຕິບັດຕາມແນວທາງປະຕິບັດທີ່ດີທີ່ສຸດຈະຊ່ວຍຫຼຸດຜ່ອນຄວາມສ່ຽງດ້ານຄວາມປອດໄພໄດ້ຫຼາຍ.