# ບົດທີ 11: API Development ໃນ JCMVC Framework

## 11.1 RESTful API ພື້ນຖານ

### 11.1.1 ການສ້າງ API Controller

```php
class ApiController extends Controller 
{
    protected ?string $layout = null;  // ບໍ່ໃຊ້ layout ສຳລັບ API
    
    public function __construct()
    {
        parent::__construct();
        $this->response->setHeader('Content-Type', 'application/json');
    }
    
    protected function success($data, string $message = 'Success'): void
    {
        $this->json([
            'success' => true,
            'message' => $message,
            'data' => $data
        ]);
    }
    
    protected function error(string $message, int $code = 400): void
    {
        $this->json([
            'success' => false,
            'message' => $message
        ], $code);
    }
}
```

### 11.1.2 ການກຳນົດ API Routes

```php
// routes/api.php
$router->group('/api', [], function($router) {
    // Public endpoints
    $router->post('/login', 'AuthController', 'login');
    $router->post('/register', 'AuthController', 'register');
    
    // Protected endpoints
    $router->group('/v1', ['ApiAuthMiddleware'], function($router) {
        $router->get('/users', 'UserController', 'index');
        $router->get('/users/{id}', 'UserController', 'show');
        $router->post('/users', 'UserController', 'store');
        $router->put('/users/{id}', 'UserController', 'update');
        $router->delete('/users/{id}', 'UserController', 'destroy');
    });
});
```

## 11.2 API Authentication

### 11.2.1 JWT Authentication

```php
class JwtAuth 
{
    private string $key;
    
    public function __construct()
    {
        $this->key = getenv('JWT_SECRET');
    }
    
    public function createToken(array $payload): string 
    {
        $header = $this->base64UrlEncode(json_encode([
            'typ' => 'JWT',
            'alg' => 'HS256'
        ]));
        
        $payload = $this->base64UrlEncode(json_encode(array_merge(
            $payload,
            ['exp' => time() + 3600]  // 1 hour expiration
        )));
        
        $signature = $this->base64UrlEncode(
            hash_hmac('sha256', "$header.$payload", $this->key, true)
        );
        
        return "$header.$payload.$signature";
    }
    
    public function validateToken(string $token): ?array 
    {
        $parts = explode('.', $token);
        if (count($parts) !== 3) {
            return null;
        }
        
        [$header, $payload, $signature] = $parts;
        
        $validSignature = $this->base64UrlEncode(
            hash_hmac('sha256', "$header.$payload", $this->key, true)
        );
        
        if ($signature !== $validSignature) {
            return null;
        }
        
        $payload = json_decode($this->base64UrlDecode($payload), true);
        
        if ($payload['exp'] < time()) {
            return null;
        }
        
        return $payload;
    }
    
    private function base64UrlEncode(string $data): string 
    {
        return rtrim(strtr(base64_encode($data), '+/', '-_'), '=');
    }
    
    private function base64UrlDecode(string $data): string 
    {
        return base64_decode(strtr($data, '-_', '+/') . str_repeat('=', 3 - (3 + strlen($data)) % 4));
    }
}
```

### 11.2.2 API Authentication Middleware

```php
class ApiAuthMiddleware implements Middleware 
{
    public function handle(Request $request, Closure $next)
    {
        $token = $request->getHeader('Authorization');
        if (!$token) {
            return $this->unauthorized('No token provided');
        }
        
        $token = str_replace('Bearer ', '', $token);
        $jwt = new JwtAuth();
        $payload = $jwt->validateToken($token);
        
        if (!$payload) {
            return $this->unauthorized('Invalid token');
        }
        
        $request->setAttribute('user', $payload);
        return $next($request);
    }
    
    private function unauthorized(string $message): Response 
    {
        $response = new Response();
        return $response->json([
            'success' => false,
            'message' => $message
        ], 401);
    }
}
```

## 11.3 Rate Limiting

### 11.3.1 Rate Limit Configuration

