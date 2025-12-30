# Ví dụ thực hành Ngày 1: Tạo Blog Controller và Views

## Mục tiêu
Tạo một controller và views đơn giản để hiểu cách FuelPHP hoạt động, so sánh với Laravel.

## Bước 1: Tạo Controller

### File: `fuel/app/classes/controller/blog.php`

```php
<?php
/**
 * Blog Controller
 * 
 * Ví dụ controller để học FuelPHP
 * So sánh với Laravel: app/Http/Controllers/BlogController.php
 */
class Controller_Blog extends Controller
{
    /**
     * Hiển thị danh sách bài viết
     * 
     * Laravel tương đương:
     * public function index() {
     *     return view('blog.index', ['posts' => $posts]);
     * }
     */
    public function action_index()
    {
        // Dữ liệu mẫu (sau này sẽ dùng Model)
        $posts = array(
            array(
                'id' => 1,
                'title' => 'Bài viết đầu tiên',
                'content' => 'Đây là nội dung bài viết đầu tiên...',
                'author' => 'Admin',
                'created_at' => '2024-01-01',
            ),
            array(
                'id' => 2,
                'title' => 'Bài viết thứ hai',
                'content' => 'Đây là nội dung bài viết thứ hai...',
                'author' => 'User',
                'created_at' => '2024-01-02',
            ),
            array(
                'id' => 3,
                'title' => 'Bài viết thứ ba',
                'content' => 'Đây là nội dung bài viết thứ ba...',
                'author' => 'Admin',
                'created_at' => '2024-01-03',
            ),
        );
        
        $data = array(
            'title' => 'Danh sách bài viết',
            'posts' => $posts,
        );
        
        // So sánh với Laravel:
        // Laravel: return view('blog.index', compact('posts'));
        // FuelPHP: return Response::forge(View::forge('blog/index', array('posts' => $posts)));
        return Response::forge(View::forge('blog/index', $data));
    }
    
    /**
     * Hiển thị chi tiết bài viết
     * 
     * Laravel tương đương:
     * public function show($id) {
     *     $post = Post::find($id);
     *     return view('blog.show', compact('post'));
     * }
     */
    public function action_show($id = null)
    {
        if ($id === null) {
            // Redirect về trang danh sách nếu không có ID
            return Response::redirect('blog');
        }
        
        // Dữ liệu mẫu (sau này sẽ dùng Model)
        $posts = array(
            1 => array(
                'id' => 1,
                'title' => 'Bài viết đầu tiên',
                'content' => 'Đây là nội dung đầy đủ của bài viết đầu tiên. Nội dung này sẽ được hiển thị chi tiết hơn...',
                'author' => 'Admin',
                'created_at' => '2024-01-01',
            ),
            2 => array(
                'id' => 2,
                'title' => 'Bài viết thứ hai',
                'content' => 'Đây là nội dung đầy đủ của bài viết thứ hai. Nội dung này sẽ được hiển thị chi tiết hơn...',
                'author' => 'User',
                'created_at' => '2024-01-02',
            ),
            3 => array(
                'id' => 3,
                'title' => 'Bài viết thứ ba',
                'content' => 'Đây là nội dung đầy đủ của bài viết thứ ba. Nội dung này sẽ được hiển thị chi tiết hơn...',
                'author' => 'Admin',
                'created_at' => '2024-01-03',
            ),
        );
        
        if (!isset($posts[$id])) {
            // 404 nếu không tìm thấy
            return Response::forge(Presenter::forge('welcome/404'), 404);
        }
        
        $data = array(
            'title' => $posts[$id]['title'],
            'post' => $posts[$id],
        );
        
        return Response::forge(View::forge('blog/show', $data));
    }
    
    /**
     * Form tạo bài viết mới
     * 
     * Laravel tương đương:
     * public function create() {
     *     return view('blog.create');
     * }
     */
    public function action_create()
    {
        $data = array(
            'title' => 'Tạo bài viết mới',
        );
        
        return Response::forge(View::forge('blog/create', $data));
    }
    
    /**
     * Xử lý form tạo bài viết
     * 
     * Laravel tương đương:
     * public function store(Request $request) {
     *     // Validate và lưu
     *     return redirect()->route('blog.index');
     * }
     */
    public function action_store()
    {
        // Lấy dữ liệu từ form
        $title = Input::post('title');
        $content = Input::post('content');
        
        // Validate (sẽ học ở ngày 3)
        if (empty($title) || empty($content)) {
            Session::set_flash('error', 'Vui lòng điền đầy đủ thông tin');
            return Response::redirect('blog/create');
        }
        
        // Lưu vào database (sẽ học ở ngày 2 với ORM)
        // Tạm thời chỉ redirect
        Session::set_flash('success', 'Bài viết đã được tạo thành công!');
        return Response::redirect('blog');
    }
}
```

