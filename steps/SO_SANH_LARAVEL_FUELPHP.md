# So sánh Laravel vs FuelPHP - Hướng dẫn chuyển đổi nhanh

Tài liệu này giúp developer có kinh nghiệm Laravel học FuelPHP nhanh nhất bằng cách so sánh trực tiếp.

## Bảng so sánh nhanh

| Khái niệm | Laravel | FuelPHP |
|-----------|---------|---------|
| **Entry Point** | `public/index.php` | `public/index.php` |
| **Config** | `.env` + `config/` | `fuel/app/config/` (theo environment) |
| **Routing** | `routes/web.php` | `fuel/app/config/routes.php` |
| **Controllers** | `app/Http/Controllers/` | `fuel/app/classes/controller/` |
| **Models** | `app/Models/` | `fuel/app/classes/model/` |
| **Views** | `resources/views/` | `fuel/app/views/` |
| **ORM** | Eloquent | FuelPHP ORM (package) |
| **CLI Tool** | `php artisan` | `php oil` |
| **Namespace** | PSR-4 | Custom (Controller_*, Model_*) |
| **Migrations** | `database/migrations/` | `fuel/app/migrations/` |

## 1. Routing

### Laravel
```php
// routes/web.php
Route::get('/', 'WelcomeController@index');
Route::get('/users', 'UserController@index');
Route::get('/users/{id}', 'UserController@show');
Route::post('/users', 'UserController@store');
```

### FuelPHP
```php
// fuel/app/config/routes.php
return array(
    '_root_' => 'welcome/index',
    'users' => 'user/index',
    'users/:id' => 'user/show',
    'users/create' => array('user/create', 'method' => 'POST'),
);
```

**Khác biệt:**
- FuelPHP dùng array config thay vì Route facade
- Route patterns: `:id` thay vì `{id}`
- Named routes: `array('controller/action', 'name' => 'route_name')`
- HTTP methods: `'method' => 'POST'` trong route config

## 2. Controllers

### Laravel
```php
// app/Http/Controllers/UserController.php
namespace App\Http\Controllers;

class UserController extends Controller
{
    public function index()
    {
        $users = User::all();
        return view('users.index', compact('users'));
    }
    
    public function show($id)
    {
        $user = User::find($id);
        return view('users.show', compact('user'));
    }
}
```

### FuelPHP
```php
// fuel/app/classes/controller/user.php
class Controller_User extends Controller
{
    public function action_index()
    {
        $users = Model_User::find('all');
        return Response::forge(View::forge('user/index', array('users' => $users)));
    }
    
    public function action_show($id)
    {
        $user = Model_User::find($id);
        return Response::forge(View::forge('user/show', array('user' => $user)));
    }
}
```

**Khác biệt:**
- Naming: `Controller_User` (underscore, không namespace)
- Actions: `action_index()` (prefix `action_`)
- Return: Phải return `Response::forge()` hoặc View/ViewModel
- Không có `$this->response` (deprecated từ v1.8)

## 3. Models & ORM

### Laravel (Eloquent)
```php
// app/Models/User.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    protected $fillable = ['name', 'email'];
    
    public function posts()
    {
        return $this->hasMany(Post::class);
    }
}

// Usage
$user = User::find(1);
$user->name = 'John';
$user->save();

$users = User::where('active', 1)->get();
```

### FuelPHP ORM
```php
// fuel/app/classes/model/user.php
class Model_User extends \Orm\Model
{
    protected static $_properties = array(
        'id',
        'name',
        'email',
        'created_at',
        'updated_at',
    );
    
    protected static $_has_many = array(
        'posts' => array(
            'key_from' => 'id',
            'model_to' => 'Model_Post',
            'key_to' => 'user_id',
        ),
    );
}

// Usage
$user = Model_User::find(1);
$user->name = 'John';
$user->save();

$users = Model_User::query()->where('active', 1)->get();
```

**Khác biệt:**
- Properties: `$_properties` array thay vì `$fillable`
- Relations: Định nghĩa trong `$_belongs_to`, `$_has_many`, etc.
- Query: `Model_User::query()->where()` thay vì `User::where()`
- Eager loading: `->related('posts')` thay vì `->with('posts')`

## 4. Views

### Laravel
```php
// Controller
return view('users.index', ['users' => $users]);

// View: resources/views/users/index.blade.php
@foreach($users as $user)
    <p>{{ $user->name }}</p>
@endforeach
```