```php
// config/api.php
return [
    'rate_limit' => [
        'enabled' => true,
        'max_requests' => 60,
        'decay_minutes' => 1,
        'by_ip' => true,
        'by_auth' => true
    ]
];
```

### 11.3.2 Rate Limit Middleware

```php
class RateLimitMiddleware implements Middleware 
{
    private Database $db;
    private int $maxRequests;
    private int $decayMinutes;
    
    public function __construct()
    {
        $this->db = Database::getInstance();
        $config = require 'config/api.php';
        $this->maxRequests = $config['rate_limit']['max_requests'];
        $this->decayMinutes = $config['rate_limit']['decay_minutes'];
    }
    
    public function handle(Request $request, Closure $next)
    {
        $key = $this->resolveRequestSignature($request);
        
        if ($this->tooManyAttempts($key)) {
            return $this->tooManyAttemptsResponse($key);
        }
        
        $this->incrementAttempts($key);
        
        $response = $next($request);
        return $this->addRateLimitHeaders($response, $key);
    }
    
    private function resolveRequestSignature(Request $request): string 
    {
        $user = $request->getAttribute('user');
        return md5($user['id'] ?? $request->getClientIp());
    }
}
```

## 11.4 API Versioning

### 11.4.1 URL-based Versioning

```php
// routes/api.php
$router->group('/api', [], function($router) {
    // v1 endpoints
    $router->group('/v1', [], function($router) {
        $router->get('/users', 'Api\V1\UserController', 'index');
    });
    
    // v2 endpoints
    $router->group('/v2', [], function($router) {
        $router->get('/users', 'Api\V2\UserController', 'index');
    });
});
```

### 11.4.2 Header-based Versioning

```php
class ApiVersionMiddleware implements Middleware 
{
    public function handle(Request $request, Closure $next)
    {
        $version = $request->getHeader('Accept-Version') ?? 'v1';
        $request->setAttribute('api_version', $version);
        return $next($request);
    }
}
```

## 11.5 Response Formatting

### 11.5.1 Standard Response Format

```php
class ApiResponse 
{
    public static function success($data = null, string $message = 'Success', int $code = 200): array 
    {
        return [
            'success' => true,
            'message' => $message,
            'data' => $data,
            'code' => $code,
            'timestamp' => time()
        ];
    }
    
    public static function error(string $message, int $code = 400, $errors = null): array 
    {
        return [
            'success' => false,
            'message' => $message,
            'errors' => $errors,
            'code' => $code,
            'timestamp' => time()
        ];
    }
}
```

### 11.5.2 Response Transformation

```php
class UserTransformer 
{
    public function transform(array $user): array 
    {
        return [
            'id' => $user['id'],
            'name' => $user['name'],
            'email' => $user['email'],
            'created_at' => date('c', strtotime($user['created_at'])),
            'updated_at' => date('c', strtotime($user['updated_at']))
        ];
    }
    
    public function collection(array $users): array 
    {
        return array_map([$this, 'transform'], $users);
    }
}
```

## 11.6 API Documentation

### 11.6.1 OpenAPI/Swagger Specification

```php
/**
 * @OA\Info(
 *     title="JCMVC API",
 *     version="1.0.0",
 *     description="API documentation for JCMVC Framework"
 * )
 * 
 * @OA\Post(
 *     path="/api/login",
 *     summary="User login",
 *     @OA\RequestBody(
 *         @OA\JsonContent(
 *             type="object",
 *             @OA\Property(property="email", type="string"),
 *             @OA\Property(property="password", type="string")
 *         )
 *     ),
 *     @OA\Response(
 *         response=200,
 *         description="Successful login"
 *     )
 * )
 */
```

### 11.6.2 API Documentation Controller

```php
class ApiDocsController extends Controller 
{
    public function index()
    {
        return $this->render('api/docs', [
            'spec' => $this->generateApiSpec()
        ]);
    }
    
    private function generateApiSpec(): array 
    {
        // ສ້າງ OpenAPI specification
        return [
            'openapi' => '3.0.0',
            'info' => [
                'title' => 'JCMVC API',
                'version' => '1.0.0'
            ],
            'paths' => $this->getPaths()
        ];
    }
}
```

