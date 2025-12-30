# Bài học Ngày 3: Auth, Validation & Nâng cao

## Mục tiêu
- Cài đặt và sử dụng Auth package
- Hiểu Security features
- Học Validation và Forms
- Thành thạo Oil CLI tool

## Phần 1: Authentication

### Cài đặt Auth Package

Auth package đã được cài đặt sẵn trong FuelPHP. Cần cấu hình:

### Cấu hình Auth

File: `fuel/app/config/auth.php`

```php
return array(
    'driver' => 'Simpleauth', // hoặc 'Ormauth', 'Opauth'
    
    'verify_multiple_logins' => false,
    'salt' => 'your_random_salt_string_here',
    
    'simpleauth' => array(
        'login_hash_suffix' => 'your_suffix_here',
        'username_post_key' => 'username',
        'password_post_key' => 'password',
    ),
);
```

### So sánh với Laravel

| Laravel | FuelPHP |
|---------|---------|
| `Auth::attempt(['email' => $email, 'password' => $password])` | `Auth::login($username, $password)` |
| `Auth::check()` | `Auth::check()` |
| `Auth::user()` | `Auth::get_user()` |
| `Auth::logout()` | `Auth::logout()` |
| `Auth::id()` | `Auth::get_user_id()` |

### Sử dụng Auth

**Login:**
```php
// Controller
public function action_login()
{
    if (Input::method() == 'POST') {
        $username = Input::post('username');
        $password = Input::post('password');
        
        if (Auth::login($username, $password)) {
            Session::set_flash('success', 'Đăng nhập thành công!');
            return Response::redirect('dashboard');
        } else {
            Session::set_flash('error', 'Sai tên đăng nhập hoặc mật khẩu');
        }
    }
    
    return Response::forge(View::forge('auth/login'));
}
```

**Check Authentication:**
```php
if (Auth::check()) {
    $user = Auth::get_user();
    // User đã đăng nhập
}
```

**Logout:**
```php
Auth::logout();
return Response::redirect('login');
```

**Get Current User:**
```php
$user = Auth::get_user();
$user_id = Auth::get_user_id();
```

### Auth Drivers

1. **Simpleauth:** Đơn giản, dùng file config
2. **Ormauth:** Dùng ORM models
3. **Opauth:** OAuth authentication

## Phần 2: Security

### CSRF Protection

FuelPHP tự động xử lý CSRF với Form class:

```php
// Form tự động thêm CSRF token
echo Form::open(array('action' => 'user/store'));
echo Form::csrf();
echo Form::close();
```

### XSS Protection

```php
// Clean input
$clean = Security::clean($input);
// hoặc
$clean = Security::xss_clean($input);

// Trong view, luôn dùng htmlspecialchars
<?php echo htmlspecialchars($user->name); ?>
```

### Input Validation

```php
// Lấy input
$username = Input::post('username');
$email = Input::post('email');

// Lấy với default value
$page = Input::get('page', 1);

// Lấy tất cả
$all_post = Input::post();
```

### Password Hashing

```php
// Hash password
$hashed = Auth::hash_password($password);

// Verify password (trong Auth package)
Auth::validate_user($username, $password);
```

## Phần 3: Sessions

### Cấu hình Session

File: `fuel/app/config/session.php`

```php
return array(
    'driver' => 'cookie', // hoặc 'file', 'memcached', 'database'
    'cookie_name' => 'fuelphp_session',
    'expiration_time' => 7200, // 2 hours
);
```

### Sử dụng Session

```php
// Set
Session::set('key', 'value');
Session::set('user_id', 123);

// Get
$value = Session::get('key');
$user_id = Session::get('user_id', 0); // với default value

// Delete
Session::delete('key');

// Flash messages (tự động xóa sau lần đọc tiếp theo)
Session::set_flash('success', 'Thành công!');
Session::set_flash('error', 'Có lỗi xảy ra!');

// Get flash
$success = Session::get_flash('success');
```

**So sánh với Laravel:**
- Laravel: `session(['key' => 'value'])` hoặc `Session::put('key', 'value')`
- FuelPHP: `Session::set('key', 'value')`

## Phần 4: Validation

### Validation Class

```php
// Tạo validation object
$val = Validation::forge();

// Thêm fields và rules
$val->add_field('username', 'Username', 'required|min_length[3]|max_length[20]');
$val->add_field('email', 'Email', 'required|valid_email');
$val->add_field('password', 'Password', 'required|min_length[6]');

// Run validation
if ($val->run()) {
    // Valid
    $validated = $val->validated();
} else {
    // Invalid
    $errors = $val->error();
}
```

### Validation Rules

```php
// Required
'required'

// Min/Max length
'min_length[6]'
'max_length[255]'

// Email
'valid_email'

// Numeric
'numeric'
'integer'

// Match pattern
'match_pattern[/^[a-z]+$/]'

// Unique in database
'unique[users.email]'

// Custom validation
$val->add_callable('MyValidation');
```

