# SharifLicense — WordPress License Management Plugin | پلاگین مدیریت لایسنس وردپرس

> **Secure license key management and verification system for any software, plugin, or theme — managed from your WordPress site.**
> **سیستم امن مدیریت و اعتبارسنجی لایسنس برای هر نوع نرم‌افزار، پلاگین یا قالب — مدیریت شده از سایت وردپرسی شما.**

[![WordPress](https://img.shields.io/badge/WordPress-Compatible-blue?logo=wordpress)](https://wordpress.org)
[![PHP](https://img.shields.io/badge/PHP-7.4%2B-purple?logo=php)](https://php.net)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Encryption](https://img.shields.io/badge/Encryption-AES--256--CBC-red)](#security)

---

## 🌐 English

SharifLicense is a **free, open-source WordPress plugin** that gives you full control over license key generation, management, and validation. Whether you're selling WordPress plugins, themes, desktop applications, web software, or any other product — SharifLicense provides a secure REST API to verify licenses by **key, domain, IP address, and expiry date**. Your customers can use any reseller software or billing system they prefer; SharifLicense simply validates the license on your end.

### Why SharifLicense?

- **Self-hosted** — your license data never leaves your own server
- **AES-256-CBC encryption** — all sensitive data stored encrypted
- **REST API** — integrate with any language (PHP, Python, Node.js, etc.)
- **Domain + IP locking** — prevent license sharing
- **Jalali (Shamsi) calendar** — built-in support for Persian date pickers
- **No monthly fees** — deploy once, use forever

### ✨ Features

| Feature | Description |
|---------|-------------|
| License CRUD | Create, edit, and delete licenses from the WordPress admin panel |
| Domain Lock | Each license is tied to a unique domain |
| IP Whitelist | Allow multiple IP addresses per license |
| Expiry Control | Set expiry dates with Jalali/Gregorian calendar support |
| Secure Storage | License key, domain, and IP stored with AES-256-CBC encryption |
| REST API | Single POST endpoint for real-time license validation |
| Secret Key Auth | Endpoint protected by a per-site secret key |
| Universal | Works with any software, app, plugin, or service your resellers sell |

### 📦 Installation

1. Download or clone this repository.
2. Copy the `sharif-license` folder into `wp-content/plugins/`.
3. Go to **WordPress Dashboard → Plugins** and activate **SharifLicense**.
4. The database tables and encryption keys are created automatically on activation.
5. If the API endpoint returns 404, go to **Settings → Permalinks** and click **Save Changes** once.

> After a schema update, deactivate and reactivate the plugin to migrate the database.

### 🔌 Verification API

```
POST /api/validate
```

**Headers:**
```
Content-Type: application/json
X-Secret-Key: <YOUR_SECRET_KEY>
```

**Request body:**
```json
{
  "license_key": "XXXX-XXXX-XXXX-XXXX",
  "domain": "example.com",
  "ip": "1.2.3.4"
}
```

**Responses:**
```json
{ "valid": true,  "message": "" }
{ "valid": false, "message": "License has expired" }
{ "valid": false, "message": "License is invalid" }
{ "valid": false, "message": "Unauthorized" }
```

**cURL example:**
```bash
curl -X POST https://yoursite.com/api/validate \
  -H "Content-Type: application/json" \
  -H "X-Secret-Key: YOUR_SECRET" \
  -d '{"license_key":"XXXX-XXXX-XXXX","domain":"example.com","ip":"1.2.3.4"}'
```

### Validation Logic

1. Verify `X-Secret-Key` header matches the site's stored secret
2. Locate license record by `license_key`
3. Match `domain` against the registered domain hash (SHA-256)
4. Verify `ip` is in the license's allowed IP list
5. Check `expired_date` has not passed

### 🔒 Security

- **AES-256-CBC** encryption for license keys, domains, and IP addresses
- **SHA-256 domain hashing** for fast, collision-resistant domain lookups
- **Secret key authentication** on every API request
- No plaintext sensitive data in the database

### 🗂 Project Structure

```
sharif-license/
├── sharif-license.php      # Plugin bootstrap and activation hooks
├── helper.php              # Jalali ↔ Gregorian date conversion + i18n
├── lang/
│   └── fa.php              # Persian (Farsi) language strings
├── Classes/
│   ├── Database.php        # DB operations, AES encryption/decryption
│   ├── RestApi.php         # POST /api/validate endpoint
│   └── Admin.php           # Admin panel UI (form, table, modal, AJAX)
└── assets/
    └── admin.css           # Admin panel styling
```

### 🗄 Database Schema

**`wp_licenses`**

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary key |
| name | TEXT | License label (plaintext) |
| license_key | TEXT | License key (AES-256-CBC encrypted) |
| domain | TEXT | Domain (AES-256-CBC encrypted) |
| domain_hash | VARCHAR(64) | SHA-256 hash for unique lookups |
| expired_date | DATE | Expiry date (stored as Gregorian) |
| created_at | DATETIME | Creation timestamp |

**`wp_license_ips`**

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary key |
| license_id | INT | Foreign key → wp_licenses.id |
| ip | TEXT | IP address (AES-256-CBC encrypted) |

---

## 🇮🇷 فارسی

**SharifLicense** یک **پلاگین رایگان و متن‌باز وردپرس** برای **مدیریت و اعتبارسنجی لایسنس** است. اگر پلاگین، قالب وردپرس، اپلیکیشن دسکتاپ، نرم‌افزار تحت وب یا هر محصول دیجیتال دیگری می‌فروشید، این پلاگین یک **API امن** در اختیار شما قرار می‌دهد تا لایسنس‌ها را بر اساس **کلید، دامنه، IP و تاریخ انقضا** اعتبارسنجی کنید. نمایندگان شما می‌توانند از هر نرم‌افزار فروش یا صورت‌حساب‌دهی که می‌خواهند استفاده کنند؛ SharifLicense فقط لایسنس را از سمت شما تأیید می‌کند.

### چرا SharifLicense؟

- **سلف‌هاستد** — داده‌های لایسنس روی سرور خودتان می‌ماند
- **رمزنگاری AES-256-CBC** — تمام اطلاعات حساس رمزگذاری می‌شود
- **REST API** — قابل اتصال به هر زبان برنامه‌نویسی
- **قفل دامنه و IP** — جلوگیری از اشتراک‌گذاری لایسنس
- **پشتیبانی کامل از تقویم شمسی** — انتخاب تاریخ به صورت جلالی
- **بدون هزینه ماهیانه** — یک‌بار نصب، استفاده دائمی

### ✨ امکانات

| امکان | توضیح |
|-------|-------|
| مدیریت لایسنس | ایجاد، ویرایش و حذف لایسنس از پنل مدیریت وردپرس |
| قفل دامنه | هر لایسنس به یک دامنه منحصربه‌فرد متصل است |
| لیست سفید IP | امکان افزودن چندین IP به هر لایسنس |
| تاریخ انقضا | تنظیم تاریخ انقضا با تقویم شمسی و میلادی |
| ذخیره‌سازی امن | رمزنگاری AES-256-CBC برای تمام داده‌های حساس |
| REST API | یک endpoint برای اعتبارسنجی آنی لایسنس |
| احراز هویت | محافظت endpoint با کلید مخفی اختصاصی هر سایت |
| همه‌منظوره | قابل استفاده برای هر نوع نرم‌افزار، اپلیکیشن، پلاگین یا سرویسی که نمایندگانتان می‌فروشند |

### 📦 نصب

1. این مخزن را دانلود یا clone کنید.
2. پوشه `sharif-license` را در مسیر `wp-content/plugins/` قرار دهید.
3. از پیشخوان وردپرس به بخش **افزونه‌ها** بروید و **SharifLicense** را فعال کنید.
4. جداول دیتابیس و کلیدهای رمزنگاری به‌صورت خودکار ساخته می‌شوند.
5. اگر endpoint با خطای 404 مواجه شد، به **تنظیمات → پیوندهای یکتا** رفته و یک‌بار **ذخیره** را بزنید.

> بعد از به‌روزرسانی ساختار دیتابیس، افزونه را یک‌بار غیرفعال و مجدداً فعال کنید.

### 🔌 API اعتبارسنجی

```
POST /api/validate
```

**هدرها:**
```
Content-Type: application/json
X-Secret-Key: <کلید_مخفی_شما>
```

**بدنه درخواست (JSON):**
```json
{
  "license_key": "XXXX-XXXX-XXXX-XXXX",
  "domain": "example.com",
  "ip": "1.2.3.4"
}
```

**نمونه پاسخ‌ها:**
```json
{ "valid": true,  "message": "" }
{ "valid": false, "message": "لایسنس منقضی شده است" }
{ "valid": false, "message": "لایسنس نامعتبر است" }
{ "valid": false, "message": "دسترسی غیرمجاز" }
```

**نمونه با cURL:**
```bash
curl -X POST https://yoursite.com/api/validate \
  -H "Content-Type: application/json" \
  -H "X-Secret-Key: YOUR_SECRET" \
  -d '{"license_key":"XXXX-XXXX-XXXX","domain":"example.com","ip":"1.2.3.4"}'
```

### منطق اعتبارسنجی

1. بررسی هدر `X-Secret-Key`
2. پیدا کردن لایسنس با `license_key`
3. تطابق `domain` با دامنه ثبت‌شده (SHA-256 hash)
4. بررسی وجود `ip` در لیست مجاز
5. بررسی `expired_date` و اطمینان از عدم انقضا

### 🔒 امنیت

- رمزنگاری **AES-256-CBC** برای کلید لایسنس، دامنه و IP
- **هش SHA-256 دامنه** برای جستجوی سریع و مقاوم در برابر تصادم
- **احراز هویت با کلید مخفی** در هر درخواست API
- هیچ داده حساسی به صورت متن ساده در دیتابیس ذخیره نمی‌شود

---

## 🤝 Contributing | مشارکت

Pull requests are welcome. For major changes, please open an issue first.

مشارکت در توسعه را می‌پذیریم. برای تغییرات بزرگ، ابتدا یک issue باز کنید.

---

## 📄 License | مجوز

[MIT](LICENSE) — Free to use, modify, and distribute.

رایگان برای استفاده، تغییر و توزیع.

---

**Keywords:** WordPress license management plugin, license key validation, WordPress plugin license system, self-hosted license server, license manager for any software, پلاگین مدیریت لایسنس وردپرس, سیستم لایسنس وردپرس, اعتبارسنجی لایسنس, مدیریت کلید لایسنس, پلاگین لایسنس فارسی, سیستم لایسنس برای نرم‌افزار, license manager WordPress, universal software license manager