## 11.7 API Testing

### 11.7.1 API Test Case

```php
class ApiTestCase extends TestCase 
{
    protected function json(string $method, string $uri, array $data = []): Response 
    {
        return $this->call($method, $uri, $data, [], [], [
            'CONTENT_TYPE' => 'application/json',
            'Accept' => 'application/json'
        ]);
    }
    
    protected function assertJsonStructure(array $structure, $response): void 
    {
        $response = json_decode($response->getContent(), true);
        foreach ($structure as $key => $value) {
            $this->assertArrayHasKey($key, $response);
            if (is_array($value)) {
                $this->assertJsonStructure($value, $response[$key]);
            }
        }
    }
}
```

### 11.7.2 API Test Example

```php
class UserApiTest extends ApiTestCase 
{
    public function testUserCreation()
    {
        $response = $this->json('POST', '/api/v1/users', [
            'name' => 'Test User',
            'email' => 'test@example.com',
            'password' => 'password123'
        ]);
        
        $response->assertStatus(201)
            ->assertJsonStructure([
                'success',
                'message',
                'data' => [
                    'id',
                    'name',
                    'email',
                    'created_at'
                ]
            ]);
    }
}
```

## 11.8 API Security

### 11.8.1 CORS Configuration

```php
// config/cors.php
return [
    'allowed_origins' => ['http://localhost:3000'],
    'allowed_methods' => ['GET', 'POST', 'PUT', 'DELETE'],
    'allowed_headers' => ['Content-Type', 'Authorization'],
    'exposed_headers' => [],
    'max_age' => 86400,
    'supports_credentials' => true
];
```

### 11.8.2 CORS Middleware

```php
class CorsMiddleware implements Middleware 
{
    public function handle(Request $request, Closure $next)
    {
        $config = require 'config/cors.php';
        $response = $next($request);
        
        $origin = $request->getHeader('Origin');
        if (in_array($origin, $config['allowed_origins'])) {
            $response->setHeader('Access-Control-Allow-Origin', $origin)
                    ->setHeader('Access-Control-Allow-Methods', implode(',', $config['allowed_methods']))
                    ->setHeader('Access-Control-Allow-Headers', implode(',', $config['allowed_headers']))
                    ->setHeader('Access-Control-Max-Age', $config['max_age']);
        }
        
        return $response;
    }
}
```

## 11.9 API Caching

### 11.9.1 Response Caching

```php
class ApiCacheMiddleware implements Middleware 
{
    private $cache;
    
    public function handle(Request $request, Closure $next)
    {
        if ($request->getMethod() !== 'GET') {
            return $next($request);
        }
        
        $key = $this->getCacheKey($request);
        if ($response = $this->cache->get($key)) {
            return $response;
        }
        
        $response = $next($request);
        $this->cache->set($key, $response, 3600);
        return $response;
    }
    
    private function getCacheKey(Request $request): string 
    {
        return 'api:' . md5($request->getUri() . $request->getQueryString());
    }
}
```

### 11.9.2 Cache Invalidation

```php
class ApiController extends Controller 
{
    protected function invalidateCache(string $tag): void 
    {
        $this->cache->deleteByTag($tag);
    }
    
    public function update($id)
    {
        // ດຳເນີນການ update
        $this->invalidateCache('users');
    }
}
```

## ບົດສະຫຼຸບ

ການພັດທະນາ API ໃນ JCMVC Framework ມີເຄື່ອງມືແລະຄວາມສາມາດຫຼາຍຢ່າງທີ່ຊ່ວຍໃຫ້ການສ້າງ API ເປັນເລື່ອງງ່າຍແລະມີປະສິດທິພາບ. ການເຂົ້າໃຈແລະນຳໃຊ້ຄຸນສົມບັດຕ່າງໆເຫ