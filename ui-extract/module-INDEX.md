# ایندکس قلمرو صفحه‌های ماژول انباریار — UX3

استخراج UI صفحه‌های ماژول (به‌جز داشبورد و به‌جز تنظیمات) از شاخه `p1/installer`، سرشاخه `07fd7fed`، کلون فقط‌خواندنی `~/workspace/anbaryar/work/clone-head/htdocs/anbaryar/`. قالب هر بسته عین بسته پایلوت داشبورد (`~/workspace/your_files/ui-pilot-dashboard/`): `page.html` + `section.css` + `SPEC.md` ‏(+ `screenshots/` اگر اسکرین‌شات تور ۲ دسامبر ۲۰۲۶ موجود باشد).

## فهرست بخش‌ها و وضعیت

| # | پوشه بسته | بخش | فایل‌های سورس (مسیر در ریپو) | وضعیت |
|---|---|---|---|---|
| ۱ | `module-products/` | محصولات — صفحه ماژولی ندارد؛ روی هسته دولیبار سوار است | `htdocs/product/card.php`، `htdocs/product/list.php` (هسته) | کامل — برچسب «هسته دولیبار»؛ بدون اسکرین‌شات |
| ۲ | `module-customers/` | مشتریان — صفحه ماژولی ندارد؛ روی هسته دولیبار سوار است | `htdocs/societe/card.php`، `htdocs/societe/list.php` (هسته) | کامل — برچسب «هسته دولیبار»؛ بدون اسکرین‌شات |
| ۳ | `module-orders-invoices/` | سفارش‌ها و فاکتورها — فاکتور مرحله‌ای ماژول + اسناد هسته | `htdocs/anbaryar/partialinvoice.php` + `htdocs/commande/card.php`، `htdocs/compta/facture/card.php` (هسته) | کامل؛ بدون اسکرین‌شات |
| ۴ | `module-stock/` | انبار و گردش موجودی | `stock/history.php`، `stock/low-stock.php`، `stock/count.php`، `stock/transfer.php`، `stock/labels.php`، `stock/backorder.php` | کامل؛ اسکرین‌شات ۳ از ۶ صفحه |
| ۵ | `module-credit/` | اعتبار و چک | `credit/new-invoice.php`، `credit/balance.php`، `credit/report.php`، `credit/groups.php`، `credit/requests.php`، `credit/cheques.php`، `credit/cheque_card.php`، `credit/print.php` | کامل؛ اسکرین‌شات ۶ صفحه (cheque_card و print ندارند) |
| ۶ | `module-landedcost/` | هزینه‌رسانی | `landedcost/index.php` | کامل؛ بدون اسکرین‌شات |
| ۷ | `module-reports/` | گزارش‌ها | `reports/index.php`، `reports/expiry.php`، `reports/inventory-value.php`، `reports/best-sellers.php`، `reports/slow-moving.php`، `reports/profit.php`، `reports/marketers.php` | کامل؛ اسکرین‌شات ۶ از ۷ (marketers ندارد) |
| ۸ | `module-club/` | باشگاه مشتریان (عملیاتی) | `admin/customer_club_list.php`، `admin/customer_club_adjust.php` | کامل؛ با اسکرین‌شات هر دو صفحه |
| ۹ | `module-sms-log/` | لاگ پیامک | `admin/sms-log.php` | کامل؛ با اسکرین‌شات |
| ۱۰ | `module-abandoned-carts/` | سبدهای رهاشده (عملیاتی) | `admin/abandoned_carts.php`، `admin/_abandoned_cart_view.php` | کامل؛ با اسکرین‌شات |
| ۱۱ | `module-wizard/` | ویزارد نصب/راه‌اندازی | `wizard/index.php`، `wizard/install-service.php` | کامل؛ بدون اسکرین‌شات |
| ۱۲ | `module-admin/` | صفحه‌های ادمین و منوها | `admin/roles.php`، `admin/health.php`، `admin/backup.php`، `admin/update.php`، `admin/changelog.php`، `core/modules/modAnbaryar.class.php` (ساختار منو)؛ `admin/samples.php` نقطه دانلود است و صفحه دیداری ندارد | کامل؛ اسکرین‌شات هر ۵ صفحه + جدول کامل ۲۹ آیتم منو |
| ۱۳ | `module-otp/` | OTP | `otp/index.php` | کامل؛ بدون اسکرین‌شات |
| ۱۴ | `module-demo/` | دمو | `demo/index.php` (دیداری)؛ `demo/reset.php` و `demo/check-expiry.php` اکشن‌اند و صفحه ندارند | کامل؛ بدون اسکرین‌شات |
| ۱۵ | `module-pwa/` | PWA | `pwa/offline.html` + `js/anbaryar-pwa.js` (ثبت سرویس‌ورکر و بنر نصب) | کامل؛ بدون اسکرین‌شات |

