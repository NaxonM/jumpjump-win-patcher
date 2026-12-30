[English](README.md) · **فارسی**

# پچر ویندوز JumpJump VPN (BYOI)

ابزار مستقل و **BYOI (همراه با نصاب رسمی کاربر)** برای **JumpJump VPN ویندوز 3.5.2**. هیچ فایل اختصاصی، نصاب مادشده یا ابزار خارجی (`innounp.exe` / `7z.exe`) در این مخزن منتشر نمی‌شود؛ شما فایل رسمی `jumpsetup-3.5.2.exe` را به‌صورت محلی به پچر می‌دهید و نسخه‌ی پرتابل روی سیستم خودتان ساخته می‌شود.

[تلگرام `@naxworks`](https://t.me/naxworks) · [آخرین نسخه](https://github.com/NaxonM/jumpjump-win-patcher/releases/latest) · [نسخه اندروید (Morphe)](https://github.com/NaxonM/morphe-jumpjump-patches)

> **نکته‌ی انتشار و امنیت:** برای جلوگیری از مسدودسازی سریع و کپی‌کاری خودکار، این مخزن عمومی فقط شامل **فایل‌های باینری ریلیز** (`jj-win-patcher.exe` + `SHA256SUMS.txt`) است. پیش از اجرا حتماً هش `SHA-256` فایل را با `SHA256SUMS.txt` تطبیق دهید. به دلیل مبهم‌سازی باینری Go، برخی آنتی‌ویروس‌ها ممکن است هشدار کاذب (False Positive) نشان دهند.

## نسخه‌ی رسمی پشتیبانی‌شده و تست‌شده
- لینک صفحه‌ی رسمی دانلود ویندوز: **[JumpJump VPN ویندوز (`jumpjump.io`)](https://jumpjump.io/#/home/index)**
- **فقط روی نسخه‌ی ویندوز `3.5.2` (`jumpsetup-3.5.2.exe`، حجم `75,297,782` بایت)** با هش‌های دقیق زیر تست شده است:
  - `MD5`: `eda77074fe062be62b8bfb59d9d7f730`
  - `SHA-1`: `841d1a11c4460f7d6b7d69c6add5cfdbb02f06cb`
  - `SHA-256`: `f02e82f61a2afcb5b8807dee323afca6463801d746fdcc6acc8463549bfc0ac2`
- **تذکر مهم:** سایت رسمی در حال حاضر هش متفاوتی نمایش می‌دهد (`MD5: 483f7fa7ea8227ab7c2a11a063e5dc64`، `SHA-1: 33fc5cfd3900ed7a872d947425780499846aaddc`، `SHA-256: 91d81f713fb485e7ac671a83128901410d0a7b3102682fcc1b73ef778e6089e5`). **این پچر فقط روی نسخه‌ی `3.5.2` با هش‌های فایل تست‌شده در بالا آزمایش شده است**؛ روی بیلدهای دیگر ممکن است آفست‌های `data\app.so` متفاوت باشد (یا نیاز به `-no-ui-clean` باشد).

## شروع سریع
1. فایل‌های `jj-win-patcher.exe` و `SHA256SUMS.txt` را از [Releases](https://github.com/NaxonM/jumpjump-win-patcher/releases/latest) دانلود کنید.
2. هش فایل را در PowerShell بررسی کنید:
   ```powershell
   Get-FileHash -Algorithm SHA256 .\jj-win-patcher.exe
   Get-Content .\SHA256SUMS.txt
   ```
3. یکی از روش‌های زیر را اجرا کنید:
   - **دابل‌کلیک** روی `jj-win-patcher.exe` برای باز شدن ویزارد تعاملی (نصاب را کنار خودش یا در `Downloads` پیدا می‌کند و خروجی `JumpJumpVPN-Mod` را همان‌جا می‌سازد).
   - **Drag & Drop** فایل `jumpsetup-3.5.2.exe` روی `jj-win-patcher.exe` برای ساخت فوری نسخه‌ی پرتابل.
   - یا استفاده از فلگ‌ها:
     ```powershell
     .\jj-win-patcher.exe -setup "C:\path\to\jumpsetup-3.5.2.exe" -out "C:\Apps\JumpJumpVPN-Mod" -geo-pack iran -routing auto
     .\jj-win-patcher.exe -install-dir "C:\Program Files\JumpJumpVPN" -geo-pack stock
     .\jj-win-patcher.exe -install-dir "C:\Program Files\JumpJumpVPN" -restore
     ```

## امکانات
- استخراج‌کننده‌ی داخلی Inno Setup `6.4.3` (بدون اجرا کردن نصاب، با تأیید `SHA-256` تمام ۳۷۷ فایل).
- حذف تایمر ۹۰ دقیقه، تبلیغات، تله‌متری، اطلاعیه‌ها و لاگ‌های دیسک.
- **۴۲ پروفایل واقعی اندرویدی** از برندهای مختلف (ثابت، تصادفی یا انتخاب دستی).
- مسیریابی پویا چندکشوری (`auto`، `bypass_countries`، `global`) با پک‌های اختیاری `stock`، `iran`، `russia` و `china`.
- تنظیم DNS سفارشی (`94.140.14.14` / `1.1.1.1`) و عبور مستقیم LAN.
- رابط Settings تمیز، پیل شناور `MOD` فقط در Home، عنوان پنجره برندشده، مودال خوش‌آمدگویی یک‌باره و تنظیم‌کننده‌ی وب محلی `/mod`.
- بازگردانی کامل فایل‌های اصلی با `-restore`.

---

پروژه‌ی مستقل جامعه‌محور از **NaxonM**.
[تلگرام `@naxworks`](https://t.me/naxworks) · [نسخه اندروید (Morphe)](https://github.com/NaxonM/morphe-jumpjump-patches) · [نسخه‌ها (Releases)](https://github.com/NaxonM/jumpjump-win-patcher/releases)
