# ບົດທີ 6: Views

## 6.1 ການສ້າງ View

### ໂຄງສ້າງພື້ນຖານຂອງ View File:

```php
<!-- views/users/index.php -->
<?php
/**
 * @var array $users - ລາຍການຜູ້ໃຊ້
 * @var string $title - ຫົວຂໍ້ໜ້າ
 */
?>

<!-- ກຳນົດ layout ທີ່ຈະໃຊ້ -->
<?php $this->setLayout('default'); ?>

<!-- ເນື້ອຫາຂອງໜ້າ -->
<div class="container">
    <h1><?= $this->escape($title) ?></h1>
    
    <div class="user-list">
        <?php foreach ($users as $user): ?>
            <div class="user-item">
                <h3><?= $this->escape($user->name) ?></h3>
                <p><?= $this->escape($user->email) ?></p>
            </div>
        <?php endforeach; ?>
    </div>
</div>
```

### ການສ້າງ Partial Views:

```php
<!-- views/partials/header.php -->
<header class="main-header">
    <nav>
        <a href="<?= $this->url('/') ?>">ໜ້າຫຼັກ</a>
        <a href="<?= $this->url('about') ?>">ກ່ຽວກັບ</a>
        <a href="<?= $this->url('contact') ?>">ຕິດຕໍ່</a>
    </nav>
</header>
```

## 6.2 ການໃຊ້ງານ Layout

### 1. ການສ້າງ Layout:

```php
<!-- views/layouts/default.php -->
<!DOCTYPE html>
<html lang="lo">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= $this->escape($title ?? 'JCMVC') ?></title>
    
    <!-- CSS -->
    <link rel="stylesheet" href="<?= $this->url('css/style.css') ?>">
</head>
<body>
    <!-- Include header partial -->
    <?= $this->partial('header') ?>
    
    <!-- Flash messages -->
    <?php if ($flash = $this->getFlash()): ?>
        <div class="alert alert-<?= $flash['type'] ?>">
            <?= $this->escape($flash['message']) ?>
        </div>
    <?php endif; ?>
    
    <!-- Main content -->
    <main>
        <?= $content ?>
    </main>
    
    <!-- Include footer partial -->
    <?= $this->partial('footer') ?>
    
    <!-- JavaScript -->
    <script src="<?= $this->url('js/main.js') ?>"></script>
</body>
</html>
```

### 2. ການໃຊ້ Layout:

```php
class HomeController extends Controller
{
    public function index()
    {
        // ໃຊ້ default layout
        $this->render('home/index', [
            'title' => 'ໜ້າຫຼັກ'
        ]);
    }
    
    public function custom()
    {
        // ປ່ຽນ layout
        $this->setLayout('custom');
        $this->render('home/custom');
    }
    
    public function api()
    {
        // ບໍ່ໃຊ້ layout
        $this->setLayout(null);
        $this->render('home/api');
    }
}
```

## 6.3 ການສົ່ງຂໍ້ມູນໄປຫາ View

### 1. ການສົ່ງຂໍ້ມູນຈາກ Controller:

```php
class ProductController extends Controller
{
    public function show($id)
    {
        $product = Product::find($id);
        $relatedProducts = Product::where('category_id', $product->category_id)
            ->where('id', '!=', $id)
            ->limit(4)
            ->get();
            
        $this->render('products/show', [
            'title' => $product->name,
            'product' => $product,
            'relatedProducts' => $relatedProducts,
            'categories' => Category::all()
        ]);
    }
}
```

### 2. ການໃຊ້ຂໍ້ມູນໃນ View:

```php
<!-- views/products/show.php -->
<div class="product-detail">
    <h1><?= $this->escape($product->name) ?></h1>
    
    <div class="price">
        <?= $this->formatMoney($product->price) ?>
    </div>
    
    <div class="description">
        <?= nl2br($this->escape($product->description)) ?>
    </div>
    
    <!-- ສະແດງສິນຄ້າທີ່ກ່ຽວຂ້ອງ -->
    <?php if (!empty($relatedProducts)): ?>
        <div class="related-products">
            <h3>ສິນຄ້າທີ່ກ່ຽວຂ້ອງ</h3>
            
            <div class="product-grid">
                <?php foreach ($relatedProducts as $related): ?>
                    <?= $this->partial('products/card', ['product' => $related]) ?>
                <?php endforeach; ?>
            </div>
        </div>
    <?php endif; ?>
</div>
```