### FuelPHP
```php
// Controller
return Response::forge(View::forge('user/index', array('users' => $users)));

// View: fuel/app/views/user/index.php
<?php foreach($users as $user): ?>
    <p><?php echo $user->name; ?></p>
<?php endforeach; ?>
```

**Khác biệt:**
- Dùng `View::forge()` thay vì `view()`
- Pass data: Array thay vì compact()
- View engine: PHP thuần (hoặc dùng Parser package cho Blade-like syntax)
- Trong view: `<?php echo ?>` thay vì `{{ }}`

## 5. Database & Migrations

### Laravel
```bash
# Tạo migration
php artisan make:migration create_users_table

# Chạy migration
php artisan migrate

# Rollback
php artisan migrate:rollback
```

### FuelPHP
```bash
# Tạo migration
php oil generate migration create_users_table

# Chạy migration
php oil refine migrate

# Rollback
php oil refine migrate:down
```

**Khác biệt:**
- Dùng Oil CLI thay vì Artisan
- Command: `refine migrate` thay vì `migrate`

## 6. Authentication

### Laravel
```php
// Login
Auth::attempt(['email' => $email, 'password' => $password]);

// Check
if (Auth::check()) { }

// User
$user = Auth::user();
```

### FuelPHP
```php
// Login (Simpleauth driver)
Auth::login($username, $password);

// Check
if (Auth::check()) { }

// User
$user = Auth::get_user();
```

**Khác biệt:**
- FuelPHP có Auth package riêng với nhiều drivers
- `Auth::login()` thay vì `Auth::attempt()`
- `Auth::get_user()` thay vì `Auth::user()`

## 7. Validation

### Laravel
```php
$request->validate([
    'name' => 'required|max:255',
    'email' => 'required|email|unique:users',
]);
```

### FuelPHP
```php
$val = Validation::forge();
$val->add_field('name', 'Name', 'required|max_length[255]');
$val->add_field('email', 'Email', 'required|valid_email|unique[users.email]');

if ($val->run()) {
    // Valid
} else {
    $errors = $val->error();
}
```

**Khác biệt:**
- Validation riêng biệt, không tích hợp vào Request
- Dùng `Validation::forge()` và `add_field()`
- Rules: `max_length[255]` thay vì `max:255`

## 8. Forms

### Laravel
```php
{!! Form::open(['url' => '/users']) !!}
    {!! Form::text('name') !!}
    {!! Form::email('email') !!}
    {!! Form::submit('Submit') !!}
{!! Form::close() !!}
```

### FuelPHP
```php
<?php echo Form::open(array('action' => 'user/create')); ?>
    <?php echo Form::input('name'); ?>
    <?php echo Form::input('email', Input::post('email'), array('type' => 'email')); ?>
    <?php echo Form::submit('submit', 'Submit'); ?>
<?php echo Form::close(); ?>
```

## 9. HMVC - Điểm khác biệt lớn nhất

### Laravel
```php
// Phải dùng API calls hoặc Components
$response = Http::get('/api/user/profile');
$data = $response->json();
```

### FuelPHP
```php
// Controller có thể gọi controller khác trực tiếp
$response = Request::forge('user/profile')->execute();
$user_data = $response->response()->body();
```

**Khác biệt:**
- FuelPHP hỗ trợ HMVC (Hierarchical MVC) natively
- Controller có thể gọi controller khác như một module
- Tái sử dụng code tốt hơn cho ứng dụng lớn

## 10. CLI Commands

### Laravel
```bash
php artisan make:controller UserController
php artisan make:model User
php artisan make:migration create_users_table
php artisan migrate
```

### FuelPHP
```bash
php oil generate controller user
php oil generate model user
php oil generate migration create_users_table
php oil refine migrate
```

**Khác biệt:**
- Dùng `oil` thay vì `artisan`
- `generate` thay vì `make:`
- `refine` cho các lệnh khác (migrate, install, etc.)

## Mẹo chuyển đổi nhanh

1. **Nhớ prefix `action_`** cho tất cả controller methods
2. **Nhớ return Response::forge()** hoặc View/ViewModel
3. **Nhớ underscore naming** cho classes (Controller_User, Model_User)
4. **Nhớ array config** cho routes thay vì Route facade
5. **Tận dụng HMVC** - đây là điểm mạnh của FuelPHP

## Tài liệu tham khảo

- FuelPHP Docs: `docs/index.html`
- Laravel Docs: https://laravel.com/docs