## Bước 2: Tạo Views

### File: `fuel/app/views/blog/index.php`

```php
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title><?php echo $title; ?> - FuelPHP Blog</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
        }
        .post {
            border: 1px solid #ddd;
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 5px;
        }
        .post h2 {
            margin-top: 0;
        }
        .post-meta {
            color: #666;
            font-size: 0.9em;
        }
        .btn {
            display: inline-block;
            padding: 8px 16px;
            background: #883ced;
            color: white;
            text-decoration: none;
            border-radius: 4px;
        }
        .btn:hover {
            background: #af4cf0;
        }
        .flash-message {
            padding: 10px;
            margin-bottom: 20px;
            border-radius: 4px;
        }
        .flash-success {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }
        .flash-error {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }
    </style>
</head>
<body>
    <h1><?php echo $title; ?></h1>
    
    <?php if (Session::get_flash('success')): ?>
        <div class="flash-message flash-success">
            <?php echo Session::get_flash('success'); ?>
        </div>
    <?php endif; ?>
    
    <?php if (Session::get_flash('error')): ?>
        <div class="flash-message flash-error">
            <?php echo Session::get_flash('error'); ?>
        </div>
    <?php endif; ?>
    
    <p>
        <a href="<?php echo Uri::create('blog/create'); ?>" class="btn">Tạo bài viết mới</a>
    </p>
    
    <?php if (empty($posts)): ?>
        <p>Chưa có bài viết nào.</p>
    <?php else: ?>
        <?php foreach ($posts as $post): ?>
            <div class="post">
                <h2>
                    <a href="<?php echo Uri::create('blog/' . $post['id']); ?>">
                        <?php echo htmlspecialchars($post['title']); ?>
                    </a>
                </h2>
                <p><?php echo htmlspecialchars(substr($post['content'], 0, 150)) . '...'; ?></p>
                <div class="post-meta">
                    Tác giả: <?php echo htmlspecialchars($post['author']); ?> | 
                    Ngày đăng: <?php echo $post['created_at']; ?>
                </div>
            </div>
        <?php endforeach; ?>
    <?php endif; ?>
    
    <p><a href="<?php echo Uri::create('/'); ?>">← Về trang chủ</a></p>
</body>
</html>
```

### File: `fuel/app/views/blog/show.php`

```php
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title><?php echo htmlspecialchars($post['title']); ?> - FuelPHP Blog</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
        }
        .post {
            border: 1px solid #ddd;
            padding: 20px;
            border-radius: 5px;
        }
        .post-meta {
            color: #666;
            font-size: 0.9em;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 1px solid #eee;
        }
        .btn {
            display: inline-block;
            padding: 8px 16px;
            background: #883ced;
            color: white;
            text-decoration: none;
            border-radius: 4px;
        }
        .btn:hover {
            background: #af4cf0;
        }
    </style>
</head>
<body>
    <div class="post">
        <h1><?php echo htmlspecialchars($post['title']); ?></h1>
        <div class="post-meta">
            Tác giả: <?php echo htmlspecialchars($post['author']); ?> | 
            Ngày đăng: <?php echo $post['created_at']; ?>
        </div>
        <div class="post-content">
            <?php echo nl2br(htmlspecialchars($post['content'])); ?>
        </div>
    </div>
    
    <p>
        <a href="<?php echo Uri::create('blog'); ?>" class="btn">← Về danh sách</a>
    </p>
</body>
</html>
```

