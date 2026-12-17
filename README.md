## Quick Start
Open cmd then type these commands:
```cmd
git clone https://github.com/eforiea/highschool-DB.git
```

Go to SQLite directory
```cmd
cd highschool-DB\SQLite
```

Open .db file with sqlite3
```cmd
sqlite3 highschool.db
```

##
SQLite version 3.55.0

![tables](tables.png)

# **۱. راهنمای نام‌گذاری جداول**

| نام جدول      | نام کامل انگلیسی       | معنی فارسی                 |
| ------------- | ---------------------- | -------------------------- |
| `std`         | Student                | دانش‌آموز                  |
| `teacher`     | Teacher                | دبیر                       |
| `guardian`    | Guardian               | ولی دانش‌آموز              |
| `class`       | School Class           | کلاس اصلی                  |
| `subject`     | Subject                | درس                        |
| `enroll`      | Enrollment             | ثبت‌نام دانش‌آموز در کلاس  |
| `clsOffering` | Class Offering         | ارائه درس در کلاس          |
| `grade`       | Grade                  | نمرات                      |
| `atten`       | Attendance             | حضور و غیاب                |
| `eclass`      | Extra Class            | کلاس فوق‌برنامه یا تقویتی  |
| `eEnroll`     | Extra Class Enrollment | ثبت‌نام در کلاس فوق‌برنامه |

# **۲. راهنمای نام‌گذاری صفات (Attributes)**

| نام صفت   | مفهوم کامل      | معنی فارسی              |
| --------- | --------------- | ----------------------- |
| `std#`    | Student ID      | شناسه دانش‌آموز         |
| `t#`      | Teacher ID      | شناسه دبیر              |
| `grd#`    | Guardian ID     | شناسه ولی               |
| `cls#`    | Class ID        | شناسه کلاس اصلی         |
| `sub#`    | Subject ID      | شناسه درس               |
| `gr#`     | Grade ID        | شناسه رکورد نمره        |
| `atten#`  | Attendance ID   | شناسه رکورد حضور و غیاب |
| `ecls#`   | Extra Class ID  | شناسه جزئی کلاس تقویتی  |
| `O#`      | Offering ID     | شناسه ارائه درس         |
| `tname`   | Teacher Name    | نام دبیر                |
| `stname`  | Student Name    | نام دانش‌آموز           |
| `gname`   | Guardian Name   | نام ولی                 |
| `phone#`  | Phone Number    | شماره تماس دبیر         |
| `esp`     | Expertise       | تخصص دبیر               |
| `bday`    | Birth Date      | تاریخ تولد              |
| `gender`  | Gender          | جنسیت                   |
| `addr`    | Address         | آدرس                    |
| `rel`     | Relationship    | نسبت ولی با دانش‌آموز   |
| `clname`  | Class Name      | نام کلاس                |
| `grl`     | Grade Level     | پایه تحصیلی             |
| `acyear`  | Academic Year   | سال تحصیلی              |
| `subname` | Subject Name    | نام درس                 |
| `whour`   | Weekly Hours    | ساعات هفتگی درس         |
| `Atype`   | Assessment Type | نوع ارزیابی             |
| `stat`    | Status          | وضعیت حضور و غیاب       |
| `date`    | Date            | تاریخ                   |
| `title`   | Title           | عنوان کلاس تقویتی       |
| `sch`     | Schedule        | برنامه زمانی            |
| `cap`     | Capacity        | ظرفیت کلاس              |

# **۳. راهنمای کلیدها و علائم**

این قسمت را می‌توانی در کنار نمودار EER قرار بدهی.

## **راهنمای علائم پایگاه داده**

**PK**

**Primary Key**

کلید اصلی؛ شناسه یکتای هر رکورد در جدول.

**FK**

**Foreign Key**

کلید خارجی؛ برای ایجاد ارتباط با جدول دیگر.

**PK, FK**

**Primary & Foreign Key**

ستونی که هم‌زمان کلید اصلی و خارجی است.

**Partial Key**

**کلید جزئی**

شناسه‌ای که فقط در کنار کلید موجودیت مالک، یکتا می‌شود؛ مانند `ecls#`.

**1 : N**

**One to Many**

ارتباط یک‌به‌چند.

**M : N**

**Many to Many**

ارتباط چندبه‌چند.

# **۴. راهنمای ارتباط بین جداول**

این جدول مهم‌ترین بخش برای فهم ساختار پایگاه داده است.

| جدول مبدأ     | جدول مقصد     | ستون ارتباطی    | نوع ارتباط |
| ------------- | ------------- | --------------- | ---------- |
| `guardian`    | `std`         | `grd#`          | 1:N        |
| `std`         | `enroll`      | `std#`          | 1:N        |
| `class`       | `enroll`      | `cls#`          | 1:N        |
| `class`       | `clsOffering` | `cls#`          | 1:N        |
| `subject`     | `clsOffering` | `sub#`          | 1:N        |
| `teacher`     | `clsOffering` | `t#`            | 1:N        |
| `std`         | `grade`       | `std#`          | 1:N        |
| `clsOffering` | `grade`       | `O#`            | 1:N        |
| `std`         | `atten`       | `std#`          | 1:N        |
| `clsOffering` | `atten`       | `O#`            | 1:N        |
| `class`       | `eclass`      | `cls#`          | 1:N        |
| `std`         | `eEnroll`     | `std#`          | 1:N        |
| `eclass`      | `eEnroll`     | `cls#`, `ecls#` | 1:N        |

**دو ارتباط چندبه‌چند مهم:**

- دانش‌آموز و کلاس اصلی از طریق جدول `enroll`.
- دانش‌آموز و کلاس تقویتی از طریق جدول `eEnroll`.

# **۵. نکات مهم درباره موجودیت ضعیف**

در پروژه ما جدول `eclass` یک موجودیت ضعیف است.

- `cls#` کلید خارجی و بخشی از کلید اصلی است.
- `ecls#` کلید جزئی است.
- کلید اصلی مرکب برابر است با:

یعنی مثلاً کلاس تقویتی شماره ۱ در کلاس اصلی شماره ۲، با کلاس تقویتی شماره ۱ در کلاس اصلی شماره ۳ متفاوت است.
