# Hướng dẫn cài đặt PHP 7.4 cho FuelPHP

## Tại sao cần PHP 7?

FuelPHP 1.8.2 được thiết kế cho PHP 5.4+ và khuyến nghị PHP 7.3+. PHP 8.4 có thể gây ra một số cảnh báo và lỗi tương thích. PHP 7.4 là phiên bản ổn định cuối cùng của PHP 7 và phù hợp nhất với FuelPHP 1.8.2.

## Cài đặt PHP 7.4

### Bước 1: Thêm PPA repository

```bash
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
```

### Bước 2: Cài đặt PHP 7.4 và các extensions cần thiết

```bash
sudo apt install -y php7.4 php7.4-cli php7.4-fpm php7.4-common php7.4-mysql php7.4-xml php7.4-mbstring php7.4-curl php7.4-zip php7.4-gd php7.4-json php7.4-bcmath
```

### Bước 3: Kiểm tra phiên bản PHP

```bash
php7.4 -v
```

Bạn sẽ thấy output tương tự:
```
PHP 7.4.33 (cli) (built: ...)
```

### Bước 4: Cấu hình PHP mặc định (tùy chọn)

Nếu bạn muốn đặt PHP 7.4 làm phiên bản mặc định:

```bash
# Cập nhật alternatives
sudo update-alternatives --set php /usr/bin/php7.4

# Kiểm tra lại
php -v
```

**Lưu ý quan trọng:** Nếu bạn đang sử dụng Laravel Herd, Valet, hoặc các tool tương tự, chúng có thể override PATH và sử dụng PHP riêng của chúng. Trong trường hợp này:

1. **Kiểm tra PHP đang được sử dụng:**
```bash
which php
php -v
```

2. **Nếu thấy đường dẫn như `/home/user/.config/herd-lite/bin/php` hoặc tương tự:**
   - Tool đang override system PHP
   - Bạn vẫn có thể sử dụng PHP 7.4 trực tiếp: `php7.4 -v`
   - Hoặc tạo alias (xem Cách 2 bên dưới)

3. **Để sử dụng system PHP thay vì Herd/Valet PHP:**
```bash
# Tạm thời: sử dụng đường dẫn đầy đủ
/usr/bin/php7.4 -v

# Hoặc thêm vào ~/.bashrc hoặc ~/.zshrc để ưu tiên system PHP
export PATH="/usr/bin:$PATH"
```

### Bước 5: Cài đặt Composer 1.x cho FuelPHP

FuelPHP 1.8.2 yêu cầu Composer 1.x (không tương thích với Composer 2.x). Cài Composer 1.x cục bộ cho project:

```bash
cd /media/tuyendev/Data/project/php/fuel/fuelphp-1.8.2

# Tải và cài Composer 1.10.26
curl -sS https://getcomposer.org/installer | php7.4 -- --version=1.10.26

# Di chuyển vào project
mv composer.phar composer1.phar
chmod +x composer1.phar

# Kiểm tra
php7.4 composer1.phar --version
```

**Tạo alias để dễ sử dụng:**

Thêm vào `~/.bashrc` hoặc `~/.zshrc`:
```bash
# Composer 1.x cho FuelPHP
alias composer1='php7.4 /media/tuyendev/Data/project/php/fuel/fuelphp-1.8.2/composer1.phar'
```

Sau đó:
```bash
source ~/.bashrc  # hoặc source ~/.zshrc

# Sử dụng
composer1 install --prefer-dist
composer1 update
```

## Sử dụng PHP 7.4 với FuelPHP

### Cách 1: Chỉ định PHP version khi chạy

```bash
# Chạy PHP built-in server
php7.4 -S localhost:8000 -t public

# Chạy Oil CLI
php7.4 oil refine migrate

# Chạy Composer
php7.4 /usr/local/bin/composer install
```

### Cách 2: Tạo alias (khuyến nghị)

