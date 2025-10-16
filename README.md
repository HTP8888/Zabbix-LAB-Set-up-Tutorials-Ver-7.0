
# 🛠️ Hướng dẫn Cài đặt Zabbix 7.0 LTS trên Ubuntu 22.04

Dự án này hướng dẫn chi tiết cách cài đặt và cấu hình **Zabbix 7.0 LTS** – hệ thống giám sát mã nguồn mở phổ biến – trên **Ubuntu 22.04** với cơ sở dữ liệu **MySQL**.

---

## 📁 Mục lục
- [Giới thiệu](#-giới-thiệu)
- [Yêu cầu hệ thống](#-yêu-cầu-hệ-thống)
- [Bước 1: Cài đặt Repository của Zabbix](#-bước-1-cài-đặt-repository-của-zabbix)
- [Bước 2: Cài đặt Zabbix Server, Frontend và Agent](#-bước-2-cài-đặt-zabbix-server-frontend-và-agent)
- [Bước 3: Cài đặt & Cấu hình Database (MySQL)](#-bước-3-cài-đặt--cấu-hình-database-mysql)
- [Bước 4: Cấu hình Zabbix Server](#-bước-4-cấu-hình-zabbix-server)
- [Bước 5: Khởi động Dịch vụ](#-bước-5-khởi-động-dịch-vụ)
- [Bước 6: Hoàn tất Cài đặt qua Web UI](#-bước-6-hoàn-tất-cài-đặt-qua-web-ui)
- [Thông tin Đăng nhập Mặc định](#-thông-tin-đăng-nhập-mặc-định)
- [📜 Giấy phép](#-giấy-phép)

---

## 📖 Giới thiệu

**Zabbix** là một nền tảng giám sát mã nguồn mở mạnh mẽ dùng để theo dõi máy chủ, thiết bị mạng, ứng dụng và dịch vụ theo thời gian thực.  
Trong hướng dẫn này, chúng ta sẽ cài đặt:
- ✅ Zabbix Server  
- ✅ Zabbix Frontend (Web UI)  
- ✅ Zabbix Agent  
- ✅ Cơ sở dữ liệu MySQL  

---

## 💻 Yêu cầu hệ thống

| Thành phần      | Phiên bản khuyến nghị              |
|------------------|-----------------------------------|
| Hệ điều hành    | Ubuntu Server 22.04 LTS           |
| Zabbix           | 7.0 LTS                           |
| Database         | MySQL 8.0+                        |
| PHP              | 8.1+                              |
| Apache2          | 2.4+                              |

---

## 🚀 Bước 1: Cài đặt Repository của Zabbix

```bash
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_7.0-1+ubuntu22.04_all.deb
sudo dpkg -i zabbix-release_7.0-1+ubuntu22.04_all.deb
sudo apt update
```

---

## 📦 Bước 2: Cài đặt Zabbix Server, Frontend và Agent

```bash
sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent
```

---

## 💾 Bước 3: Cài đặt & Cấu hình Database (MySQL)

```bash
sudo apt install mysql-server
sudo mysql
```

Tạo cơ sở dữ liệu và người dùng:

```sql
create database zabbix character set utf8mb4 collate utf8mb4_bin;
create user 'zabbix'@'localhost' identified by '123456';
grant all privileges on zabbix.* to 'zabbix'@'localhost';
set global log_bin_trust_function_creators = 1;
quit;
```

Nhập cấu trúc cơ sở dữ liệu:

```bash
sudo zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
```

Tắt lại cờ:

```sql
set global log_bin_trust_function_creators = 0;
```

---

## ⚙️ Bước 4: Cấu hình Zabbix Server

Chỉnh sửa file cấu hình:

```bash
sudo nano /etc/zabbix/zabbix_server.conf
```

Bỏ comment và thêm mật khẩu:

```ini
DBPassword=123456
```

---

## 🔁 Bước 5: Khởi động Dịch vụ

```bash
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

---

## 🌐 Bước 6: Hoàn tất Cài đặt qua Web UI

Truy cập giao diện web:

```
http://<IP-server>/zabbix
```

- ✅ Kiểm tra yêu cầu hệ thống  
- ✅ Cấu hình kết nối cơ sở dữ liệu  
- ✅ Hoàn tất cấu hình và đăng nhập

---

## 🔐 Thông tin Đăng nhập Mặc định

| Thông tin       | Giá trị               |
|------------------|-----------------------|
| Username         | `Admin`              |
| Password         | `zabbix`            |
| Database user    | `zabbix`            |
| Database pass    | `123456`            |

⚠️ **Lưu ý:** Hãy đổi mật khẩu mặc định của tài khoản `Admin` sau khi đăng nhập lần đầu.

---

## 📜 Giấy phép

Dự án này được phát hành dưới giấy phép [MIT License](LICENSE).  
Bạn có thể tự do sao chép, chỉnh sửa và phân phối cho mục đích học tập và triển khai nội bộ.

---

## ✨ Tác giả

- 👤 **Hoàng Trần Phong** – PTIT  
- 📧 Email: `phonght.b21vt339@stu.ptit.edu.vn`  
- 🌐 GitHub: [HTP8888](https://github.com/HTP8888)

---

⭐ Nếu bạn thấy dự án hữu ích, hãy để lại một **Star** để ủng hộ nhé!