## 6.4 Helper Functions ໃນ View

### 1. Built-in Helpers:

```php
<!-- ການໃຊ້ Helper Functions -->

<!-- URL Helper -->
<a href="<?= $this->url('products/show', ['id' => $product->id]) ?>">
    <?= $this->escape($product->name) ?>
</a>

<!-- Format Helpers -->
<div class="price">
    <?= $this->formatMoney($product->price) ?>
</div>
<div class="date">
    <?= $this->formatDate($product->created_at, 'd/m/Y H:i') ?>
</div>

<!-- HTML Helpers -->
<?= $this->csrfField() ?>

<!-- Asset Helpers -->
<img src="<?= $this->asset('images/logo.png') ?>" alt="Logo">
```

### 2. Custom Helpers:

```php
<!-- views/helpers/CustomHelper.php -->
<?php
class CustomHelper
{
    public static function statusBadge($status)
    {
        $classes = [
            'pending' => 'badge-warning',
            'completed' => 'badge-success',
            'cancelled' => 'badge-danger'
        ];
        
        $labels = [
            'pending' => 'ລໍຖ້າ',
            'completed' => 'ສຳເລັດ',
            'cancelled' => 'ຍົກເລີກ'
        ];
        
        $class = $classes[$status] ?? 'badge-secondary';
        $label = $labels[$status] ?? $status;
        
        return "<span class='badge {$class}'>{$label}</span>";
    }
}
```

## 6.5 ການຈັດການ Assets

### 1. ການຈັດການ CSS ແລະ JavaScript:

```php
<!-- views/layouts/default.php -->
<!DOCTYPE html>
<html>
<head>
    <!-- CSS -->
    <?php foreach ($this->getCss() as $css): ?>
        <link rel="stylesheet" href="<?= $this->asset($css) ?>">
    <?php endforeach; ?>
</head>
<body>
    <?= $content ?>
    
    <!-- JavaScript -->
    <?php foreach ($this->getJs() as $js): ?>
        <script src="<?= $this->asset($js) ?>"></script>
    <?php endforeach; ?>
</body>
</html>
```

### 2. ການເພີ່ມ Assets ໃນ Controller:

```php
class ShopController extends Controller
{
    public function index()
    {
        // ເພີ່ມ CSS
        $this->addCss([
            'css/shop.css',
            'css/products.css'
        ]);
        
        // ເພີ່ມ JavaScript
        $this->addJs([
            'js/shop.js',
            'js/cart.js'
        ]);
        
        $this->render('shop/index');
    }
}
```

## 6.6 ຕົວຢ່າງການໃຊ້ງານແບບສົມບູນ

### 1. Layout File:

```php
<!-- views/layouts/shop.php -->
<!DOCTYPE html>
<html lang="lo">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= $this->escape($title ?? 'ຮ້ານຄ້າອອນລາຍ') ?></title>
    
    <!-- CSS -->
    <link rel="stylesheet" href="<?= $this->asset('css/bootstrap.min.css') ?>">
    <link rel="stylesheet" href="<?= $this->asset('css/shop.css') ?>">
    <?php foreach ($this->getCss() as $css): ?>
        <link rel="stylesheet" href="<?= $this->asset($css) ?>">
    <?php endforeach; ?>
</head>
<body>
    <!-- Header -->
    <?= $this->partial('shop/header', [
        'categories' => Category::all(),
        'cartCount' => isset($_SESSION['cart']) ? count($_SESSION['cart']) : 0
    ]) ?>
    
    <!-- Flash Messages -->
    <?php if ($messages = $this->getFlash()): ?>
        <div class="container mt-3">
            <?php foreach ($messages as $type => $message): ?>
                <div class="alert alert-<?= $type ?> alert-dismissible fade show">
                    <?= $this->escape($message) ?>
                    <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
                </div>
            <?php endforeach; ?>
        </div>
    <?php endif; ?>
    
    <!-- Main Content -->
    <main class="py-4">
        <?= $content ?>
    </main>
    
    <!-- Footer -->
    <?= $this->partial('shop/footer') ?>
    
    <!-- JavaScript -->
    <script src="<?= $this->asset('js/bootstrap.bundle.min.js') ?>"></script>
    <script src="<?= $this->asset('js/shop.js') ?>"></script>
    <?php foreach ($this->getJs() as $js): ?>
        <script src="<?= $this->asset($js) ?>"></script>
    <?php endforeach; ?>
    
    <!-- Cart Modal -->
    <?= $this->partial('shop/cart-modal') ?>
</body>
</html>
```

