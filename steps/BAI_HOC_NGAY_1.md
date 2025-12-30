# Bài học Ngày 1: Routing, Controllers, Views

## Mục tiêu
- Hiểu cấu trúc ứng dụng FuelPHP
- So sánh với Laravel
- Thực hành tạo Controller và View mới
- Cấu hình Routing cơ bản

## 1. Hiểu cấu trúc ứng dụng

### Cấu trúc thư mục chính

```
fuel/app/
├── classes/
│   └── controller/          # Controllers (tương tự app/Http/Controllers trong Laravel)
│       └── welcome.php
├── views/                   # Views (tương tự resources/views trong Laravel)
│   └── welcome/
│       ├── index.php
│       └── hello.php
├── config/                  # Cấu hình (tương tự config/ trong Laravel)
│   ├── routes.php          # Routing config
│   └── config.php          # Main config
└── bootstrap.php           # Bootstrap file
```

### Entry Point

File: `public/index.php`

```php
// Định nghĩa constants
define('DOCROOT', __DIR__.DIRECTORY_SEPARATOR);
define('APPPATH', realpath(__DIR__.'/../fuel/app/').DIRECTORY_SEPARATOR);
define('COREPATH', realpath(__DIR__.'/../fuel/core/').DIRECTORY_SEPARATOR);

// Bootstrap
require APPPATH.'bootstrap.php';

// Execute request
$response = $routerequest();
$response->send(true);
```

### Bootstrap

File: `fuel/app/bootstrap.php`

```php
// Bootstrap framework
require COREPATH.'bootstrap.php';

// Register autoloader
\Autoloader::register();

// Set environment
Fuel::$env = Arr::get($_SERVER, 'FUEL_ENV', Fuel::DEVELOPMENT);

// Initialize framework
\Fuel::init('config.php');
```

## 2. Routing

### File: `fuel/app/config/routes.php`

**So sánh với Laravel:**

| Laravel | FuelPHP |
|---------|---------|
| `Route::get('/', ...)` | `'_root_' => 'welcome/index'` |
| `Route::get('/users', ...)` | `'users' => 'user/index'` |
| `Route::get('/users/{id}', ...)` | `'users/:id' => 'user/show'` |

### Ví dụ Routing

```php
return array(
    // Root route
    '_root_' => 'welcome/index',
    
    // Simple route
    'users' => 'user/index',
    
    // Route with parameter
    'users/:id' => 'user/show',
    
    // Named route
    'hello(/:name)?' => array('welcome/hello', 'name' => 'hello'),
    
    // Route with HTTP method
    'users/create' => array('user/create', 'method' => 'POST'),
    
    // Error routes
    '_404_' => 'welcome/404',
    '_500_' => 'welcome/500',
);
```

### Route Patterns

- `:id` - Required parameter
- `(/:name)?` - Optional parameter
- `:any` - Match anything
- `:segment` - Match single segment

### Thực hành: Thêm routes mới

1. Mở file `fuel/app/config/routes.php`
2. Thêm các routes sau:

```php
'blog' => 'blog/index',
'blog/:id' => 'blog/show',
'blog/create' => array('blog/create', 'method' => 'POST'),
```

## 3. Controllers

### Controller mẫu

File: `fuel/app/classes/controller/welcome.php`

```php
class Controller_Welcome extends Controller
{
    public function action_index()
    {
        return Response::forge(View::forge('welcome/index'));
    }
    
    public function action_hello()
    {
        return Response::forge(Presenter::forge('welcome/hello'));
    }
    
    public function action_404()
    {
        return Response::forge(Presenter::forge('welcome/404'), 404);
    }
}
```

### So sánh với Laravel Controller

| Laravel | FuelPHP |
|---------|---------|
| `class UserController` | `class Controller_User` |
| `public function index()` | `public function action_index()` |
| `return view('users.index')` | `return Response::forge(View::forge('user/index'))` |
| `return view('users.index', compact('users'))` | `return Response::forge(View::forge('user/index', array('users' => $users)))` |

### Quy tắc đặt tên Controller

1. **File name:** `user.php` (lowercase, underscore)
2. **Class name:** `Controller_User` (Controller_ prefix, PascalCase)
3. **Method name:** `action_index()` (action_ prefix)

### Thực hành: Tạo Controller mới

**Cách 1: Dùng Oil CLI**
```bash
php oil generate controller blog
```

**Cách 2: Tạo thủ công**

1. Tạo file: `fuel/app/classes/controller/blog.php`
2. Thêm code:

