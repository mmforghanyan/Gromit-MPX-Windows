# راهنمای نهایی ساخت مخزن و انتشار در GitHub

این بسته برای اضافه‌کردن نسخه Windows Eraser Only به یک Fork واقعی از مخزن اصلی آماده شده است.

## بخش A — ایجاد Fork

1. وارد حساب GitHub خود شوید.
2. صفحه <https://github.com/bk138/gromit-mpx> را باز کنید.
3. بالای صفحه روی **Fork** کلیک کنید.
4. در بخش Owner حساب خود را انتخاب کنید.
5. نام مخزن را `gromit-mpx` بگذارید (یا نام دلخواهی انتخاب کنید).
6. روی **Create fork** کلیک کنید.

برای حفظ رابطه Fork با مخزن اصلی، از دکمه Fork استفاده کنید؛ یک مخزن خالی جدید نسازید.

راهنمای رسمی: <https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo>

## بخش B — اضافه‌کردن پوشه Windows از طریق وب‌سایت

1. وارد Fork خود شوید.
2. مطمئن شوید روی شاخه پیش‌فرض مخزن هستید (`main` یا `master`).
3. روی **Add file → Upload files** کلیک کنید.
4. از این بسته، پوشه `windows` را استخراج کنید.
5. تمام محتویات پوشه `windows` را با حفظ ساختار پوشه‌ها در صفحه Upload files بکشید و رها کنید. خود پوشه باید در ریشه مخزن با نام `windows` ایجاد شود.
6. پیام Commit را وارد کنید:

   `Add native Windows port (Eraser Only) and bilingual documentation`

7. اگر GitHub اجازه Commit مستقیم به شاخه پیش‌فرض می‌دهد، Commit کنید. در غیر این صورت شاخه جدید بسازید و Pull Request را به Fork خودتان Merge کنید.

محدودیت آپلود از مرورگر: هر فایل حداکثر 25 MiB و حداکثر 100 فایل در هر بار آپلود. راهنمای رسمی: <https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository>

## بخش C — معرفی نسخه ویندوز در README اصلی

1. در ریشه مخزن، فایل اصلی `README.md` را باز کنید.
2. روی آیکن مداد (Edit) کلیک کنید.
3. متن فایل `ROOT-README-ADD-ON.md` از این بسته را به انتهای README اصلی اضافه کنید.
4. کل README اصلی لینوکس را جایگزین یا حذف نکنید.
5. تغییر را با پیام زیر Commit کنید:

   `Document unofficial Windows port in root README`

6. فایل `README_FA.md` ریشه این بسته را نیز در ریشه مخزن بارگذاری کنید.

## بخش D — بررسی ساختار نهایی

ساختار باید شبیه این باشد:

```text
gromit-mpx/
├── .github/
├── data/
├── src/
├── test/
├── AUTHORS
├── COPYING
├── README.md
├── README_FA.md
└── windows/
    ├── Core/
    ├── data/
    ├── App.xaml
    ├── App.xaml.cs
    ├── Program.cs
    ├── OverlayWindow.cs
    ├── GromitMPX.Windows.csproj
    ├── build-windows.bat
    ├── run-windows.bat
    ├── README.md
    ├── README_FA.md
    ├── SHORTCUTS.md
    ├── FEATURE-PARITY.md
    ├── CHANGELOG-WINDOWS.md
    ├── BUILD-VALIDATION.md
    ├── PORTING-NOTES.md
    ├── NOTICE.md
    └── LICENSE
```

فایل‌ها و پوشه‌های اصلی لینوکس را حذف نکنید. فایل `COPYING` و `AUTHORS` ریشه باید حفظ شوند.

## بخش E — تنظیمات About مخزن

**Repository description:**

`A fork of Gromit-MPX with an unofficial native Windows port (C#/.NET 8), alongside the original Linux implementation.`

**Topics:**

`gromit-mpx`, `windows`, `desktop-annotation`, `screen-annotation`, `dotnet`, `csharp`, `wpf`, `open-source`, `gpl-2-0`

## بخش F — Build و Release (فقط پس از تست)

1. روی Windows 10/11 x64، .NET 8 SDK نصب کنید.
2. وارد پوشه `windows` شوید و `build-windows.bat` را اجرا کنید.
3. مطمئن شوید Build موفق است.
4. ابزارهای رسم، پاک‌کن زنده، میانبرها، CFG، Tray و رفتار کلیک/Hover را آزمایش کنید.
5. کل پوشه زیر را ZIP کنید؛ فقط EXE را فشرده نکنید:

   `windows\bin\Release\net8.0-windows\win-x64\publish\`

6. نام ZIP پیشنهادی:

   `Gromit-MPX-Windows-1.9.0-win-x64.zip`

7. در GitHub وارد **Releases → Draft a new release** شوید.
8. Tag پیشنهادی: `windows-v1.9.0` (از `v1.9.0` استفاده نکنید تا با نسخه upstream اشتباه نشود).
9. Release title:

   `Gromit-MPX for Windows 1.9.0 — Eraser Only`

10. متن `RELEASE-NOTES-EN.md` یا `RELEASE-NOTES-FA.md` را در توضیحات Release قرار دهید.
11. ZIP خروجی `publish` را به عنوان Release asset بارگذاری کنید.
12. Release را منتشر کنید.

**مهم:** بسته سورس حاضر EXE از پیش کامپایل‌شده ندارد. کاربر قبلاً Buildfix 4 را روی سیستم خود با موفقیت کامپایل و آزمایش کرده است، اما سورس دقیق Eraser Only باید جداگانه Build و تست شود. تا پیش از آن، Release باینری را با عنوان Tested منتشر نکنید.

## بخش G — Commitهای پیشنهادی

برای افزودن سورس:

`Add native Windows port (Eraser Only)`

برای مستندات:

`Add bilingual Windows documentation and shortcuts`

برای Release notes:

`Document Windows v1.9.0 release`

## بخش H — مواردی که نباید انجام دهید

- سورس اصلی Linux را با فایل‌های Windows جایگزین نکنید.
- فایل `COPYING` و `AUTHORS` اصلی را حذف نکنید.
- پنل تنظیمات گرافیکی حذف‌شده را در مستندات به‌عنوان قابلیت موجود معرفی نکنید.
- فایل EXE کامپایل‌نشده یا تست‌نشده را به‌عنوان Release آماده معرفی نکنید.
- نگاشت چنداشاره‌گری XInput2، فشار قلم یا پاک‌کن پشت قلم را به‌عنوان قابلیت پشتیبانی‌شده اعلام نکنید.