### 2. Page View:

```php
<!-- views/shop/product.php -->
<?php
/**
 * @var Product $product
 * @var array $relatedProducts
 * @var array $reviews
 */
?>

<div class="container">
    <nav aria-label="breadcrumb">
        <ol class="breadcrumb">
            <li class="breadcrumb-item">
                <a href="<?= $this->url('/') ?>">ໜ້າຫຼັກ</a>
            </li>
            <li class="breadcrumb-item">
                <a href="<?= $this->url('category', ['id' => $product->category_id]) ?>">
                    <?= $this->escape($product->category->name) ?>
                </a>
            </li>
            <li class="breadcrumb-item active">
                <?= $this->escape($product->name) ?>
            </li>
        </ol>
    </nav>

    <div class="row">
        <!-- Product Images -->
        <div class="col-md-6">
            <div class="product-gallery">
                <img src="<?= $this->asset($product->image) ?>" 
                     alt="<?= $this->escape($product->name) ?>"
                     class="img-fluid">
                     
                <?php if (!empty($product->gallery)): ?>
                    <div class="thumbnails mt-3">
                        <?php foreach ($product->gallery as $image): ?>
                            <img src="<?= $this->asset($image) ?>" 
                                 alt="Gallery"
                                 class="thumbnail">
                        <?php endforeach; ?>
                    </div>
                <?php endif; ?>
            </div>
        </div>
        
        <!-- Product Info -->
        <div class="col-md-6">
            <h1><?= $this->escape($product->name) ?></h1>
            
            <div class="price mb-3">
                <?php if ($product->discount_price): ?>
                    <del class="text-muted">
                        <?= $this->formatMoney($product->price) ?>
                    </del>
                    <span class="text-danger h4">
                        <?= $this->formatMoney($product->discount_price) ?>
                    </span>
                <?php else: ?>
                    <span class="h4">
                        <?= $this->formatMoney($product->price) ?>
                    </span>
                <?php endif; ?>
            </div>
            
            <!-- Stock Status -->
            <div class="mb-3">
                <?php if ($product->in_stock): ?>
                    <span class="badge bg-success">ມີສິນຄ້າ</span>
                <?php else: ?>
                    <span class="badge bg-danger">ໝົດ</span>
                <?php endif; ?>
            </div>
            
            <!-- Add to Cart Form -->
            <?php if ($product->in_stock): ?>
                <form action="<?= $this->url('cart/add') ?>" 
                      method="POST"
                      class="add-to-cart-form">
                      
                    <?= $this->csrfField() ?>
                    <input type="hidden" name="product_id" 
                           value="<?= $product->id ?>">
                           
                    <div class="mb-3">
                        <label>ຈຳນວນ:</label>
                        <input type="number" name="quantity" 
                               value="1" min="1" max="<?= $product->stock ?>"
                               class="form-control w-auto">
                    </div>
                    
                    <button type="submit" class="btn btn-primary btn-lg">
                        ເພີ່ມໃສ່ກະຕ່າ
                    </button>
                </form>
            <?php endif; ?>
            
            <!-- Product Description -->
            <div class="mt-4">
                <h3>ລາຍລະອຽດ</h3>
                <?= nl2br($this->escape($product->description)) ?>
            </div>
        </div>
    </div>
<!-- Reviews Section -->
    <?php if (!empty($reviews)): ?>
        <div class="reviews mt-5">
            <h3>ຄຳເຫັນຈາກລູກຄ້າ (<?= count($reviews) ?>)</h3>
            
            <?php foreach ($reviews as $review): ?>
                <div class="review-item">
                    <div class="rating">
                        <?php for ($i = 1; $i <= 5; $i++): ?>
                            <i class="fas fa-star<?= $i <= $review->rating ? '' : '-o' ?>"></i>
                        <?php endfor; ?>
                    </div>
                    <p class="review-text">
                        <?= $this->escape($review->comment) ?>
                    </p>
                    <small class="text-muted">
                        <?= $this->escape($review->user->name) ?> - 
                        <?= $this->formatDate($review->created_at) ?>
                    </small>
                </div>
            <?php endforeach; ?>
        </div>
    <?php endif; ?>
    
    <!-- Related Products -->
    <?php if (!empty($relatedProducts)): ?>
        <div class="related-products mt-5">
            <h3>ສິນຄ້າທີ່ກ່ຽວຂ້ອງ</h3>
            
            <div class="row">
                <?php foreach ($relatedProducts as $related): ?>
                    <div class="col-md-3">
                        <?= $this->partial('shop/product-card', [
                            'product' => $related
                        ]) ?>
                    </div>
                <?php endforeach; ?>
            </div>
        </div>
    <?php endif; ?>
</div>

<!-- Add Review Modal -->
<?= $this->partial('shop/review-modal', [
    'product_id' => $product->id
]) ?>
```

