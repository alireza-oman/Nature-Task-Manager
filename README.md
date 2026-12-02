<div align="center">

# Nature Task Manager

**A responsive web application for organizing daily tasks, tracking completion progress, filtering priorities, and exporting task lists to CSV.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.1-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=flat-square)](https://www.sqlalchemy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-2d6a4f?style=flat-square)](LICENSE)

**Language:** [English](#overview) | [فارسی](#سیستم-مدیریت-وظایف-nature-task-manager)

</div>

---

## Overview

A responsive web application for managing personal tasks, tracking daily completion progress, organizing priorities and categories, and exporting task data to CSV. Built with Python, Flask, Flask-SQLAlchemy, and SQLite (with PostgreSQL support).

## Screenshots

### Dashboard (Light Mode)

![Dashboard Light Mode](docs/screenshots/dashboard-light.png)

### Dashboard (Dark Mode)

![Dashboard Dark Mode](docs/screenshots/dashboard-dark.png)

### Quick Edit Modal

![Quick Edit Modal](docs/screenshots/quick-edit.png)

## Features

### Task Management
- Add, edit, complete, and delete tasks with title, description, category, priority, and optional due date
- Quick inline editing modal for rapid updates to task title, category, and priority (with direct access to Full Edit)
- Pin high-priority tasks to keep them anchored at the top of the list
- Color-coded visual due date indicators for overdue (red), due today (blue), and urgent/tomorrow (orange) tasks
- One-click CSV export of user tasks (`my_nature_tasks.csv`)

### Search, Filtering & Progress Tracking
- Combined server-side search by task title alongside status (`All`, `Active`, `Completed`, `High Priority`) and category (`Personal`, `Work`, `Study`, `Shopping`, `Fitness`) filters without losing active query parameters
- Multi-mode sorting by pinned status, due date, or priority level
- Real-time daily completion progress bar and percentage indicator
- Persistent Light and Dark theme toggle stored in browser `localStorage`

### Authentication & Account
- User registration, login, logout, and persistent "Remember me" session support
- User-specific task isolation ensuring each account manages its own data independently

## Security

- **CSRF Protection:** All state-changing forms and actions (including task updates, deletions, and logout) are protected using `Flask-WTF` (`CSRFProtect`) and restricted to `POST` requests.
- **Password Security:** Passwords are hashed using Werkzeug's `pbkdf2:sha256` hashing utility and never stored in plain text.
- **Data Isolation:** All database queries and task modifications are strictly scoped to the authenticated user's session ID.
- **XSS & CSV Protection:** Client-side modal data is passed safely via `data-task-*` attributes instead of inline JS interpolation, and exported CSV cells are sanitized against formula injection.
- **Session Hardening:** Cookies enforce `HttpOnly`, `SameSite=Lax`, and `Secure` (in production), with environment-based `SECRET_KEY` configuration.

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python, Flask, Flask-SQLAlchemy, Flask-WTF, Werkzeug |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript, Jinja2 |
| **Database** | SQLite (default), PostgreSQL (`psycopg2`) |

## Project Structure

```text
Nature-Task-Manager/
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── docs/
│   └── screenshots/
│       ├── dashboard-light.png
│       ├── dashboard-dark.png
│       └── quick-edit.png
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
└── templates/
    ├── add_task.html
    ├── base.html
    ├── edit_task.html
    ├── home.html
    ├── login.html
    └── register.html
```

## Getting Started

### 1. Clone the repository

```bash
git clone [https://github.com/alireza-oman/Nature-Task-Manager.git](https://github.com/alireza-oman/Nature-Task-Manager.git)
cd Nature-Task-Manager
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
```

**Windows:**

```powershell
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Copy `.env.example` to `.env` and set your environment variables (recommended for production):

```env
SECRET_KEY=change-this-to-a-random-secret-key
DATABASE_URL=sqlite:///to_do_database.db
FLASK_DEBUG=false
SESSION_COOKIE_SECURE=false
```

*(To use PostgreSQL, set `DATABASE_URL=postgresql://username:password@host:5432/database_name`.)*

### 5. Run the application

```bash
python app.py
```

The application will be available at `http://127.0.0.1:5000`. The SQLite database is created automatically on first run.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## سیستم مدیریت وظایف (Nature Task Manager)

یک اپلیکیشن وب واکنش‌گرا برای مدیریت کارهای روزانه، پیگیری درصد پیشرفت، سازمان‌دهی اولویت‌ها و دسته‌بندی‌ها و خروجی گرفتن از داده‌ها در قالب CSV. این پروژه با Python، Flask، Flask-SQLAlchemy و SQLite (با پشتیبانی از PostgreSQL) توسعه داده شده است.

> تصاویر رابط کاربری در بخش [Screenshots](#screenshots) قابل مشاهده است.

### امکانات

#### مدیریت وظایف
- افزودن، ویرایش، تکمیل و حذف تسک‌ها همراه با عنوان، توضیحات، دسته‌بندی، اولویت و تاریخ سررسید اختیاری
- مودال ویرایش سریع (Quick Edit) برای به‌روزرسانی فوری عنوان، دسته‌بندی و اولویت (همراه با دسترسی مستقیم به صفحه ویرایش کامل)
- پین کردن تسک‌های مهم برای نگه داشتن آن‌ها در بالای فهرست
- نمایشگرهای رنگی وضعیت سررسید برای تسک‌های تاریخ‌گذشته (قرمز)، امروز (آبی) و فوری/فردا (نارنجی)
- خروجی گرفتن از لیست تسک‌های کاربر در قالب فایل CSV با یک کلیک (`my_nature_tasks.csv`)

#### جستجو، فیلتر و پیگیری پیشرفت
- جستجوی ترکیبی سمت سرور بر اساس عنوان همراه با فیلتر وضعیت (`All`، `Active`، `Completed`، `High Priority`) و دسته‌بندی (`Personal`، `Work`، `Study`، `Shopping`، `Fitness`) بدون از دست رفتن پارامترهای جستجو
- مرتب‌سازی چندحالته بر اساس وضعیت پین، تاریخ سررسید یا اولویت
- نوار پیشرفت روزانه همراه با نمایش درصد لحظه‌ای تکمیل کارها
- پشتیبانی از تم روشن و تاریک (Light / Dark Mode) با ذخیره‌سازی انتخاب کاربر در `localStorage` مرورگر

#### احراز هویت و حساب کاربری
- ثبت‌نام، ورود، خروج و پشتیبانی از نشست ماندگار (`Remember me`)
- جداسازی کامل اطلاعات کاربران به‌طوری که هر کاربر صرفاً به وظایف خود دسترسی دارد

### امنیت

- **محافظت در برابر CSRF:** تمام فرم‌ها و عملیات تغییر داده (شامل ویرایش، حذف تسک و خروج از حساب) با `Flask-WTF` (`CSRFProtect`) محافظت شده و به درخواست‌های `POST` محدود شده‌اند.
- **امنیت رمز عبور:** رمزهای عبور با الگوریتم `pbkdf2:sha256` ابزار Werkzeug هش می‌شوند و به‌صورت متن ساده ذخیره نمی‌شوند.
- **ایزوله‌سازی داده‌های کاربران:** تمام کوئری‌ها و عملیات ویرایش/حذف صرفاً روی داده‌های متعلق به شناسه کاربر احراز هویت‌شده انجام می‌شود.
- **محافظت در برابر XSS و CSV Injection:** انتقال داده‌ها به مودال ویرایش سریع به‌جای تزریق مستقیم در جاوااسکریپت از طریق صفت‌های `data-task-*` انجام می‌شود و سلول‌های خروجی CSV در برابر تزریق فرمول پاک‌سازی می‌شوند.
- **ایمن‌سازی نشست‌ها:** کوکی‌های Session دارای تنظیمات `HttpOnly`، `SameSite=Lax` و `Secure` (در محیط Production) هستند و `SECRET_KEY` از طریق متغیرهای محیطی مدیریت می‌شود.

### تکنولوژی‌های استفاده‌شده

| بخش | تکنولوژی‌ها |
| :--- | :--- |
| **Backend** | Python, Flask, Flask-SQLAlchemy, Flask-WTF, Werkzeug |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript, Jinja2 |
| **Database** | SQLite (پیش‌فرض), PostgreSQL (`psycopg2`) |

### نصب و راه‌اندازی

#### ۱. دریافت پروژه

```bash
git clone [https://github.com/alireza-oman/Nature-Task-Manager.git](https://github.com/alireza-oman/Nature-Task-Manager.git)
cd Nature-Task-Manager
```

#### ۲. ساخت و فعال‌سازی محیط مجازی

```bash
python -m venv venv
```

**Windows:**

```powershell
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

#### ۳. نصب وابستگی‌ها

```bash
pip install -r requirements.txt
```

#### ۴. تنظیم متغیرهای محیطی

بر اساس فایل `.env.example` فایل `.env` را بسازید و متغیرهای محیطی را تنظیم کنید (برای محیط Production ضروری است):

```env
SECRET_KEY=change-this-to-a-random-secret-key
DATABASE_URL=sqlite:///to_do_database.db
FLASK_DEBUG=false
SESSION_COOKIE_SECURE=false
```

#### ۵. اجرای برنامه

```bash
python app.py
```

برنامه روی آدرس `http://127.0.0.1:5000` در دسترس خواهد بود و دیتابیس SQLite در اولین اجرا به‌صورت خودکار ساخته می‌شود.

### لایسنس

این پروژه تحت لایسنس MIT منتشر شده است. برای جزئیات بیشتر فایل [LICENSE](LICENSE) را ببینید.