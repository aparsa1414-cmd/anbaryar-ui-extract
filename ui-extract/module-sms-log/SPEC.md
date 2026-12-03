# مشخصات صفحه گزارش پیامک‌ها (لاگ پیامک) — انباریار — SPEC (بسته module-sms-log)

## هدف صفحه

فهرست فقط‌خواندنی آخرین پیامک‌های ارسالی ماژول (سقف ۱۰۰ ردیف آخر) برای مدیر: زمان، نوع، موبایل، وضعیت ارسال، حالت آزمایشی/واقعی، متن پیام، شناسه پیامک نزد ارائه‌دهنده، وضعیت تحویل و خطای ارائه‌دهنده؛ با فیلتر وضعیت و موبایل. هیچ عمل نوشتنی‌ای در صفحه نیست (کارت M اودیت عمیق ۲۰۲۶-۱۱-۲۶).

## مبدأ در سورس (شاخه p1/installer، سرشاخه 07fd7fed)

| نقش | مسیر و تعداد خط |
|---|---|
| بدنه صفحه | `htdocs/anbaryar/admin/sms-log.php` (۱۴۲ خط) |
| قاب | `llxHeader()`/`llxFooter()` هسته دولیبار؛ کلاس بدنه: `mod-anbaryar page-anbaryar-smslog` |
| تب‌های مدیریت | `anbaryar_admin_tabs('sms-log')` در `htdocs/anbaryar/admin/_anbaryar_admin.php` (از راه `admin/_anbaryar_admin.php` که خود صفحه require می‌کند) |
| سبک مشترک بدنه | `anbaryar_credit_styles()` در `htdocs/anbaryar/credit/_credit_head.php` (۲۳۲ خط) — کارت، دکمه، بنر، ورودی |
| داده | کوئری مستقیم در خود صفحه روی جدول `llx_anbaryar_sms_log` (ستون‌ها: rowid, datec, kind, mobile, status, test_mode, message, message_id, error_msg, delivery_status) با `entity` جاری، مرتب‌سازی `rowid DESC` و `LIMIT 100` |
| کمک‌های پیامک | `htdocs/anbaryar/lib/sms.php` — ‏`anbaryar_sms_active_provider()` و `anbaryar_sms_delivery_label($provider, $delivery_status)`؛ نرمال‌سازی موبایل: `anbaryar_normalize_mobile()` در `htdocs/anbaryar/lib/mobile.php` |
| پوسته | `htdocs/anbaryar/css/anbaryar-shell.css` (۶٬۸۶۳ خط) |

## فهرست بلوک‌ها به ترتیب نمایش

1. **تب‌های مدیریت** — `nav.anbaryar-admin-nav` از `anbaryar_admin_tabs('sms-log')`: برای مدیر ۱۱ تب (سلامت سیستم، پشتیبان، به‌روزرسانی، تغییرات نسخه، نقش‌ها و روش ورود، پیامک‌ها، ظاهر و رنگبندی، گزارش پیامک‌ها، سبدهای رهاشده، تنظیمات یادآوری سبد، اعتبار و مانده‌ها) + ۳ تب باشگاه (تنظیمات باشگاه، فهرست باشگاه، تعدیل امتیاز) که با حق `anbaryar/admin` هم می‌آیند. تب جاری کلاس `anbaryar-admin-tab is-active` و `aria-current="page"` دارد؛ بقیه `anbaryar-admin-tab`.
2. **عنوان و شمارنده** — `h2` «آخرین پیامک‌های ارسالی» + پاراگراف `.anbaryar-muted`: «{{rows_count}} ردیف از آخرین {{limit}} پیامک. حالت آزمایشی یعنی هیچ پیامکی واقعاً نرفته (بدون کلید کاوه‌نگار) و فقط در همین لاگ ثبت شده است.» (هر دو عدد با ارقام فارسی؛ سقف در سورس ثابت `$limit = 100` است.)
3. **بنر خطای پایگاه‌داده** — شرطی، `.anbaryar-banner.anbaryar-banner-danger` (متن در بخش حالت‌ها).
4. **کارت فیلتر** — `.anbaryar-card` حاوی فرم GET (پایین).
5. **جدول لاگ** — `.anbaryar-card` با `style="overflow-x:auto;"` و جدول `table.noborder` (کلاس هسته دولیبار) با `style="width:100%;border-collapse:collapse;"`؛ ۹ ستون: زمان، نوع، موبایل، وضعیت، حالت، پیام، شناسه پیامک، تحویل، خطا. سلول‌ها همه `style="padding:8px;"` و سربرگ‌ها `text-align:right;padding:8px` دارند. سلول زمان `white-space:nowrap`؛ سلول شناسه `dir="ltr"`؛ سلول خطا `color:var(--anbaryar-danger-text, #d63939)`.