Thêm vào `~/.bashrc` hoặc `~/.zshrc`:

```bash
# PHP 7.4 cho FuelPHP project
alias php74='php7.4'
alias oil74='php7.4 oil'
alias composer74='php7.4 /usr/local/bin/composer'
```

Sau đó:
```bash
source ~/.bashrc  # hoặc source ~/.zshrc

# Sử dụng
php74 -S localhost:8000 -t public
oil74 refine migrate
composer74 install
```

### Cách 3: Sử dụng update-alternatives để chuyển đổi

```bash
# Xem các PHP versions có sẵn
sudo update-alternatives --list php

# Cấu hình alternatives
sudo update-alternatives --config php

# Chọn PHP 7.4 từ menu
```

## Kiểm tra extensions cần thiết

FuelPHP cần các extensions sau. Kiểm tra xem đã cài đặt chưa:

```bash
php7.4 -m | grep -E "pdo|mysql|xml|mbstring|curl|zip|gd|json"
```

Nếu thiếu extension nào, cài đặt:

```bash
sudo apt install php7.4-<extension_name>
```

## Cấu hình PHP-FPM (nếu dùng Nginx)

Nếu bạn dùng Nginx với PHP-FPM:

```bash
# Cài đặt PHP-FPM
sudo apt install php7.4-fpm

# Khởi động service
sudo systemctl start php7.4-fpm
sudo systemctl enable php7.4-fpm

# Kiểm tra status
sudo systemctl status php7.4-fpm
```

Cấu hình Nginx để sử dụng PHP 7.4-FPM:

```nginx
location ~ \.php$ {
    fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
    fastcgi_index index.php;
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}
```

## Cấu hình Apache (nếu dùng Apache)

Nếu bạn dùng Apache:

```bash
# Cài đặt Apache module
sudo apt install libapache2-mod-php7.4

# Disable PHP 8.3 (nếu có)
sudo a2dismod php8.3

# Enable PHP 7.4
sudo a2enmod php7.4

# Restart Apache
sudo systemctl restart apache2
```

## Script tự động cài đặt

Tạo file `install-php74.sh`:

```bash
#!/bin/bash

echo "Cài đặt PHP 7.4 cho FuelPHP..."

# Thêm repository
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update

# Cài đặt PHP 7.4 và extensions
sudo apt install -y php7.4 php7.4-cli php7.4-fpm php7.4-common \
    php7.4-mysql php7.4-xml php7.4-mbstring php7.4-curl \
    php7.4-zip php7.4-gd php7.4-json php7.4-bcmath

# Kiểm tra
echo "PHP version:"
php7.4 -v

echo "PHP extensions:"
php7.4 -m

echo "Cài đặt hoàn tất!"
```

Chạy script:
```bash
chmod +x install-php74.sh
./install-php74.sh
```

## Troubleshooting

### Lỗi: "Package not found"

Đảm bảo đã thêm repository:
```bash
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
```

### Lỗi: "Command not found: php7.4"

Kiểm tra xem đã cài đặt chưa:
```bash
which php7.4
dpkg -l | grep php7.4
```

### Lỗi: `update-alternatives --set php` không hoạt động, vẫn hiển thị PHP 8.4

Nếu sau khi chạy `sudo update-alternatives --set php /usr/bin/php7.4` mà `php -v` vẫn hiển thị PHP 8.4, có thể do:

1. **Laravel Herd, Valet hoặc tool tương tự đang override PATH:**
```bash
# Kiểm tra PHP đang được sử dụng
which php

# Nếu thấy đường dẫn như /home/user/.config/herd-lite/bin/php
# Thì Herd đang override system PHP
```

**Giải pháp:**

**Cách 1: Sử dụng PHP 7.4 trực tiếp (khuyến nghị)**
```bash
# Luôn sử dụng đường dẫn đầy đủ
php7.4 -v
php7.4 -S localhost:8000 -t public
php7.4 oil refine migrate
```

