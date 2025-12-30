# Hướng dẫn cài đặt FuelPHP

## Yêu cầu hệ thống

- ✅ PHP >= 5.4 (Khuyến nghị PHP 7.3+) - Hiện tại: PHP 8.4.1
- ✅ Composer 1.x (FuelPHP 1.8.2 yêu cầu Composer 1.x, không tương thích với Composer 2.x)
- ✅ MySQL/MariaDB hoặc database khác
- ✅ Web server (Apache/Nginx) hoặc PHP built-in server

## Cài đặt Composer 1.x cho FuelPHP

FuelPHP 1.8.2 yêu cầu Composer 1.x vì `composer/installers` v1.0 chỉ tương thích với Composer 1.x. Nếu bạn đang dùng Composer 2.x, cần cài Composer 1.x riêng cho project này.

### Cách 1: Cài Composer 1.x cục bộ cho project (Khuyến nghị)

```bash
cd /media/tuyendev/Data/project/php/fuel/fuelphp-1.8.2

# Tải và cài Composer 1.10.26 (phiên bản cuối cùng của Composer 1.x)
curl -sS https://getcomposer.org/installer | php7.4 -- --version=1.10.26

# Di chuyển vào project
mv composer.phar composer1.phar
chmod +x composer1.phar

# Kiểm tra
php7.4 composer1.phar --version
```

### Cách 2: Tạo alias để dễ sử dụng

Thêm vào `~/.bashrc` hoặc `~/.zshrc`:
```bash
# Composer 1.x cho FuelPHP
alias composer1='php7.4 /media/tuyendev/Data/project/php/fuel/fuelphp-1.8.2/composer1.phar'
```

Sau đó:
```bash
source ~/.bashrc  # hoặc source ~/.zshrc
composer1 install --prefer-dist
```

## Các bước cài đặt

### 1. Cài đặt dependencies

```bash
cd /media/tuyendev/Data/project/php/fuel/fuelphp-1.8.2

# Sử dụng Composer 1.x
php7.4 composer1.phar install --prefer-dist

# Hoặc nếu đã tạo alias
composer1 install --prefer-dist
```

**Lưu ý:** File `composer.json` đã được cấu hình để post-install script sử dụng `php7.4` thay vì `php`, tránh lỗi khi Herd đang override PATH.

### 2. Chạy installer để tạo các thư mục cần thiết

```bash
php oil refine install
```

Lệnh này sẽ:
- Tạo các thư mục cache, logs, tmp với quyền ghi
- Thiết lập cấu trúc thư mục cần thiết

### 3. Cấu hình môi trường

#### 3.1. Thiết lập Environment

File: `fuel/app/bootstrap.php`

Environment được thiết lập tự động dựa trên biến môi trường `FUEL_ENV`:
- `Fuel::DEVELOPMENT` (mặc định)
- `Fuel::TEST`
- `Fuel::STAGING`
- `Fuel::PRODUCTION`

Có thể set biến môi trường:
```bash
export FUEL_ENV=development
```

#### 3.2. Cấu hình Database

**⚠️ QUAN TRỌNG: Bảo mật thông tin database**

Không bao giờ commit password database vào Git! Có 3 cách để xử lý:

**Cách 1: Sử dụng Server Environment Variables (Khuyến nghị của FuelPHP)**

Đây là cách FuelPHP khuyến nghị. Sử dụng biến môi trường server để lưu thông tin nhạy cảm.

1. **Tạo file `fuel/app/config/development/db.php`:**

```php
<?php
return array(
	'default' => array(
		'connection' => array(
			'dsn'      => 'mysql:host='.getenv('DB_HOST').';dbname='.getenv('DB_DATABASE'),
			'username' => getenv('DB_USERNAME'),
			'password' => getenv('DB_PASSWORD'),
		),
	),
);
```

2. **Set biến môi trường trên server:**

**Apache (.htaccess trong public/):**
```apache
SetEnv DB_HOST localhost
SetEnv DB_DATABASE fuel_dev
SetEnv DB_USERNAME root
SetEnv DB_PASSWORD your_password
```

