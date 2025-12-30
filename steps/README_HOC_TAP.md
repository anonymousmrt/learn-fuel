# Hướng dẫn học FuelPHP - Tài liệu tổng hợp

## Tổng quan

Đây là bộ tài liệu học tập FuelPHP được thiết kế cho developer đã có kinh nghiệm Laravel, giúp học nhanh nhất trong 3 ngày.

## Cấu trúc tài liệu

### 1. Hướng dẫn cài đặt
- **File:** `HUONG_DAN_CAI_DAT.md`
- **Nội dung:** Hướng dẫn chi tiết cài đặt môi trường, cấu hình database, và chạy ứng dụng

### 2. So sánh Laravel vs FuelPHP
- **File:** `SO_SANH_LARAVEL_FUELPHP.md`
- **Nội dung:** Bảng so sánh trực tiếp giữa Laravel và FuelPHP để học nhanh hơn

### 3. Bài học Ngày 1
- **File:** `BAI_HOC_NGAY_1.md`
- **Nội dung:** Routing, Controllers, Views - Cơ bản về FuelPHP

### 4. Ví dụ thực hành Ngày 1
- **File:** `VI_DU_THUC_HANH_NGAY_1.md`
- **Nội dung:** Ví dụ code đầy đủ để tạo Blog controller và views

### 5. Bài học Ngày 2
- **File:** `BAI_HOC_NGAY_2.md`
- **Nội dung:** Database, ORM, Migrations, HMVC

### 6. Bài học Ngày 3
- **File:** `BAI_HOC_NGAY_3.md`
- **Nội dung:** Authentication, Security, Validation, Forms, Oil CLI

### 7. Dự án thực hành
- **File:** `DU_AN_THUC_HANH.md`
- **Nội dung:** Hướng dẫn xây dựng ứng dụng Blog đầy đủ

## Lộ trình học tập

### Ngày 1: Cài đặt & Cơ bản (4-6 giờ)

**Buổi sáng (1-2 giờ):**
1. Đọc `HUONG_DAN_CAI_DAT.md`
2. Cài đặt môi trường
3. Cấu hình database
4. Chạy ứng dụng thành công

**Buổi chiều (3-4 giờ):**
1. Đọc `SO_SANH_LARAVEL_FUELPHP.md` để hiểu sự khác biệt
2. Đọc `BAI_HOC_NGAY_1.md`
3. Thực hành theo `VI_DU_THUC_HANH_NGAY_1.md`
4. Tạo controller và views mới

**Checklist:**
- [ ] Cài đặt thành công FuelPHP
- [ ] Hiểu cấu trúc thư mục
- [ ] Tạo được controller và view mới
- [ ] Cấu hình routing cơ bản
- [ ] So sánh được với Laravel

### Ngày 2: Database, ORM & HMVC (5-7 giờ)

**Buổi sáng (3-4 giờ):**
1. Đọc phần Database & ORM trong `BAI_HOC_NGAY_2.md`
2. Cấu hình database
3. Tạo migrations
4. Tạo models với ORM
5. Thực hành CRUD với ORM
6. Học relationships

**Buổi chiều (2-3 giờ):**
1. Đọc phần HMVC trong `BAI_HOC_NGAY_2.md`
2. Hiểu HMVC pattern
3. Thực hành HMVC
4. Tạo module đơn giản

**Checklist:**
- [ ] Cấu hình database
- [ ] Tạo và chạy migrations
- [ ] Tạo model với ORM
- [ ] Hiểu relationships trong ORM
- [ ] Thực hành HMVC cơ bản
- [ ] Tạo module đơn giản

### Ngày 3: Auth, Validation & Nâng cao (4-6 giờ)

**Buổi sáng (2-3 giờ):**
1. Đọc phần Authentication trong `BAI_HOC_NGAY_3.md`
2. Cài đặt và cấu hình Auth
3. Implement login/register/logout
4. Học Security features
5. Học Sessions

**Buổi chiều (2-3 giờ):**
1. Đọc phần Validation & Forms trong `BAI_HOC_NGAY_3.md`
2. Học Validation class
3. Học Fieldset
4. Thành thạo Oil CLI
5. Học các tính năng khác (Email, Cache, Log)

**Checklist:**
- [ ] Cài đặt và sử dụng Auth
- [ ] Hiểu Security features
- [ ] Validation và Forms
- [ ] Sử dụng Oil CLI thành thạo
- [ ] Xây dựng CRUD đầy đủ

### Dự án thực hành

Sau khi hoàn thành 3 ngày học, thực hành theo `DU_AN_THUC_HANH.md`:
- Xây dựng ứng dụng Blog đầy đủ
- Áp dụng tất cả kiến thức đã học
- Củng cố và nắm vững FuelPHP

## Mẹo học nhanh

1. **Tận dụng kiến thức Laravel:** So sánh trực tiếp khi học
2. **Thực hành ngay:** Mỗi khái niệm học xong làm ví dụ ngay
3. **Đọc code mẫu:** Xem code trong `fuel/app/` để hiểu pattern
4. **Dùng Oil CLI:** Tận dụng scaffolding để học cấu trúc
5. **Focus vào khác biệt:** HMVC, ORM syntax, Routing config

## Tài nguyên bổ sung

### Documentation trong project
- `docs/index.html` - Tài liệu chính
- `docs/general/` - Các khái niệm chung
- `docs/classes/` - API reference
- `docs/packages/` - Package documentation

### Code examples
- `fuel/app/classes/controller/welcome.php` - Controller mẫu
- `fuel/app/config/routes.php` - Routes mẫu
- `fuel/app/views/welcome/` - Views mẫu

### External resources
- https://fuelphp.com/docs - Official docs
- https://fuelphp.com/api - API browser
- https://forums.fuelphp.com - Community forum

## Troubleshooting

### Lỗi thường gặp

1. **PHP 8.4 compatibility:** FuelPHP 1.8.2 có thể có một số cảnh báo với PHP 8.4, nhưng vẫn hoạt động được.

2. **Permission errors:** 
```bash
chmod -R 777 fuel/app/cache
chmod -R 777 fuel/app/logs
chmod -R 777 fuel/app/tmp
```

3. **Database connection:** Kiểm tra config trong `fuel/app/config/development/db.php`

4. **Routes không hoạt động:** Kiểm tra `.htaccess` (Apache) hoặc nginx config

## Kết luận

Sau khi hoàn thành lộ trình này, bạn sẽ:
- Hiểu rõ cấu trúc và cách hoạt động của FuelPHP
- So sánh được với Laravel
- Có thể xây dựng ứng dụng với FuelPHP
- Nắm vững các khái niệm cốt lõi: Routing, Controllers, Views, ORM, HMVC, Auth, Validation

Chúc bạn học tập thành công! 🚀