نکته ساختاری: برخلاف جدول‌های گزارش‌ها، این جدول `anbaryar-table`/`anbaryar-cards-table` نیست و سلول‌ها `data-label` ندارند — در موبایل به کارت تبدیل نمی‌شود و فقط اسکرول افقی داخل کارت دارد.

## حالت‌ها

- **خالی:** بدون خطا و صفر ردیف (با هر فیلتری): کارت با پاراگراف `.anbaryar-muted`: «هنوز پیامکی ثبت نشده است. با کلید کاوه‌نگار (تنظیمات پیامک) یا حالت آزمایشی، یک یادآوری سررسید دستی بزنید تا اولین ردیف اینجا بیاید.» — توجه: متن خالی حتی وقتی صفر ردیف نتیجه فیلتر است هم همین است (متن جدا برای «نتیجه فیلتر خالی است» در سورس نیست).
- **بارگذاری:** ندارد؛ رندر کامل سمت سرور.
- **خطا (fail-closed):** اگر کوئری `false` برگرداند، بنر `.anbaryar-banner-danger` می‌آید: «خواندن لاگ پیامک ممکن نشد — جدول llx_anbaryar_sms_log موجود نیست یا خطای پایگاه‌داده دارد. نصب/به‌روزرسانی ماژول را از نصب‌کننده اجرا کنید.» و جدول و پیام خالی هیچ‌کدام رندر نمی‌شوند (فرم فیلتر رندر می‌شود).
- **بدون دسترسی:** گارد ابتدای صفحه: `if (!$user->admin) accessforbidden();` — فقط مدیر.

## تعامل‌ها و فرم‌ها

- **فرم فیلتر:** `method="GET"`، ‏`action` برابر `$_SERVER['PHP_SELF']` (در page.html جای‌نگهدار `{{form_action}}`)، سبک درون‌خطی flex عین سورس، داخل `.anbaryar-card`. فیلدها:
  - `select[name=status]#sl-status.anbaryar-input` — گزینه‌ها از `$validStatuses`: `""` همه، `sent` ارسال‌شده، `sending` در حال ارسال، `failed` ناموفق. مقدار نامعتبر در PHP به «همه» برمی‌گردد.
  - `input[type=text][name=mobile]#sl-mobile.anbaryar-input` — جای‌نگهدار `۰۹۱۲...`؛ مقدار ورودی پیش از کوئری با `anbaryar_normalize_mobile()` نرمال می‌شود و همان مقدار نرمال در فیلد برمی‌گردد.
  - دکمه submit ‏`.anbaryar-btn.anbaryar-btn-primary` با متن «فیلتر».
- هیچ فرم POST، دکمه حذف/تلاش مجدد، صفحه‌بندی یا خروجی CSV در صفحه نیست؛ سقف ثابت ۱۰۰ ردیف است و «نمایش بیشتر» وجود ندارد.
- قلاب JS اختصاصی ندارد؛ تنها اسکریپت همراه، قفل فرم `anbaryarLockForm` در `anbaryar_credit_styles()` است که برای این فرم GET (بدون `data-anbaryar-lock`) عملاً بی‌اثر است.

## نقشه جای‌نگهدارها (page.html: ‏۱۳ نمونه، ۱۳ یکتا)

| جای‌نگهدار | مبدأ در PHP |
|---|---|
| `{{form_action}}` | `$_SERVER['PHP_SELF']` در `admin/sms-log.php` |
| `{{rows_count}}` / `{{limit}}` | `count($rows)` و ثابت `$limit = 100` در خود فایل؛ هر دو با `anbaryar_fa_digits()` |
| `{{mobile_filter}}` | `anbaryar_normalize_mobile(GETPOST('mobile'))` در `lib/mobile.php` |
| `{{sms_time}}` | از `datec` ردیف: `anbaryar_credit_jalali_date(substr(datec,0,10))` + ساعت‌ودقیقه با ارقام فارسی (`substr(datec,11,5)`) |
| `{{sms_kind_label}}` | کلید `kind` ردیف با نقشه `$kindLabels` در خود فایل: `due_reminder` یادآوری سررسید، `low_stock` کم‌موجودی، `expiry` سررسید لات، `limit_warn` هشدار سقف اعتبار، `order` سفارش، `otp` کد ورود؛ نوع ناشناخته عین کد خام چاپ می‌شود |
| `{{sms_mobile}}` | ستون `mobile` ردیف |
| `{{sms_status_label}}` | کلید `status` ردیف با همان نقشه `$validStatuses` (sent/sending/failed)؛ وضعیت ناشناخته عین کد خام |
| `{{sms_mode_label}}` | ستون `test_mode`: ‏۱ ← «آزمایشی»، ۰ ← «واقعی» |
| `{{sms_message_excerpt}}` | ستون `message` بریده به ۱۲۰ نویسه (`mb_substr(...,0,120)`) |
| `{{sms_message_id}}` | ستون `message_id` (recId ملی پیامک / messageid کاوه‌نگار)؛ null به رشته خالی |
| `{{sms_delivery_label}}` | `anbaryar_sms_delivery_label(anbaryar_sms_active_provider(), delivery_status)` در `lib/sms.php` — برچسب فارسی کد تحویل ارائه‌دهنده فعال (در سورس متغیر `$delivery` هم با شرط شناسه محاسبه می‌شود ولی چاپ، تابع را مستقیم صدا می‌زند؛ خروجی نمایشی همین است) |
| `{{sms_error_excerpt}}` | ستون `error_msg` بریده به ۱۲۰ نویسه؛ null به رشته خالی |

