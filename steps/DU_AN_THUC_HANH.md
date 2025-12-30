# Dự án thực hành: Blog Application với FuelPHP

## Mục tiêu
Xây dựng một ứng dụng Blog đầy đủ với tất cả các tính năng đã học để củng cố kiến thức.

## Yêu cầu

### 1. Authentication
- Đăng ký user mới
- Đăng nhập/Đăng xuất
- Protect routes (chỉ user đã đăng nhập mới tạo/sửa/xóa bài viết)

### 2. CRUD Operations với ORM
- Tạo bài viết (Create)
- Xem danh sách bài viết (Read)
- Xem chi tiết bài viết (Read)
- Sửa bài viết (Update)
- Xóa bài viết (Delete)

### 3. Database & Migrations
- Migration cho bảng `users`
- Migration cho bảng `posts`
- Migration cho bảng `categories` (nếu cần)

### 4. Relationships
- User has_many Posts
- Post belongs_to User
- Post belongs_to Category (optional)

### 5. Validation
- Validate form đăng ký
- Validate form đăng nhập
- Validate form tạo/sửa bài viết

### 6. HMVC (Optional)
- Tạo module `admin` để quản lý
- Sử dụng HMVC để gọi các controller khác

## Cấu trúc Database

### Bảng users
```sql
- id (int, primary key, auto_increment)
- username (varchar 255)
- email (varchar 255, unique)
- password (varchar 255)
- created_at (int)
- updated_at (int)
```

### Bảng posts
```sql
- id (int, primary key, auto_increment)
- user_id (int, foreign key)
- title (varchar 255)
- content (text)
- created_at (int)
- updated_at (int)
```

## Các bước thực hiện

### Bước 1: Setup Database

1. Tạo database:
```sql
CREATE DATABASE fuel_blog CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

2. Cấu hình database trong `fuel/app/config/development/db.php`

### Bước 2: Tạo Migrations

```bash
# Tạo migration cho users
php oil generate migration create_users_table

# Tạo migration cho posts
php oil generate migration create_posts_table
```

### Bước 3: Tạo Models

```bash
# Tạo model User
php oil generate model user

# Tạo model Post
php oil generate model post
```

### Bước 4: Tạo Controllers

```bash
# Auth controller
php oil generate controller auth

# Post controller
php oil generate controller post

# User controller (optional)
php oil generate controller user
```

### Bước 5: Tạo Routes

File: `fuel/app/config/routes.php`

```php
return array(
    '_root_' => 'post/index',
    
    // Auth routes
    'login' => 'auth/login',
    'register' => 'auth/register',
    'logout' => 'auth/logout',
    
    // Post routes
    'post' => 'post/index',
    'post/:id' => 'post/show',
    'post/create' => 'post/create',
    'post/store' => array('post/store', 'method' => 'POST'),
    'post/edit/:id' => 'post/edit',
    'post/update/:id' => array('post/update', 'method' => 'POST'),
    'post/delete/:id' => array('post/delete', 'method' => 'POST'),
);
```

### Bước 6: Implement Authentication

**Controller: `fuel/app/classes/controller/auth.php`**

```php
<?php
class Controller_Auth extends Controller
{
    public function action_login()
    {
        if (Auth::check()) {
            return Response::redirect('post');
        }
        
        if (Input::method() == 'POST') {
            $username = Input::post('username');
            $password = Input::post('password');
            
            if (Auth::login($username, $password)) {
                Session::set_flash('success', 'Đăng nhập thành công!');
                return Response::redirect('post');
            } else {
                Session::set_flash('error', 'Sai tên đăng nhập hoặc mật khẩu');
            }
        }
        
        return Response::forge(View::forge('auth/login'));
    }
    
    public function action_register()
    {
        if (Auth::check()) {
            return Response::redirect('post');
        }
        
        if (Input::method() == 'POST') {
            $val = Validation::forge();
            $val->add_field('username', 'Username', 'required|min_length[3]|max_length[20]');
            $val->add_field('email', 'Email', 'required|valid_email|unique[users.email]');
            $val->add_field('password', 'Password', 'required|min_length[6]');
            $val->add_field('password_confirm', 'Confirm Password', 'required|match_field[password]');
            
            if ($val->run()) {
                $user = Model_User::forge(array(
                    'username' => Input::post('username'),
                    'email' => Input::post('email'),
                    'password' => Auth::hash_password(Input::post('password')),
                ));
                
                if ($user->save()) {
                    Session::set_flash('success', 'Đăng ký thành công! Vui lòng đăng nhập.');
                    return Response::redirect('login');
                }
            } else {
                Session::set_flash('error', $val->error());
            }
        }
        
        return Response::forge(View::forge('auth/register'));
    }
    
    public function action_logout()
    {
        Auth::logout();
        Session::set_flash('success', 'Đã đăng xuất thành công!');
        return Response::redirect('login');
    }
}
```

### Bước 7: Implement Post CRUD

**Controller: `fuel/app/classes/controller/post.php`**

```php
<?php
class Controller_Post extends Controller
{
    public function before()
    {
        // Check authentication cho các action cần đăng nhập
        $actions_require_auth = array('create', 'store', 'edit', 'update', 'delete');
        
        if (in_array(Request::active()->action, $actions_require_auth)) {
            if (!Auth::check()) {
                Session::set_flash('error', 'Vui lòng đăng nhập để tiếp tục');
                return Response::redirect('login');
            }
        }
    }
    