**Cách 2: Tạo alias trong ~/.bashrc hoặc ~/.zshrc**
```bash
# Thêm vào cuối file ~/.bashrc hoặc ~/.zshrc
alias php='/usr/bin/php7.4'
alias php74='/usr/bin/php7.4'

# Reload shell
source ~/.bashrc  # hoặc source ~/.zshrc

# Kiểm tra
php -v
```

**Cách 3: Sửa PATH để ưu tiên system PHP**
```bash
# Thêm vào ~/.bashrc hoặc ~/.zshrc (đặt trước Herd/Valet PATH)
export PATH="/usr/bin:/usr/local/bin:$PATH"

# Reload shell
source ~/.bashrc
```

**Cách 4: Kiểm tra và sửa alternatives (nếu cần)**
```bash
# Xem alternatives hiện tại
ls -la /etc/alternatives/php

# Đảm bảo đã set đúng
sudo update-alternatives --install /usr/bin/php php /usr/bin/php7.4 1
sudo update-alternatives --install /usr/bin/php php /usr/bin/php8.3 2
sudo update-alternatives --set php /usr/bin/php7.4

# Kiểm tra system PHP (bỏ qua Herd)
/usr/bin/php -v
```

**Lưu ý:** Nếu bạn cần Herd/Valet cho các project khác, tốt nhất là sử dụng `php7.4` trực tiếp cho FuelPHP project.

**Script tự động tạo alias PHP 7.4:**

Tạo file `setup-php74-alias.sh`:
```bash
#!/bin/bash

echo "Thiết lập alias PHP 7.4..."

# Xác định shell config file
if [ -f "$HOME/.zshrc" ]; then
    SHELL_CONFIG="$HOME/.zshrc"
elif [ -f "$HOME/.bashrc" ]; then
    SHELL_CONFIG="$HOME/.bashrc"
else
    SHELL_CONFIG="$HOME/.bash_profile"
fi

# Kiểm tra xem alias đã tồn tại chưa
if grep -q "alias php='/usr/bin/php7.4'" "$SHELL_CONFIG" 2>/dev/null; then
    echo "Alias đã tồn tại trong $SHELL_CONFIG"
else
    echo "" >> "$SHELL_CONFIG"
    echo "# PHP 7.4 alias cho FuelPHP" >> "$SHELL_CONFIG"
    echo "alias php='/usr/bin/php7.4'" >> "$SHELL_CONFIG"
    echo "alias php74='/usr/bin/php7.4'" >> "$SHELL_CONFIG"
    echo "Đã thêm alias vào $SHELL_CONFIG"
fi

echo ""
echo "Để sử dụng ngay, chạy:"
echo "  source $SHELL_CONFIG"
echo ""
echo "Hoặc mở terminal mới."
echo ""
echo "Kiểm tra:"
echo "  php -v"
echo "  php74 -v"
```

Chạy script:
```bash
chmod +x setup-php74-alias.sh
./setup-php74-alias.sh
source ~/.bashrc  # hoặc source ~/.zshrc
```

### Muốn giữ cả PHP 8 và PHP 7.4

Bạn có thể cài đặt cả hai và chuyển đổi khi cần:
```bash
# Sử dụng PHP 7.4
php7.4 -v

# Sử dụng PHP 8
php8.3 -v

# Đặt mặc định
sudo update-alternatives --config php
```

### Lỗi: Repository không tìm thấy (404 Not Found) hoặc Connection timeout

Khi chạy `sudo apt update`, bạn có thể gặp lỗi như:
- `404 Not Found` cho repository `ppa.launchpadcontent.net/ubuntu-vn/ppa/ubuntu`
- `Connection timed out` cho repository `deb.opera.com/opera-stable`

**Giải pháp:**

1. **Xem danh sách các repository có vấn đề:**
```bash
sudo apt update 2>&1 | grep -E "Err:|404|timed out"
```