### So sánh với Laravel

| Laravel | FuelPHP |
|---------|---------|
| `$request->validate([...])` | `Validation::forge()->add_field(...)` |
| `'required\|max:255'` | `'required\|max_length[255]'` |
| `'email\|unique:users'` | `'valid_email\|unique[users.email]'` |

### Fieldset (Tích hợp Form và Validation)

```php
// Tạo fieldset
$fieldset = Fieldset::forge('user');

// Thêm fields với validation
$fieldset->add('username', 'Username')
    ->add_rule('required')
    ->add_rule('min_length', 3);

$fieldset->add('email', 'Email')
    ->add_rule('required')
    ->add_rule('valid_email');

// Populate từ input
$fieldset->populate(Input::post());

// Validate
if ($fieldset->validation()->run()) {
    // Valid
} else {
    // Invalid - errors trong fieldset
}
```

## Phần 5: Forms

### Form Helpers

```php
// Form open
echo Form::open(array('action' => 'user/store', 'method' => 'post'));

// Input fields
echo Form::input('username', Input::post('username'));
echo Form::input('email', Input::post('email'), array('type' => 'email'));
echo Form::password('password');
echo Form::textarea('content', Input::post('content'));
echo Form::select('role', 'admin', array('admin' => 'Admin', 'user' => 'User'));

// Submit button
echo Form::submit('submit', 'Submit');

// Form close
echo Form::close();
```

### Form với Fieldset

```php
$fieldset = Fieldset::forge('user');

$fieldset->add('username', 'Username')
    ->add_rule('required');

$fieldset->add('email', 'Email')
    ->add_rule('required')
    ->add_rule('valid_email');

// Render form
echo $fieldset->build();
```

## Phần 6: Oil CLI Tool

### Generate Commands

```bash
# Generate controller
php oil generate controller user

# Generate model
php oil generate model user

# Generate migration
php oil generate migration create_users_table

# Generate scaffold (CRUD đầy đủ)
php oil generate scaffold user username:string email:string

# Generate task
php oil generate task mytask
```

### Refine Commands

```bash
# Migrations
php oil refine migrate
php oil refine migrate:down
php oil refine migrate:down --all

# Install (tạo thư mục và set permissions)
php oil refine install

# Package
php oil refine package:install auth
```

### Custom Tasks

Tạo task: `fuel/app/tasks/mytask.php`

```php
<?php
namespace Fuel\Tasks;

class Mytask
{
    public function run($args = array())
    {
        echo "Task executed!\n";
    }
}
```

Chạy task:
```bash
php oil refine mytask
```

## Phần 7: Các tính năng khác

### Email

```php
$email = Email::forge();
$email->from('sender@example.com', 'Sender Name');
$email->to('recipient@example.com', 'Recipient Name');
$email->subject('Subject');
$email->body('Email body');
$email->send();
```

### Cache

```php
// Set
Cache::set('key', 'value', 3600); // 1 hour

// Get
$value = Cache::get('key');

// Delete
Cache::delete('key');

// Clear all
Cache::delete_all();
```

### Log

```php
// Log levels
Log::info('Info message');
Log::debug('Debug message');
Log::warning('Warning message');
Log::error('Error message');

// Log với context
Log::error('Error occurred', array('user_id' => 123));
```

### Upload

```php
// Config upload
Config::load('upload', true);

// Upload file
Upload::process(array(
    'path' => DOCROOT.'uploads/',
    'randomize' => true,
    'ext_whitelist' => array('jpg', 'png', 'gif'),
));

if (Upload::is_valid()) {
    Upload::save();
    $saved_files = Upload::get_files();
}
```

## Bài tập thực hành

### Bài tập 1: Authentication

1. Tạo login form
2. Xử lý login với Auth package
3. Tạo middleware để protect routes
4. Implement logout

### Bài tập 2: Validation

1. Tạo form đăng ký user
2. Validate với Validation class
3. Hiển thị errors
4. Sử dụng Fieldset

### Bài tập 3: CRUD hoàn chỉnh

Xây dựng CRUD đầy đủ cho một model với:
- Authentication required
- Form validation
- File upload (nếu cần)
- Flash messages
- Error handling

## Checklist

- [ ] Cài đặt và sử dụng Auth
- [ ] Hiểu Security features
- [ ] Validation và Forms
- [ ] Sử dụng Oil CLI thành thạo
- [ ] Xây dựng CRUD đầy đủ

## Tài liệu tham khảo

- `docs/packages/auth/` - Auth documentation
- `docs/general/security.html` - Security documentation
- `docs/classes/validation/` - Validation documentation
- `docs/packages/oil/` - Oil CLI documentation