    public function action_index()
    {
        $posts = Model_Post::query()
            ->related('user')
            ->order_by('created_at', 'desc')
            ->get();
        
        $data = array(
            'title' => 'Danh sách bài viết',
            'posts' => $posts,
        );
        
        return Response::forge(View::forge('post/index', $data));
    }
    
    public function action_show($id = null)
    {
        if ($id === null) {
            return Response::redirect('post');
        }
        
        $post = Model_Post::query()
            ->related('user')
            ->where('id', $id)
            ->get_one();
        
        if (!$post) {
            return Response::forge(Presenter::forge('welcome/404'), 404);
        }
        
        $data = array(
            'title' => $post->title,
            'post' => $post,
        );
        
        return Response::forge(View::forge('post/show', $data));
    }
    
    public function action_create()
    {
        $data = array(
            'title' => 'Tạo bài viết mới',
        );
        
        return Response::forge(View::forge('post/create', $data));
    }
    
    public function action_store()
    {
        $val = Validation::forge();
        $val->add_field('title', 'Title', 'required|max_length[255]');
        $val->add_field('content', 'Content', 'required');
        
        if ($val->run()) {
            $post = Model_Post::forge(array(
                'user_id' => Auth::get_user_id(),
                'title' => Input::post('title'),
                'content' => Input::post('content'),
            ));
            
            if ($post->save()) {
                Session::set_flash('success', 'Bài viết đã được tạo thành công!');
                return Response::redirect('post/' . $post->id);
            }
        } else {
            Session::set_flash('error', $val->error());
        }
        
        return Response::redirect('post/create');
    }
    
    public function action_edit($id = null)
    {
        if ($id === null) {
            return Response::redirect('post');
        }
        
        $post = Model_Post::find($id);
        
        if (!$post) {
            return Response::forge(Presenter::forge('welcome/404'), 404);
        }
        
        // Check ownership
        if ($post->user_id != Auth::get_user_id()) {
            Session::set_flash('error', 'Bạn không có quyền sửa bài viết này');
            return Response::redirect('post');
        }
        
        $data = array(
            'title' => 'Sửa bài viết',
            'post' => $post,
        );
        
        return Response::forge(View::forge('post/edit', $data));
    }
    
    public function action_update($id = null)
    {
        if ($id === null) {
            return Response::redirect('post');
        }
        
        $post = Model_Post::find($id);
        
        if (!$post) {
            return Response::forge(Presenter::forge('welcome/404'), 404);
        }
        
        // Check ownership
        if ($post->user_id != Auth::get_user_id()) {
            Session::set_flash('error', 'Bạn không có quyền sửa bài viết này');
            return Response::redirect('post');
        }
        
        $val = Validation::forge();
        $val->add_field('title', 'Title', 'required|max_length[255]');
        $val->add_field('content', 'Content', 'required');
        
        if ($val->run()) {
            $post->title = Input::post('title');
            $post->content = Input::post('content');
            
            if ($post->save()) {
                Session::set_flash('success', 'Bài viết đã được cập nhật thành công!');
                return Response::redirect('post/' . $post->id);
            }
        } else {
            Session::set_flash('error', $val->error());
        }
        
        return Response::redirect('post/edit/' . $id);
    }
    
    public function action_delete($id = null)
    {
        if ($id === null) {
            return Response::redirect('post');
        }
        
        $post = Model_Post::find($id);
        
        if (!$post) {
            return Response::forge(Presenter::forge('welcome/404'), 404);
        }
        
        // Check ownership
        if ($post->user_id != Auth::get_user_id()) {
            Session::set_flash('error', 'Bạn không có quyền xóa bài viết này');
            return Response::redirect('post');
        }
        
        if ($post->delete()) {
            Session::set_flash('success', 'Bài viết đã được xóa thành công!');
        }
        
        return Response::redirect('post');
    }
}
```

### Bước 8: Tạo Views

Tạo các views tương ứng trong `fuel/app/views/`:
- `auth/login.php`
- `auth/register.php`
- `post/index.php`
- `post/show.php`
- `post/create.php`
- `post/edit.php`

### Bước 9: Test

1. Chạy migrations
2. Test đăng ký user
3. Test đăng nhập
4. Test CRUD posts
5. Test validation
6. Test authentication protection

## Checklist

- [ ] Database setup và migrations
- [ ] Models với relationships
- [ ] Authentication (login/register/logout)
- [ ] Post CRUD đầy đủ
- [ ] Validation cho tất cả forms
- [ ] Views đẹp và user-friendly
- [ ] Flash messages
- [ ] Error handling
- [ ] Test tất cả tính năng

## Mở rộng (Optional)

1. **Pagination:** Phân trang cho danh sách bài viết
2. **Search:** Tìm kiếm bài viết
3. **Categories:** Thêm categories cho bài viết
4. **Comments:** Hệ thống comment
5. **File Upload:** Upload ảnh cho bài viết
6. **Admin Module:** Module admin với HMVC
7. **API:** Tạo API endpoints

## Tài liệu tham khảo

- Tất cả các file học tập đã tạo
- `docs/` - Official documentation
- Code examples trong project

