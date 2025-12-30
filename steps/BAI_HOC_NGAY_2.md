# Bài học Ngày 2: Database, ORM & HMVC

## Mục tiêu
- Cấu hình database
- Tạo và chạy migrations
- Học FuelPHP ORM và so sánh với Eloquent
- Hiểu và thực hành HMVC pattern

## Phần 1: Database Configuration

### Cấu hình Database

File: `fuel/app/config/development/db.php`

```php
return array(
    'default' => array(
        'connection' => array(
            'dsn'      => 'mysql:host=localhost;dbname=fuel_dev',
            'username' => 'root',
            'password' => 'root',
        ),
    ),
);
```

**So sánh với Laravel:**
- Laravel: `.env` file với `DB_HOST`, `DB_DATABASE`, etc.
- FuelPHP: Config files theo environment trong `fuel/app/config/{env}/db.php`

### Multiple Connections

```php
return array(
    'default' => array(
        'connection' => array(
            'dsn'      => 'mysql:host=localhost;dbname=fuel_dev',
            'username' => 'root',
            'password' => 'root',
        ),
    ),
    'secondary' => array(
        'connection' => array(
            'dsn'      => 'mysql:host=localhost;dbname=fuel_secondary',
            'username' => 'root',
            'password' => 'root',
        ),
    ),
);
```

### Query Builder

**So sánh với Laravel:**

| Laravel | FuelPHP |
|---------|---------|
| `DB::table('users')->get()` | `DB::select()->from('users')->execute()` |
| `DB::table('users')->where('id', 1)->first()` | `DB::select()->from('users')->where('id', 1)->execute()->current()` |
| `DB::table('users')->insert([...])` | `DB::insert('users')->set([...])->execute()` |
| `DB::table('users')->where('id', 1)->update([...])` | `DB::update('users')->set([...])->where('id', 1)->execute()` |

## Phần 2: Migrations

### Tạo Migration

```bash
php oil generate migration create_users_table
```

File sẽ được tạo tại: `fuel/app/migrations/001_create_users_table.php`

### Migration File Structure

```php
<?php
namespace Fuel\Migrations;

class Create_Users_Table
{
    public function up()
    {
        \DBUtil::create_table('users', array(
            'id' => array('type' => 'int', 'constraint' => 11, 'auto_increment' => true),
            'username' => array('type' => 'varchar', 'constraint' => 255),
            'email' => array('type' => 'varchar', 'constraint' => 255),
            'password' => array('type' => 'varchar', 'constraint' => 255),
            'created_at' => array('type' => 'int', 'constraint' => 11),
            'updated_at' => array('type' => 'int', 'constraint' => 11),
        ), array('id'));
    }

    public function down()
    {
        \DBUtil::drop_table('users');
    }
}
```

### Chạy Migrations

```bash
# Chạy tất cả migrations
php oil refine migrate

# Rollback migration cuối cùng
php oil refine migrate:down

# Rollback tất cả
php oil refine migrate:down --all
```

**So sánh với Laravel:**
- Laravel: `php artisan migrate`
- FuelPHP: `php oil refine migrate`

## Phần 3: FuelPHP ORM

### Tạo Model

```bash
php oil generate model user
```

File sẽ được tạo tại: `fuel/app/classes/model/user.php`

### Model Structure

```php
<?php
class Model_User extends \Orm\Model
{
    protected static $_table_name = 'users';
    
    protected static $_properties = array(
        'id',
        'username',
        'email',
        'password',
        'created_at',
        'updated_at',
    );
    
    protected static $_primary_key = array('id');
    
    // Relationships
    protected static $_has_many = array(
        'posts' => array(
            'key_from' => 'id',
            'model_to' => 'Model_Post',
            'key_to' => 'user_id',
        ),
    );
    
    protected static $_belongs_to = array(
        'role' => array(
            'key_from' => 'role_id',
            'model_to' => 'Model_Role',
            'key_to' => 'id',
        ),
    );
}
```

### So sánh với Eloquent

| Eloquent | FuelPHP ORM |
|----------|-------------|
| `User::all()` | `Model_User::find('all')` |
| `User::find(1)` | `Model_User::find(1)` |
| `User::where('active', 1)->get()` | `Model_User::query()->where('active', 1)->get()` |
| `$user->name = 'John'; $user->save();` | `$user->name = 'John'; $user->save();` |
| `User::create([...])` | `Model_User::forge([...])->save()` |
| `$user->delete()` | `$user->delete()` |
| `$user->posts` | `$user->posts` (sau khi define relationship) |
| `User::with('posts')->get()` | `Model_User::query()->related('posts')->get()` |

### CRUD Operations

**Create:**
```php
// Cách 1: Forge và save
$user = Model_User::forge(array(
    'username' => 'john',
    'email' => 'john@example.com',
    'password' => 'hashed_password',
));
$user->save();

// Cách 2: Set properties
$user = Model_User::forge();
$user->username = 'john';
$user->email = 'john@example.com';
$user->save();
```

