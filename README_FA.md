# Gromit-MPX — فورک با پورت ویندوز

این مخزن یک Fork از پروژه اصلی [Gromit-MPX](https://github.com/bk138/gromit-mpx) است. سورس اصلی لینوکس در ریشه مخزن حفظ می‌شود و پورت بومی ویندوز در پوشه [`windows/`](windows/) قرار دارد.

## راهنمای نسخه ویندوز

- [راهنمای فارسی نصب و استفاده](windows/README_FA.md)
- [راهنمای انگلیسی](windows/README.md)
- [تمام میانبرهای صفحه‌کلید، ماوس و System Tray](windows/SHORTCUTS.md)
- [مقایسه قابلیت‌ها و محدودیت‌ها](windows/FEATURE-PARITY.md)
- [تاریخچه تغییرات](windows/CHANGELOG-WINDOWS.md)
- [وضعیت Build و آزمایش](windows/BUILD-VALIDATION.md)

## دریافت نسخه آماده

پس از انتشار نسخه آزمایش‌شده، فایل ZIP ویندوز x64 را از بخش Releases دریافت کنید. تمام محتویات ZIP را استخراج کرده و `Gromit-MPX.exe` را اجرا کنید. فایل اجرایی مستقل باید همراه کل پوشه `publish` توزیع شود.

## ساخت از سورس

در ویندوز 10/11 نسخه x64، .NET 8 SDK را نصب کرده و فایل `windows/build-windows.bat` را اجرا کنید.

## مجوز و انتساب

این پروژه یک پورت غیررسمی است. اعلان‌های نویسندگان و مجوز نسخه اصلی باید حفظ شوند. فایل‌های `AUTHORS` و `COPYING` در ریشه مخزن را حذف یا جایگزین نکنید. توضیحات بیشتر در [`windows/NOTICE.md`](windows/NOTICE.md) آمده است.