### File: `fuel/app/views/blog/create.php`

```php
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title><?php echo $title; ?> - FuelPHP Blog</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 600px;
            margin: 0 auto;
            padding: 20px;
        }
        .form-group {
            margin-bottom: 15px;
        }
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }
        input[type="text"],
        textarea {
            width: 100%;
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 4px;
            box-sizing: border-box;
        }
        textarea {
            min-height: 200px;
        }
        .btn {
            display: inline-block;
            padding: 10px 20px;
            background: #883ced;
            color: white;
            text-decoration: none;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }
        .btn:hover {
            background: #af4cf0;
        }
        .flash-message {
            padding: 10px;
            margin-bottom: 20px;
            border-radius: 4px;
        }
        .flash-error {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }
    </style>
</head>
<body>
    <h1><?php echo $title; ?></h1>
    
    <?php if (Session::get_flash('error')): ?>
        <div class="flash-message flash-error">
            <?php echo Session::get_flash('error'); ?>
        </div>
    <?php endif; ?>
    
    <?php echo Form::open(array('action' => 'blog/store')); ?>
        <div class="form-group">
            <?php echo Form::label('Tiêu đề', 'title'); ?>
            <?php echo Form::input('title', Input::post('title'), array('class' => 'form-control', 'required' => 'required')); ?>
        </div>
        
        <div class="form-group">
            <?php echo Form::label('Nội dung', 'content'); ?>
            <?php echo Form::textarea('content', Input::post('content'), array('class' => 'form-control', 'required' => 'required')); ?>
        </div>
        
        <div class="form-group">
            <?php echo Form::submit('submit', 'Tạo bài viết', array('class' => 'btn')); ?>
            <a href="<?php echo Uri::create('blog'); ?>" class="btn" style="background: #6c757d;">Hủy</a>
        </div>
    <?php echo Form::close(); ?>
    
    <p><a href="<?php echo Uri::create('blog'); ?>">← Về danh sách</a></p>
</body>
</html>
```

## Bước 3: Thêm Routes

### File: `fuel/app/config/routes.php`

Thêm các routes sau vào file:

```php
return array(
    // ... existing routes ...
    
    // Blog routes
    'blog' => 'blog/index',
    'blog/:id' => 'blog/show',
    'blog/create' => 'blog/create',
    'blog/store' => array('blog/store', 'method' => 'POST'),
);
```

## Bước 4: Test

1. Khởi động server:
```bash
php -S localhost:8000 -t public
```

2. Truy cập:
- http://localhost:8000/blog - Danh sách bài viết
- http://localhost:8000/blog/1 - Chi tiết bài viết
- http://localhost:8000/blog/create - Form tạo mới

## So sánh với Laravel

### Controller

**Laravel:**
```php
namespace App\Http\Controllers;

class BlogController extends Controller
{
    public function index()
    {
        return view('blog.index', ['posts' => $posts]);
    }
}
```

**FuelPHP:**
```php
class Controller_Blog extends Controller
{
    public function action_index()
    {
        return Response::forge(View::forge('blog/index', array('posts' => $posts)));
    }
}
```

### View

**Laravel (Blade):**
```blade
@foreach($posts as $post)
    <h2>{{ $post->title }}</h2>
@endforeach
```

**FuelPHP:**
```php
<?php foreach($posts as $post): ?>
    <h2><?php echo htmlspecialchars($post['title']); ?></h2>
<?php endforeach; ?>
```

### Routing

**Laravel:**
```php
Route::get('/blog', 'BlogController@index');
Route::get('/blog/{id}', 'BlogController@show');
```

**FuelPHP:**
```php
'blog' => 'blog/index',
'blog/:id' => 'blog/show',
```

## Checklist

- [ ] Tạo Controller_Blog với các action: index, show, create, store
- [ ] Tạo các views: index.php, show.php, create.php
- [ ] Thêm routes vào routes.php
- [ ] Test các trang hoạt động
- [ ] So sánh với Laravel để hiểu sự khác biệt