2. **Xóa repository có vấn đề:**

   **Cách 1: Xóa bằng add-apt-repository (cho PPA)**
```bash
# Xóa PPA ubuntu-vn
sudo add-apt-repository --remove ppa:ubuntu-vn/ppa -y
```

   **Cách 2: Xóa thủ công từ sources.list**
```bash
# Xem các file sources
ls /etc/apt/sources.list.d/

# Xóa file repository có vấn đề (ví dụ: ubuntu-vn-ppa-noble.list)
sudo rm /etc/apt/sources.list.d/ubuntu-vn-ppa-noble.list

# Hoặc xóa repository Opera
sudo rm /etc/apt/sources.list.d/opera-stable.list
```

   **Cách 3: Comment dòng repository trong sources.list**
```bash
# Mở file sources.list
sudo nano /etc/apt/sources.list

# Tìm và comment (thêm #) các dòng chứa repository có vấn đề
# Ví dụ:
# deb https://deb.opera.com/opera-stable stable main
```

3. **Cập nhật lại:**
```bash
sudo apt update
```

4. **Nếu vẫn còn lỗi, bỏ qua lỗi và tiếp tục:**
```bash
# Cập nhật và bỏ qua lỗi repository
sudo apt update --allow-releaseinfo-change 2>&1 | grep -v "404\|timed out"

# Hoặc cập nhật bình thường (lỗi sẽ hiển thị nhưng không chặn quá trình)
sudo apt update
```

5. **Kiểm tra repository còn hoạt động:**
```bash
# Xem tất cả repository đang được sử dụng
apt-cache policy | grep -E "http|https" | sort -u
```

**Lưu ý:** Việc xóa repository không ảnh hưởng đến các package đã cài đặt, chỉ ngăn cập nhật từ repository đó.

**Script tự động sửa lỗi repository:**

Tạo file `fix-repository-errors.sh`:
```bash
#!/bin/bash

echo "Đang kiểm tra và sửa lỗi repository..."

# Xóa repository ubuntu-vn nếu có
if [ -f "/etc/apt/sources.list.d/ubuntu-vn-ppa-noble.list" ]; then
    echo "Xóa repository ubuntu-vn..."
    sudo rm /etc/apt/sources.list.d/ubuntu-vn-ppa-noble.list
fi

# Xóa repository Opera nếu có
if [ -f "/etc/apt/sources.list.d/opera-stable.list" ]; then
    echo "Xóa repository Opera..."
    sudo rm /etc/apt/sources.list.d/opera-stable.list
fi

# Xóa bằng add-apt-repository nếu có thể
sudo add-apt-repository --remove ppa:ubuntu-vn/ppa -y 2>/dev/null || true

# Cập nhật lại
echo "Đang cập nhật package list..."
sudo apt update

echo "Hoàn tất!"
```

Chạy script:
```bash
chmod +x fix-repository-errors.sh
./fix-repository-errors.sh
```

## Kiểm tra sau khi cài đặt

1. **Kiểm tra PHP version:**
```bash
php7.4 -v
```

2. **Kiểm tra extensions:**
```bash
php7.4 -m
```

3. **Test với FuelPHP:**
```bash
cd /media/tuyendev/Data/project/php/fuel/fuelphp-1.8.2
php7.4 -S localhost:8000 -t public
```

4. **Test Oil CLI:**
```bash
php7.4 oil --version
```

## Kết luận

Sau khi cài đặt PHP 7.4, bạn có thể:
- Chạy FuelPHP mà không gặp lỗi tương thích
- Sử dụng tất cả tính năng của FuelPHP 1.8.2
- Chuyển đổi giữa PHP 7.4 và PHP 8 khi cần

Tiếp theo, hãy đọc `HUONG_DAN_CAI_DAT.md` để tiếp tục cài đặt FuelPHP.