## یافت نشد (روی این سرشاخه وجود ندارد)

- **دفترکل باشگاه** (`admin/customer_club_ledger.php`): در سرشاخه `07fd7fed` نیست؛ فقط در درخت محلی خط آنتی‌گراویتی (کارت TRIAGE-FIX-8، پوش‌نشده) وجود دارد — پس بسته‌ای برایش ساخته نمی‌شود.
- **صفحه محصول/مشتری اختصاصی ماژول**: وجود ندارد؛ هر دو روی کارت/فهرست هسته دولیبار سوارند (بسته‌های ۱ و ۲ با برچسب «هسته دولیبار»).
- **صفحه دیداری برای `admin/samples.php`**: نقطه دانلود CSV است، صفحه ندارد (در بسته module-admin ثبت شده).

## جمع‌بندی قلمرو (۳ دسامبر ۲۰۲۶)

- **۱۵ از ۱۵ بسته کامل شد** — هرکدام `page.html` + `section.css` + `SPEC.md`؛ مجموع page.htmlها ‏۲۸۷٬۹۲۰ بایت، section.cssها ‏۳۰۳٬۶۳۶ بایت، SPECها ‏۲۵۶٬۶۵۹ بایت (جمع واقعی از روی فایل‌ها). توازن تگ‌های HTML و آکولادهای CSS همه بسته‌ها چک شد.
- **اسکرین‌شات:** ۲۴ فایل از تور ۲ دسامبر ۲۰۲۶ در ۷ بسته نشسته است (انبار ۳، اعتبار ۶، گزارش‌ها ۶، باشگاه ۲، لاگ پیامک ۱، سبدها ۱، ادمین ۵). ۸ بسته اسکرین‌شات ندارند (محصولات، مشتریان، سفارش‌ها/فاکتورها، هزینه‌رسانی، ویزارد، OTP، دمو، PWA) و در SPEC هرکدام صریح ثبت شده؛ نمای دارک/موبایل/پرداده هیچ صفحه‌ای موجود نیست — گرفتنشان نیازمند هاست تست زنده است.
- **یافت نشد:** دفترکل باشگاه روی این سرشاخه نیست (فقط درخت محلی TRIAGE-FIX-8)؛ صفحه اختصاصی ماژول برای محصول و مشتری وجود ندارد (هر دو هسته دولیبارند و با برچسب جدا شدند)؛ `admin/samples.php` و اکشن‌های دمو صفحه دیداری ندارند.
- **ناهماهنگی‌های سورس که عیناً استخراج و در SPECها پرچم شدند (دست نخوردند):** پالت دارک ویزارد پالت خود ویکسی است نه یزدینا؛ کلاس `.anbaryar-stock-card` (جعبه مانده ارسال کارت سفارش و صفحه backorder) در هیچ CSS پروژه قاعده ندارد؛ `stock/count.php` بدون `llxFooter()` تمام می‌شود؛ بنر موفقیت transfer کلاس تعریف‌نشده دارد؛ در هزینه‌رسانی تاریخ میلادی خام و اعداد لاتین بدون جلالی/فارسی‌سازی چاپ می‌شوند؛ فهرست باشگاه صفحه‌بندی نمایشی ندارد و امتیازها با ارقام لاتین چاپ می‌شوند؛ جدول‌های marketers و sms-log ‏`data-label` ندارند (در موبایل کارت نمی‌شوند).
- مرز قلمرو رعایت شد: داشبورد و همه صفحه‌های تنظیمات (UX2) دست نخوردند؛ پوشه bazarin دست نخورد؛ هیچ فایل سورسی ویرایش نشد و هیچ پوشی انجام نشد.