**Nginx (trong server block):**
```nginx
location ~ \.php$ {
    fastcgi_param DB_HOST localhost;
    fastcgi_param DB_DATABASE fuel_dev;
    fastcgi_param DB_USERNAME root;
    fastcgi_param DB_PASSWORD your_password;
    # ... other fastcgi params
}
```

**Hoặc trong shell (development):**
```bash
export DB_HOST=localhost
export DB_DATABASE=fuel_dev
export DB_USERNAME=root
export DB_PASSWORD=your_password
```

**Cách 2: Sử dụng file .env (Dễ quản lý, khuyến nghị cho development)**

FuelPHP 1.8.2 không hỗ trợ `.env` mặc định, nhưng có thể thêm hỗ trợ bằng `vlucas/phpdotenv`:

1. **Cài đặt package:**
```bash
php7.4 composer1.phar require vlucas/phpdotenv:^2.5
```

2. **Tạo file `.env` trong thư mục gốc:**
```bash
cd /media/tuyendev/Data/project/php/fuel/fuelphp-1.8.2
cat > .env << 'EOF'
FUEL_ENV=development
DB_HOST=localhost
DB_DATABASE=fuel_dev
DB_USERNAME=root
DB_PASSWORD=root
EOF
```

3. **Tạo file `.env.example`:**
```bash
cat > .env.example << 'EOF'
FUEL_ENV=development
DB_HOST=localhost
DB_DATABASE=fuel_dev
DB_USERNAME=root
DB_PASSWORD=
EOF
```

4. **Cập nhật `public/index.php` để load .env:**

Thêm vào sau dòng 69 (sau khi định nghĩa COREPATH, trước dòng 103):
```php
/**
 * -----------------------------------------------------------------------------
 *  Load .env file if exists
 * -----------------------------------------------------------------------------
 */
if (file_exists(__DIR__.'/../.env')) {
	require_once realpath(__DIR__.'/../fuel/vendor/autoload.php');
	$dotenv = Dotenv\Dotenv::createImmutable(__DIR__.'/../');
	$dotenv->load();
}
```

5. **Cập nhật `fuel/app/config/development/db.php` để sử dụng .env:**

```php
return array(
	'default' => array(
		'connection' => array(
			'dsn'      => 'mysql:host='.getenv('DB_HOST').';dbname='.getenv('DB_DATABASE'),
			'username' => getenv('DB_USERNAME'),
			'password' => getenv('DB_PASSWORD'),
		),
	),
);
```

**Cách 3: Tạo file db.php.example và ignore file thực tế**

1. **Tạo file mẫu `fuel/app/config/development/db.php.example`:**

```php
<?php
return array(
	'default' => array(
		'connection' => array(
			'dsn'      => 'mysql:host=localhost;dbname=fuel_dev',
			'username' => 'your_username',
			'password' => 'your_password',
		),
	),
);
```

2. **Copy và chỉnh sửa file thực tế (không commit):**
```bash
cp fuel/app/config/development/db.php.example fuel/app/config/development/db.php
# Chỉnh sửa db.php với thông tin thực tế
```

3. **File `.gitignore` đã được cấu hình để ignore các file db.php**

**Lưu ý quan trọng:**
- ✅ File `.gitignore` đã được cấu hình để ignore các file `db.php` trong mỗi environment
- ✅ Luôn commit file `.example` hoặc `.env.example` (không có thông tin nhạy cảm)
- ✅ Không bao giờ commit file `db.php` thực tế hoặc `.env` có password
- ✅ Tạo database trước:
```sql
CREATE DATABASE fuel_dev CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 4. Chạy ứng dụng

#### Option 1: PHP Built-in Server (Development)

```bash
cd /media/tuyendev/Data/project/php/fuel/fuelphp-1.8.2
php -S localhost:8000 -t public
```

Sau đó truy cập: http://localhost:8000

#### Option 2: Apache Virtual Host

Thêm vào `/etc/apache2/sites-available/fuelphp.conf`:

```apache
<VirtualHost *:80>
    ServerName fuelphp.local
    DocumentRoot /media/tuyendev/Data/project/php/fuel/fuelphp-1.8.2/public
    
    <Directory /media/tuyendev/Data/project/php/fuel/fuelphp-1.8.2/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

