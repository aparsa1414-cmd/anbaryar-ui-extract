# مشخصات ناوبری مدیریت انباریار — SPEC (settings-nav)

## هدف

جزء مشترک همه صفحه‌های مدیریت ماژول: ناوبری تب‌مانند بالای صفحه‌های مدیریت که کاربر را بین صفحه‌های تنظیمات/مدیریت جابه‌جا می‌کند. این بسته خودِ ناوبری را جدا استخراج می‌کند چون در بازطراحی، این جزء در همه صفحه‌های تنظیمات تکرار می‌شود و باید یک بار و یکدست طراحی شود.

## مبدأ در سورس (شاخه p1/installer، سرشاخه 07fd7fed)

| نقش | مسیر در ریپو |
|---|---|
| تابع سازنده ناوبری | `htdocs/anbaryar/admin/_anbaryar_admin.php` — تابع `anbaryar_admin_tabs(string $current)` |
| فایل مشترک صفحه‌های مدیریت | همان `_anbaryar_admin.php` (همچنین: `anbaryar_admin_pill()`، ‏`anbaryar_admin_check_row()`، ‏`anbaryar_admin_jalali_datetime()`، ‏`anbaryar_admin_bytes()`) |
| چاپ سبک توکن‌ها | `anbaryar_theme_print_styles()` از `htdocs/anbaryar/lib/theme.php` — پیش از ناوبری صدا زده می‌شود |
| قاب دور صفحه | `llxHeader()`/`llxFooter()` هسته دولیبار + پوسته `css/anbaryar-shell.css` (عین بسته پایلوت داشبورد) |

نکته مهم برای بازنویس: «صفحه تنظیمات اصلی» واحدی در این ماژول وجود ندارد؛ تنظیمات مجموعه‌ای از صفحه‌های جدا در پوشه `admin/` است که با همین ناوبری به هم وصل می‌شوند. دیسکریپتور ماژول (`core/modules/modAnbaryar.class.php`) فقط `roles.php@anbaryar` را به‌عنوان config_page_url ثبت کرده است.

## فهرست تب‌ها به ترتیب نمایش (۱۴ تب)

| # | کلید | برچسب | مقصد | قلمرو استخراج |
|---|---|---|---|---|
| ۱ | health | سلامت سیستم | `admin/health.php` | ماژول |
| ۲ | backup | پشتیبان | `admin/backup.php` | ماژول |
| ۳ | update | به‌روزرسانی | `admin/update.php` | ماژول |
| ۴ | changelog | تغییرات نسخه | `admin/changelog.php` | ماژول |
| ۵ | roles | نقش‌ها و روش ورود | `admin/roles.php` | ماژول |
| ۶ | sms | پیامک‌ها | `admin/sms.php` | **تنظیمات** (بسته‌های settings-sms و settings-sms-templates) |
| ۷ | appearance | ظاهر و رنگبندی | `admin/appearance.php` | **تنظیمات** (بسته settings-appearance) |
| ۸ | sms-log | گزارش پیامک‌ها | `admin/sms-log.php` | ماژول |
| ۹ | abandoned | سبدهای رهاشده | `admin/abandoned_carts.php` | ماژول |
| ۱۰ | cart-settings | تنظیمات یادآوری سبد | `admin/cart_reminder_settings.php` | **تنظیمات** (بسته settings-cart-reminder) |
| ۱۱ | credit | اعتبار و مانده‌ها | `credit/requests.php` | ماژول (صفحه عملیاتی اعتبار، نه تنظیمات) |
| ۱۲ | club | تنظیمات باشگاه | `admin/customer_club.php` | **تنظیمات** (بسته settings-club) |
| ۱۳ | club-list | فهرست باشگاه | `admin/customer_club_list.php` | ماژول |
| ۱۴ | club-adjust | تعدیل امتیاز | `admin/customer_club_adjust.php` | ماژول |

## حالت‌ها و قوانین نمایش

- **کاربر admin کامل:** هر ۱۴ تب رندر می‌شود.
- **کاربر غیر admin با حق `anbaryar->admin`:** فقط سه تب باشگاه (۱۲ تا ۱۴) رندر می‌شود؛ بقیه آرایه تب‌ها خالی است.
- **کاربر بدون این حق‌ها:** در صفحه‌هایی مثل باشگاه/پیامک اصلاً `accessforbidden()` می‌گیرد.
- **تب جاری:** کلاس `is-active` + صفت `aria-current="page"` می‌گیرد؛ کلید جاری را هر صفحه هنگام صدازدن تابع می‌دهد (مثلاً `'sms'`، ‏`'appearance'`، ‏`'club'`، ‏`'cart-settings'`).
- **بارگذاری/خطا/خالی:** ندارد؛ ناوبری سمت سرور و ثابت است.

## تعامل‌ها و فرم‌ها

فرمی ندارد؛ همه آیتم‌ها پیوند GET ساده‌اند. سبک‌ها در یک بلوک `<style>` درون‌خطی بالای صفحه چاپ می‌شوند (فقط یک بار در هر صفحه، با گارد static) — متن کاملشان در section.css این بسته هست.

## نقشه جای‌نگهدارها

در page.html این بسته جای‌نگهدار پویا نیست؛ تنها مقدار وابسته به نصب، پیشوند ریشه (`DOL_URL_ROOT`) در hrefهاست که در این بازسازی خالی فرض شده. `{{dolibarr_footer}}` و جای‌نگهدارهای قاب، از قرارداد بسته پایلوت داشبورد می‌آیند.

## قیود

- **جهت و زبان:** `dir="rtl"` و `lang="fa"`؛ متن‌ها فارسی.
- **موبایل:** ناوبری `flex-wrap: wrap` دارد و در ۳۹۰px می‌شکند؛ اسکرول افقی نباید ایجاد شود. هر تب حداقل ارتفاع ۴۴px دارد (هدف لمسی).
- **دارک‌مود:** رنگ‌ها از متغیرهای تم (`--anbaryar-card-bg`، ‏`--anbaryar-primary-dark` و…) می‌آیند و با `html[data-anbaryar-theme="dark"]` خودکار عوض می‌شوند؛ تب فعال در دارک هم پس‌زمینه primary-dark می‌گیرد.
- **پالت روشن پیش‌فرض:** ویکسی — primary ‏#7367F0، ‏primary-dark ‏#685dd8.
- **وابستگی خارجی:** صفر.

## اسکرین‌شات‌ها

اسکرین‌شات جدا برای خود ناوبری وجود ندارد؛ ناوبری در بالای اسکرین‌شات همه بسته‌های این قلمرو دیده می‌شود (مثلاً `settings-appearance/screenshots/project-appearance-light-desktop.png`).

## درباره section.css

فقط بلوک سبک درون‌خطی تابع `anbaryar_admin_tabs()` از `_anbaryar_admin.php` است: کلاس‌های `.anbaryar-admin-nav`، ‏`.anbaryar-admin-tab` (و `:hover` و `.is-active`) و `.anbaryar-admin-cell` / `.anbaryar-admin-cell-label` (سلول‌های جدول صفحه‌های مدیریت). سبک قاب (نوبار/سایدبار) در بسته پایلوت داشبورد است و این‌جا تکرار نشده.