```php
<?php
class Controller_Blog extends Controller
{
    public function action_index()
    {
        $data = array(
            'title' => 'Blog Posts',
            'posts' => array('Post 1', 'Post 2', 'Post 3'),
        );
        return Response::forge(View::forge('blog/index', $data));
    }
    
    public function action_show($id)
    {
        $data = array(
            'title' => 'Blog Post #' . $id,
            'post' => 'Content of post ' . $id,
        );
        return Response::forge(View::forge('blog/show', $data));
    }
}
```

## 4. Views

### View Location

Views nằm trong: `fuel/app/views/`

Cấu trúc:
```
fuel/app/views/
├── welcome/
│   ├── index.php
│   └── hello.php
└── blog/
    ├── index.php
    └── show.php
```

### So sánh với Laravel Views

| Laravel | FuelPHP |
|---------|---------|
| `resources/views/users/index.blade.php` | `fuel/app/views/user/index.php` |
| `{{ $user->name }}` | `<?php echo $user->name; ?>` |
| `@foreach($users as $user)` | `<?php foreach($users as $user): ?>` |
| `@endforeach` | `<?php endforeach; ?>` |

### View mẫu

File: `fuel/app/views/welcome/index.php`

```php
<!DOCTYPE html>
<html>
<head>
    <title>Welcome</title>
</head>
<body>
    <h1>Welcome to FuelPHP</h1>
    <p>This is the welcome page.</p>
</body>
</html>
```

### Pass data to View

**Controller:**
```php
$data = array(
    'title' => 'My Page',
    'users' => $users,
);
return Response::forge(View::forge('user/index', $data));
```

**View:**
```php
<h1><?php echo $title; ?></h1>
<?php foreach($users as $user): ?>
    <p><?php echo $user->name; ?></p>
<?php endforeach; ?>
```

### Thực hành: Tạo View mới

1. Tạo thư mục: `fuel/app/views/blog/`
2. Tạo file: `fuel/app/views/blog/index.php`

```php
<!DOCTYPE html>
<html>
<head>
    <title><?php echo $title; ?></title>
</head>
<body>
    <h1><?php echo $title; ?></h1>
    <ul>
        <?php foreach($posts as $post): ?>
            <li><?php echo $post; ?></li>
        <?php endforeach; ?>
    </ul>
</body>
</html>
```

## 5. Presenters (tương tự View Composers trong Laravel)

### Khi nào dùng Presenter?

- Logic view phức tạp
- Cần xử lý data trước khi hiển thị
- Tách biệt logic khỏi view

### Presenter mẫu

File: `fuel/app/classes/presenter/welcome/hello.php`

```php
class Presenter_Welcome_Hello extends Presenter
{
    public function view()
    {
        $this->name = $this->name ?: 'Guest';
    }
}
```

### Sử dụng Presenter

**Controller:**
```php
return Response::forge(Presenter::forge('welcome/hello', array('name' => 'John')));
```

**View:** `fuel/app/views/welcome/hello.php`
```php
<h1>Hello, <?php echo $name; ?>!</h1>
```

## 6. Bài tập thực hành

### Bài tập 1: Tạo CRUD cơ bản cho Blog

1. **Tạo Controller:** `Controller_Blog`
   - `action_index()` - Hiển thị danh sách
   - `action_show($id)` - Hiển thị chi tiết
   - `action_create()` - Form tạo mới
   - `action_edit($id)` - Form chỉnh sửa

2. **Tạo Views:**
   - `blog/index.php` - Danh sách
   - `blog/show.php` - Chi tiết
   - `blog/create.php` - Form tạo
   - `blog/edit.php` - Form sửa

3. **Tạo Routes:**
   ```php
   'blog' => 'blog/index',
   'blog/:id' => 'blog/show',
   'blog/create' => 'blog/create',
   'blog/edit/:id' => 'blog/edit',
   ```

### Bài tập 2: So sánh với Laravel

Tạo một controller tương tự trong Laravel và so sánh:
- Cách đặt tên
- Cách return response
- Cách pass data
- Cách render view

## Checklist

- [ ] Hiểu cấu trúc thư mục FuelPHP
- [ ] Hiểu cách routing hoạt động
- [ ] Tạo được controller mới
- [ ] Tạo được view mới
- [ ] So sánh được với Laravel
- [ ] Hoàn thành bài tập thực hành

## Tài liệu tham khảo

- `docs/general/routing.html`
- `docs/general/controllers/`
- `docs/general/views.html`
- `fuel/app/classes/controller/welcome.php` - Controller mẫu
- `fuel/app/config/routes.php` - Routes mẫu