Enable và restart:
```bash
sudo a2ensite fuelphp.conf
sudo systemctl restart apache2
```

#### Option 3: Nginx

Thêm vào `/etc/nginx/sites-available/fuelphp`:

```nginx
server {
    listen 80;
    server_name fuelphp.local;
    root /media/tuyendev/Data/project/php/fuel/fuelphp-1.8.2/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.4-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

## Kiểm tra cài đặt

1. Truy cập http://localhost:8000 (hoặc domain đã cấu hình)
2. Bạn sẽ thấy trang welcome mặc định của FuelPHP
3. Kiểm tra logs nếu có lỗi: `fuel/app/logs/`

## Cấu trúc thư mục quan trọng

```
fuelphp-1.8.2/
├── public/              # Entry point, web server trỏ vào đây
│   └── index.php       # Entry point chính
├── fuel/
│   ├── app/            # Ứng dụng của bạn
│   │   ├── classes/    # Controllers, Models, etc.
│   │   ├── config/     # Cấu hình
│   │   ├── views/      # Views
│   │   ├── migrations/ # Database migrations
│   │   └── bootstrap.php
│   ├── core/           # Core framework
│   └── packages/       # Packages (auth, orm, etc.)
└── docs/               # Tài liệu
```

## Troubleshooting

### Lỗi: Composer 2.x không tương thích với FuelPHP 1.8.2

Nếu gặp lỗi:
```
composer/installers v1.5.0 requires composer-plugin-api ^1.0 -> found composer-plugin-api[2.6.0]
```

**Giải pháp:** Cài Composer 1.x cho project (xem phần "Cài đặt Composer 1.x cho FuelPHP" ở trên).

```bash
# Cài Composer 1.x
curl -sS https://getcomposer.org/installer | php7.4 -- --version=1.10.26
mv composer.phar composer1.phar
chmod +x composer1.phar

# Sử dụng
php7.4 composer1.phar install --prefer-dist --no-scripts
```

### Lỗi: "No composer autoloader found"
```bash
# Sử dụng Composer 1.x
php7.4 composer1.phar install --prefer-dist
```

### Lỗi: "Constant E_STRICT is deprecated" khi chạy post-install script

Nếu gặp lỗi này khi chạy `composer install`:
```
Fatal error: Constant Fuel\Core\E_STRICT is deprecated
```

**Nguyên nhân:** Post-install script đang sử dụng PHP 8.4 (từ Herd) thay vì PHP 7.4.

**Giải pháp:** File `composer.json` đã được cấu hình để sử dụng `php7.4` trong post-install script. Nếu vẫn gặp lỗi:

1. **Kiểm tra composer.json:**
```bash
# Đảm bảo scripts sử dụng php7.4
cat composer.json | grep -A 3 "post-install-cmd"
```

2. **Chạy lại với PHP 7.4:**
```bash
php7.4 composer1.phar install --prefer-dist
```

3. **Hoặc chạy install script thủ công:**
```bash
php7.4 oil refine install
```

### Lỗi: "Permission denied" cho cache/logs
```bash
chmod -R 777 fuel/app/cache
chmod -R 777 fuel/app/logs
chmod -R 777 fuel/app/tmp
```

### Lỗi kết nối database
- Kiểm tra thông tin trong `fuel/app/config/development/db.php`
- Đảm bảo database đã được tạo
- Kiểm tra MySQL service đang chạy

### Lỗi 404 khi truy cập routes
- Kiểm tra `.htaccess` trong `public/` (Apache)
- Kiểm tra cấu hình Nginx rewrite rules
- Đảm bảo `mod_rewrite` đã được bật (Apache)