### 3. Partial Views:

```php
<!-- views/partials/shop/product-card.php -->
<?php
/**
 * @var Product $product
 */
?>
<div class="card product-card">
    <img src="<?= $this->asset($product->image) ?>" 
         class="card-img-top"
         alt="<?= $this->escape($product->name) ?>">
         
    <div class="card-body">
        <h5 class="card-title">
            <a href="<?= $this->url('product', ['id' => $product->id]) ?>">
                <?= $this->escape($product->name) ?>
            </a>
        </h5>
        
        <div class="price">
            <?php if ($product->discount_price): ?>
                <del class="text-muted">
                    <?= $this->formatMoney($product->price) ?>
                </del>
                <span class="text-danger">
                    <?= $this->formatMoney($product->discount_price) ?>
                </span>
            <?php else: ?>
                <span>
                    <?= $this->formatMoney($product->price) ?>
                </span>
            <?php endif; ?>
        </div>
        
        <button class="btn btn-primary btn-sm add-to-cart"
                data-product-id="<?= $product->id ?>">
            ເພີ່ມໃສ່ກະຕ່າ
        </button>
    </div>
</div>

<!-- views/partials/shop/cart-modal.php -->
<div class="modal fade" id="cartModal">
    <div class="modal-dialog">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">ກະຕ່າສິນຄ້າ</h5>
                <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
            </div>
            
            <div class="modal-body">
                <!-- Cart items will be loaded here -->
            </div>
            
            <div class="modal-footer">
                <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                    ຊື້ສິນຄ້າຕໍ່
                </button>
                <a href="<?= $this->url('checkout') ?>" class="btn btn-primary">
                    ສັ່ງຊື້
                </a>
            </div>
        </div>
    </div>
</div>
```

## 6.7 ຂໍ້ແນະນຳແລະວິທີປະຕິບັດທີ່ດີ

1. **ການຈັດການ Views**
   - ແຍກ views ເປັນໂຟລເດີຕາມ sections
   - ໃຊ້ partials ສຳລັບ components ທີ່ໃຊ້ຊ້ຳ
   - Comment ກ່ຽວກັບຕົວແປທີ່ໃຊ້ໃນ view

2. **ການຮັກສາຄວາມປອດໄພ**
   - Escape ຂໍ້ມູນທີ່ສະແດງຜົນສະເໝີ
   - ໃຊ້ CSRF token ສຳລັບ forms
   - Validate ຂໍ້ມູນທັງ client ແລະ server side

3. **Performance**
   - ໃຊ້ caching ສຳລັບ views ທີ່ບໍ່ປ່ຽນແປງເລື້ອຍໆ
   - Minify CSS/JS files
   - Optimize images

4. **ການຈັດການ Assets**
   - ໃຊ້ versioning ສຳລັບ assets
   - ແຍກ CSS/JS files ຕາມຄວາມຈຳເປັນ
   - ໃຊ້ CDN ສຳລັບ libraries ທົ່ວໄປ

5. **ການຈັດການ Layouts**
   - ສ້າງ layouts ທີ່ເໝາະສົມກັບແຕ່ລະສ່ວນ
   - ໃຊ້ partial views ສຳລັບສ່ວນທີ່ໃຊ້ຊ້ຳ
   - ຮັກສາໂຄງສ້າງ HTML ໃຫ້ເປັນລະບຽບ

6. **Debugging**
   - ໃຊ້ comments ເພື່ອອະທິບາຍໂຄ້ດທີ່ຊັບຊ້ອນ
   - ສ້າງ debug views ສຳລັບການພັດທະນາ
   - ໃຊ້ error reporting ທີ່ເໝາະສົມ

7. **ການບຳລຸງຮັກສາ**
   - ຮັກສາມາດຕະຖານການຂຽນໂຄ້ດ
   - Documentation ທີ່ຈະແຈ້ງ
   - ທົບທວນແລະປັບປຸງ views ເປັນປະຈຳ