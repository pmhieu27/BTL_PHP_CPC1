# Hệ thống quản lý suất ăn nội bộ CPC1 Hà Nội

Ứng dụng web giúp nhân viên đăng ký và nhượng suất ăn, bộ phận bếp lập thực đơn và phát suất, quản trị viên duyệt thực đơn và theo dõi báo cáo. Hệ thống phục vụ một ca trưa và được phát triển bởi nhóm 5 thành viên.

## Mục lục

- [1. Tính năng chính](#1-tính-năng-chính)
- [2. Công nghệ sử dụng](#2-công-nghệ-sử-dụng)
- [3. Yêu cầu](#3-yêu-cầu)
- [4. Cài đặt và chạy](#4-cài-đặt-và-chạy)
    - [Tạo tài khoản quản trị đầu tiên](#tạo-tài-khoản-quản-trị-đầu-tiên)
    - [Cấu hình email](#cấu-hình-email)
    - [Chạy trong các lần tiếp theo](#chạy-trong-các-lần-tiếp-theo)
- [5. Hướng dẫn sử dụng](#5-hướng-dẫn-sử-dụng)
- [6. Cấu trúc thư mục](#6-cấu-trúc-thư-mục)
    - [Thư mục chính](#thư-mục-chính)
    - [Mô hình MVC](#mô-hình-mvc)
- [7. Kiểm thử](#7-kiểm-thử)
- [8. Lỗi thường gặp](#8-lỗi-thường-gặp)

## 1. Tính năng chính

| Vai trò           | Chức năng                                                                                                                        |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **Nhân viên**     | Xem thực đơn, đăng ký hoặc hủy suất, nhượng đích danh hoặc công khai, đăng ký chờ, xem mã QR và gửi phản hồi.                    |
| **Bếp**           | Lập thực đơn theo ngày, nhập CSV/XLSX, gửi duyệt, theo dõi số suất đã chốt và xác nhận phát suất bằng QR hoặc check-in thủ công. |
| **Quản trị viên** | Quản lý tài khoản, phòng ban và quyền, duyệt thực đơn, thiết lập lịch phục vụ, xem và xuất báo cáo CSV.                          |

Suất nhượng công khai được ghép theo thứ tự chờ FIFO. Khi nhượng thành công, hệ thống vô hiệu hóa QR cũ và cấp mã mới cho người nhận.

## 2. Công nghệ sử dụng

| **Component** | **Technology** |
| --- | --- |
| Backend | PHP 8.3+, Laravel 13, Eloquent ORM |
| Frontend | Blade, Bootstrap 5, CSS, JavaScript |
| Database | MySQL/MariaDB, SQLite |
| Build Tools | Vite 8, Composer, npm |
| Libraries | `qrcode`, `html5-qrcode`, OpenSpout |
| Testing | PHPUnit |

## 3. Yêu cầu

- **PHP 8.3 trở lên** và Composer 2. Dự án dùng **Laravel 13**.
- **MySQL hoặc MariaDB** và trình khách `mysql` có trong PATH.
- **Node.js 22.12 trở lên trong dòng 22 LTS** và npm để build tài nguyên giao diện bằng Vite.
- Để quét QR bằng camera, truy cập qua `localhost` hoặc HTTPS và cấp quyền camera cho trình duyệt.

## 4. Cài đặt và chạy

### Bước 1. Kiểm tra công cụ

Bật **MySQL** trong XAMPP hoặc khởi động dịch vụ MySQL/MariaDB trên máy. Nếu dùng phpMyAdmin của XAMPP để tạo database, bật thêm **Apache**. Khi đã có database, Laravel chạy bằng `php artisan serve`.

```bash
php -v
composer --version
node --version
npm --version
mysql --version
```

Nếu PowerShell trên Windows chưa nhận `php` hoặc `mysql` và XAMPP được cài ở `C:\xampp`, thêm đường dẫn cho phiên terminal hiện tại:

```powershell
$env:Path = "C:\xampp\php;C:\xampp\mysql\bin;$env:Path"
```

Kiểm tra lại phiên bản PHP sau khi chỉnh PATH. Nếu Composer báo thiếu extension, dùng `php --ini` để tìm file `php.ini` của PHP CLI và bật extension được báo thiếu.

### Bước 2. Clone và cài thư viện

```bash
git clone https://github.com/pmhieu27/BTL_PHP_CPC1.git
cd BTL_PHP_CPC1
composer install
npm ci
```

Chạy các lệnh từ thư mục chứa file `artisan`. Nếu đã clone rồi, mở terminal tại thư mục dự án và bắt đầu từ `composer install`.

### Bước 3. Tạo database và cấu hình môi trường

Trong phpMyAdmin, mở tab **SQL** và chạy câu lệnh sau để tạo database mới. Bạn cũng có thể chạy câu lệnh trong trình khách MySQL sau khi đăng nhập.

```sql
CREATE DATABASE meal_cpc1
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;
```

Nếu tên `meal_cpc1` đã được dùng, hãy chọn tên khác cho bản cài mới và dùng cùng tên đó trong `.env`. Tạo `.env` từ file mẫu khi dự án chưa có cấu hình:

```bash
cp .env.example .env
```

Trên PowerShell, dùng `Copy-Item .env.example .env`. Mở `.env` để kiểm tra và sửa các giá trị sau cho khớp với máy:

```dotenv
APP_ENV=local
APP_DEBUG=false
APP_URL=http://127.0.0.1:8000
APP_TIMEZONE=Asia/Ho_Chi_Minh

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=meal_cpc1
DB_USERNAME=root
DB_PASSWORD=
```

`root` và mật khẩu trống chỉ là ví dụ cho môi trường local. Nếu MySQL dùng cổng hoặc mật khẩu khác, điền giá trị thực tương ứng.

### Bước 4. Khởi tạo schema và mở ứng dụng

```bash
php artisan config:clear
php artisan key:generate
php artisan migrate
php artisan storage:link
npm run build
php artisan serve --host=127.0.0.1 --port=8000
```

- Chạy `key:generate` khi tạo `.env` lần đầu. Nếu mở lại một bản cài đang dùng, giữ nguyên `APP_KEY`.
- Trên database trống, `migrate` nạp [schema MySQL](database/schema/mysql-schema.sql) cùng quyền mặc định. Nếu không có trình khách `mysql`, bạn có thể nhập file SQL qua phpMyAdmin vào database trống thay cho bước `migrate` lần đầu.
- `storage:link` tạo liên kết phục vụ ảnh tải lên. `npm run build` tạo tài nguyên giao diện, gồm phần hiển thị và quét QR.
- Giữ terminal chạy server, mở [http://127.0.0.1:8000](http://127.0.0.1:8000) rồi tạo tài khoản quản trị theo bước dưới. Nhấn `Ctrl+C` để dừng server.

### Tạo tài khoản quản trị đầu tiên

Mở terminal khác trong thư mục dự án và chạy `php artisan tinker`. Thay email, mã nhân viên và mật khẩu mẫu bằng thông tin bạn chọn rồi nhập:

```php
\App\Models\User::create([
    'employee_code' => 'ADMIN001',
    'full_name' => 'Quản trị hệ thống',
    'role' => 'admin',
    'status' => 'active',
    'email' => 'admin@example.com',
    'password' => \Illuminate\Support\Facades\Hash::make('ThayBangMatKhauRieng'),
]);
```

Gõ `exit` để thoát. Đăng nhập bằng tài khoản vừa tạo để thêm tài khoản Bếp và Nhân viên. Seeder mặc định chỉ tạo một tài khoản nhân viên thử nghiệm.

### Cấu hình email

Ứng dụng dùng email để gửi thông tin tài khoản mới và mã OTP khi đổi hoặc đặt lại mật khẩu. Hệ thống gửi OTP đến **email cá nhân** lưu trong hồ sơ, còn **email doanh nghiệp** dùng để đăng nhập.

**Thử trên máy local:** Giữ `MAIL_MAILER=log` trong `.env`. Laravel ghi nội dung email vào `storage/logs/laravel.log` để bạn kiểm tra mà không cần tài khoản SMTP.

**Gửi email thật qua Gmail:** Dùng một tài khoản Gmail gửi thư. Bật xác minh hai bước và tạo [mật khẩu ứng dụng](https://support.google.com/accounts/answer/185833) nếu tài khoản hỗ trợ. Dùng mật khẩu ứng dụng cho `MAIL_PASSWORD`. Gmail dùng `smtp.gmail.com` qua cổng `587` với STARTTLS. [Thông số SMTP của Gmail](https://support.google.com/mail/answer/7104828)

```dotenv
MAIL_MAILER=smtp
MAIL_SCHEME=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=ten-gui@gmail.com
MAIL_PASSWORD=mat_khau_ung_dung
MAIL_FROM_ADDRESS=ten-gui@gmail.com
MAIL_FROM_NAME="${APP_NAME}"
```

Chạy `php artisan config:clear` sau khi sửa `.env`. Để kiểm tra, mở **Quên mật khẩu**, nhập đúng cả email doanh nghiệp và email cá nhân của một tài khoản đang hoạt động, rồi xem hộp thư đến hoặc thư rác. Nếu chưa nhận được, xem lỗi gửi thư trong `storage/logs/laravel.log`. Lưu thông tin SMTP trong `.env` local hoặc phần biến môi trường của máy chủ.

### Chạy trong các lần tiếp theo

- Bật MySQL/MariaDB và chạy `php artisan serve --host=127.0.0.1 --port=8000`. Mở lại địa chỉ trên trình duyệt và đăng nhập bằng tài khoản đã tạo. Khi chỉnh giao diện, dùng `npm run dev` trong terminal riêng hoặc chạy lại `npm run build`.
- Sau khi lấy code mới, chạy `composer install`, `npm ci`, `php artisan config:clear`, `php artisan migrate`, `npm run build` và `php artisan view:clear`. Với database cũ chưa chuyển sang schema mới, xem [hướng dẫn nâng cấp](MIGRATION.md) trước.
- Dùng `php artisan schedule:work` nếu muốn tác vụ đánh dấu No-show chạy định kỳ khi không có người mở trang.
- Khi công khai demo, dùng HTTPS, `APP_ENV=production`, `APP_DEBUG=false` và trỏ web server đến thư mục `public/`.

## 5. Hướng dẫn sử dụng

1. Đăng nhập bằng tài khoản **Bếp** để lập thực đơn và gửi duyệt.
2. Dùng tài khoản **Quản trị viên** để duyệt thực đơn và tạo tài khoản theo vai trò cần thử.
3. Dùng tài khoản **Nhân viên** để đăng ký suất. Khi đến khung giờ cho phép, thử nhượng suất hoặc đăng ký chờ.
4. Khi đến giờ phát suất, Nhân viên mở mã QR. Bếp quét, đối chiếu thông tin và xác nhận phát suất.
5. Mở **Báo cáo** để xem số suất đã chốt, đã nhận và vắng mặt theo thời gian, phòng ban hoặc nhân viên.

## 6. Cấu trúc thư mục

### Thư mục chính

```text
app/
├── Http/Controllers/   # Controller nhận và điều phối yêu cầu
├── Http/Requests/      # Kiểm tra dữ liệu đầu vào
├── Models/             # Model Eloquent và quan hệ dữ liệu
├── Services/           # Quy tắc nghiệp vụ, gồm xác minh OTP
└── Mail/               # Định nghĩa các email của ứng dụng
config/mail.php         # Đọc cấu hình gửi email từ .env
database/schema/        # Schema MySQL/MariaDB và SQLite kiểm thử
resources/views/        # Giao diện Blade và mẫu email
routes/                 # Route web và lịch tác vụ
tests/                  # Kiểm thử nghiệp vụ
```

Xem thêm [ERD của 19 bảng nghiệp vụ](ERD.md) và [ghi chú về schema](MIGRATION.md).

### Mô hình MVC

Dự án dùng **Laravel MVC**, với lớp **Service** để tổ chức các quy tắc nghiệp vụ dùng chung.

| Thành phần | Vị trí | Vai trò |
| --- | --- | --- |
| **Model** | `app/Models/` | Ánh xạ bảng và quan hệ bằng Eloquent. Ví dụ, `MealRegistration` liên kết suất ăn với nhân viên, bản ghi check-in và giao dịch nhượng. |
| **View** | `resources/views/` | Dùng Blade để hiển thị dữ liệu và biểu mẫu cho Nhân viên, Bếp và Quản trị viên. |
| **Controller** | `app/Http/Controllers/` | Tiếp nhận yêu cầu đã qua route và middleware, gọi service, rồi trả về trang Blade, chuyển hướng hoặc JSON tùy thao tác. |
| **Service** | `app/Services/` | Xử lý quy tắc nghiệp vụ như hạn đăng ký, nhượng suất, check-in và tổng hợp báo cáo. |

Ví dụ, khi nhân viên đăng ký suất, route `employee.meals.store` kiểm tra quyền. `MealRegistrationRequest` kiểm tra dữ liệu gửi lên, rồi `MealController` gọi `MealRegistrationService` để kiểm tra điều kiện và lưu suất qua Eloquent vào MySQL. Controller chuyển người dùng về trang trước kèm thông báo kết quả.

## 7. Kiểm thử

Bật extension `pdo_sqlite` và chạy:

```bash
php artisan test --compact
```

Bộ test dùng schema SQLite trong bộ nhớ, tách khỏi database MySQL/MariaDB của ứng dụng.

## 8. Lỗi thường gặp

| Hiện tượng                                         | Cách xử lý                                                                                    |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Terminal không nhận `php`, `composer` hoặc `mysql` | Kiểm tra PATH và mở lại terminal sau khi cập nhật.                                            |
| Không kết nối được database                        | Bật MySQL/MariaDB, kiểm tra các biến `DB_*` trong `.env` rồi chạy `php artisan config:clear`. |
| Thiếu Vite manifest hoặc QR không tải              | Chạy `npm ci` và `npm run build`.                                                             |
| Ảnh tải lên không hiển thị                         | Kiểm tra liên kết lưu trữ bằng `php artisan storage:link`.                                    |
| Không bật được camera                              | Mở ứng dụng qua HTTPS hoặc localhost và cấp quyền camera.                                     |
| Cổng 8000 đang bận                                 | Chạy `php artisan serve --port=8001` và truy cập cổng mới.                                    |