همه خروجی‌های متنی ردیف با `dol_escape_htmltag()` escape می‌شوند.

## قیود

- **جهت و زبان:** `dir="rtl"` و `lang="fa"` روی `<html>`؛ همه متن‌ها فارسی؛ شمارنده و ساعت با ارقام فارسی. تنها بخش چپ‌به‌راست صفحه سلول شناسه پیامک (`dir="ltr"`) است.
- **تاریخ:** تاریخ نمایشی جلالی + ساعت‌ودقیقه؛ تاریخ خام `datec` میلادی دیده نمی‌شود.
- **موبایل:** در ۳۹۰px نباید اسکرول افقی صفحه باشد؛ جدول عمداً داخل کارت `overflow-x:auto` اسکرول داخلی می‌گیرد (چون `data-label`/حالت کارتی ندارد — بالا ثبت شد).
- **دارک‌مود:** فقط با `html[data-anbaryar-theme="dark"]`؛ پالت تیره یزدینا (بوم ‎#262631، کارت/سایدبار ‎#353542، برجسته ‎#414150–#4F4D54، منوی فعال ‎#0060FF، فیروزه‌ای ‎#0DCAF0).
- **پالت روشن پیش‌فرض:** ویکسی — primary ‎#7367F0، ‏primary-dark ‎#685dd8.
- **وابستگی خارجی:** صفر؛ هیچ URL خارجی در صفحه نیست.

## اسکرین‌شات‌ها و کمبودها

پوشه `screenshots/` یک فایل دارد: `26-sms-log.png` (از تور ۲ دسامبر ۲۰۲۶). **اسکرین‌شات دارک، موبایل و حالت خطای پایگاه‌داده وجود ندارد** — گرفتنشان نیازمند هاست تست زنده است. نقص سورس ثبت‌شده: در ۱۴۲ خط فایل، انتهای صفحه `llxFooter()`/`$db->close()` دیده نمی‌شود؛ در page.html چیزی اضافه نشده است.

## درباره section.css

گزیده مبدأدار است، نه کل پوسته: توکن‌های روشن `css/anbaryar-shell.css` خط‌های ۹–۱۰۲ و دارک خط‌های ۱۰۳–۱۸۳، نازک‌سازی تب‌های ناوبری خط‌های ۲۴۱۴–۲۵۲۲ (GEMINI-MIN-2؛ شامل `.anbaryar-admin-nav`)، دارک‌مود تب‌های مدیریت خط‌های ۶۲۶۳–۶۲۷۹؛ سبک درون‌خطی تب‌های مدیریت از تابع `anbaryar_admin_tabs()` در `admin/_anbaryar_admin.php` (`.anbaryar-admin-nav`/`.anbaryar-admin-tab`/`.anbaryar-admin-cell`)؛ و بازنویسی کامل سبک‌های درون‌خطی `anbaryar_credit_styles()` در `credit/_credit_head.php` (کارت، دکمه، بنر، ورودی، برچسب، جدول مشترک — هرچند جدول این صفحه `noborder` هسته است و از سبک جدول مشترک استفاده نمی‌کند). جدول `noborder` و سلول‌هایش در سورس سبک اختصاصی ماژول ندارند و از هسته دولیبار + سبک‌های درون‌خطی خود صفحه می‌آیند؛ در page.html عیناً مانده‌اند. بازه‌های حذف‌شده پوسته مربوط به صفحه‌های دیگرند؛ مبدأ هر قاعده ارجاع‌نشده فایل کامل پوسته است.