**Read:**
```php
// Tất cả
$users = Model_User::find('all');

// Một record
$user = Model_User::find(1);

// Query
$active_users = Model_User::query()
    ->where('active', 1)
    ->order_by('created_at', 'desc')
    ->get();
```

**Update:**
```php
$user = Model_User::find(1);
$user->username = 'new_username';
$user->save();

// Hoặc dùng set()
$user->set(array(
    'username' => 'new_username',
    'email' => 'new_email@example.com',
))->save();
```

**Delete:**
```php
$user = Model_User::find(1);
$user->delete();
```

### Relationships

**Has Many:**
```php
// Model_User
protected static $_has_many = array(
    'posts' => array(
        'key_from' => 'id',
        'model_to' => 'Model_Post',
        'key_to' => 'user_id',
    ),
);

// Usage
$user = Model_User::find(1);
$posts = $user->posts; // Lấy tất cả posts của user
```

**Belongs To:**
```php
// Model_Post
protected static $_belongs_to = array(
    'user' => array(
        'key_from' => 'user_id',
        'model_to' => 'Model_User',
        'key_to' => 'id',
    ),
);

// Usage
$post = Model_Post::find(1);
$user = $post->user; // Lấy user của post
```

**Many to Many:**
```php
protected static $_many_many = array(
    'tags' => array(
        'key_from' => 'id',
        'key_through_from' => 'post_id',
        'table_through' => 'posts_tags',
        'key_through_to' => 'tag_id',
        'model_to' => 'Model_Tag',
        'key_to' => 'id',
    ),
);
```

### Eager Loading

```php
// Laravel: User::with('posts')->get()
// FuelPHP:
$users = Model_User::query()
    ->related('posts')
    ->get();
```

## Phần 4: HMVC (Hierarchical MVC)

### Khái niệm

HMVC cho phép controller gọi controller khác như một module, giúp tái sử dụng code tốt hơn.

### So sánh với Laravel

**Laravel:** Phải dùng API calls hoặc Components
```php
$response = Http::get('/api/user/profile');
$data = $response->json();
```

**FuelPHP:** Controller có thể gọi controller khác trực tiếp
```php
$response = Request::forge('user/profile')->execute();
$user_data = $response->response()->body();
```

### Ví dụ HMVC

**Controller chính:**
```php
class Controller_Dashboard extends Controller
{
    public function action_index()
    {
        // Gọi controller khác để lấy dữ liệu
        $user_response = Request::forge('user/profile')->execute();
        $user_data = $user_response->response()->body();
        
        $posts_response = Request::forge('blog/recent')->execute();
        $posts_data = $posts_response->response()->body();
        
        $data = array(
            'user' => $user_data,
            'posts' => $posts_data,
        );
        
        return Response::forge(View::forge('dashboard/index', $data));
    }
}
```

**Controller được gọi:**
```php
class Controller_User extends Controller
{
    public function action_profile()
    {
        $user = Model_User::find(Session::get('user_id'));
        return Response::forge(View::forge('user/profile', array('user' => $user)));
    }
}
```

### Modules

Modules cho phép tổ chức code tốt hơn cho ứng dụng lớn.

**Cấu trúc:**
```
fuel/app/modules/
└── admin/
    ├── classes/
    │   └── controller/
    │       └── dashboard.php
    ├── views/
    │   └── dashboard/
    │       └── index.php
    └── config/
        └── routes.php
```

**Cấu hình Module:**
File: `fuel/app/config/config.php`
```php
'module_paths' => array(
    APPPATH.'modules'.DS
),
```

**Module Routing:**
File: `fuel/app/modules/admin/config/routes.php`
```php
return array(
    '_root_' => 'admin/dashboard/index',
);
```

**Sử dụng Module:**
URL: `http://localhost:8000/admin/dashboard` sẽ tự động route đến module admin.

## Bài tập thực hành

### Bài tập 1: Tạo Model và Migration

1. Tạo migration cho bảng `posts`:
```bash
php oil generate migration create_posts_table
```

2. Tạo model `Model_Post`:
```bash
php oil generate model post
```

3. Định nghĩa relationship giữa User và Post

### Bài tập 2: Sử dụng ORM

1. Tạo CRUD đầy đủ cho Post với ORM
2. Sử dụng relationships để lấy posts của user
3. Thực hành eager loading

### Bài tập 3: HMVC

1. Tạo module `admin`
2. Tạo dashboard controller sử dụng HMVC để gọi các controller khác
3. Hiểu cách HMVC giúp tái sử dụng code

## Checklist

- [ ] Cấu hình database thành công
- [ ] Tạo và chạy migrations
- [ ] Tạo model với ORM
- [ ] Hiểu relationships trong ORM
- [ ] Thực hành HMVC cơ bản
- [ ] Tạo module đơn giản

## Tài liệu tham khảo

- `docs/classes/database/` - Database documentation
- `docs/packages/orm/` - ORM documentation
- `docs/general/hmvc.html` - HMVC documentation
- `docs/general/modules.html` - Modules documentation

