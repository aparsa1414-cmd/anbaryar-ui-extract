# مشخصات ویزارد نصب انباریار — SPEC (بسته module-wizard)

## هدف صفحه

دو صفحه مستقل و بدون قاب دولیبار که مشتری روی هاست اشتراکی، پیش از هر پنلی، با آن‌ها کار می‌کند:

۱. **ویزارد وب نصب** (`wizard/index.php`): نصب کامل دولیبار + انباریار بدون SSH در ۴ گام — پیش‌نیازها ← دیتابیس و مدیر ← انتخاب ویرایش ← نصب و راستی‌آزمایی.
۲. **خدمت نصب** (`wizard/install-service.php`): مسیر جایگزین پولی (تصمیم D76) برای مشتری‌ای که نصب را به تیم انباریار می‌سپارد؛ فرم درخواست با شماره پیگیری.

هر دو صفحه قاب اختصاصی خودشان را دارند (`.wizard-wrap` + `.wizard-header` + `.card` + `.wizard-footer`) و **قاب دولیبار (llxHeader/سایدبار/نوبار) ندارند** — استخراج، قاب واقعی خودشان است.

## مبدأ در سورس (شاخه p1/installer، سرشاخه 07fd7fed)

| نقش | مسیر در ریپو |
|---|---|
| ویزارد ۴ گامی + دو حالت قفل | `htdocs/anbaryar/wizard/index.php` (۶۵۳ خط) |
| صفحه خدمت نصب | `htdocs/anbaryar/wizard/install-service.php` (۱۷۱ خط) |
| CSS اختصاصی هر دو صفحه | `htdocs/anbaryar/wizard/wizard.css` (۳۶۵ خط) — در این بسته: `section.css` بلوک ۱ |
| منطق گام‌ها/داده (مرجع، صفحه نیست) | `htdocs/anbaryar/wizard/lib/wizard.php` (۶۹۹ خط): `anbaryar_wizard_install_state()` (وضعیت fresh/partial/installed)، `anbaryar_wizard_fresh_checks()` (بررسی‌های گام ۱)، `anbaryar_wizard_install()` (موتور نصب گام ۴)، `anbaryar_wizard_verify()` (راستی‌آزمایی گام ۴)، `anbaryar_wizard_cron_command()` (دستور کرون)، ثابت‌های `ANBARYAR_WIZARD_VERSION` (نسخه 1.0.1) و `ANBARYAR_INSTALL_SERVICE_PRICE_TOMAN`/`_LABEL` (قیمت خدمت نصب، D76) |
| تاریخ جلالی و ارقام فارسی | `htdocs/anbaryar/lib/jalali.php` (`anbaryar_format_jalali`، `anbaryar_fa_digits`) |
| سوئیچر تم | اسکریپت `htdocs/anbaryar/js/anbaryar-theme-toggle.js` با صفت defer در head هر دو صفحه |

## فهرست بلوک‌ها به ترتیب نمایش

### قاب مشترک ویزارد (index.php)
1. **هدر** — `.wizard-header`: عنوان «نصب انباریار» + خط «ویزارد وب نصب — بدون نیاز به SSH · امروز {{today_jalali}} (تهران)».
2. **بدنه** — یکی از سه حالت انحصاری: کارت قفل installed، کارت قفل partial، یا (در حالت fresh) گام‌شمار + کارت گام جاری.
3. **گام‌شمار** — `ol.steps` با ۴ آیتم («۱. پیش‌نیازها»، «۲. دیتابیس و مدیر»، «۳. انتخاب ویرایش»، «۴. نصب و راستی‌آزمایی»)؛ گام جاری `.current` + `aria-current="step"`، گام‌های قبلی `.done`.
4. **فوتر** — `.wizard-footer`: «انباریار — ویزارد وب نصب {{wizard_version}} · بر پایه Dolibarr 24.0.3».

### گام ۱ — پیش‌نیازها
- کارت `.card`: عنوان «مرحله ۱ از ۴ — بررسی پیش‌نیازها» + `.lead` راهنما.
- هشدار خطا `.alert.alert-error` (شرطی) و هشدار نبود پوشه نصب‌کننده `.alert.alert-error` (شرطی، متن ثابت با `<code>anbaryar-installer</code>`).
- فهرست بررسی `ul.check-list`: هر ردیف `.check-mark.ok|fail|warn` (✓/✗/!) + `.check-body` (نام پررنگ + پیام + `.fix` راه‌حل، شرطی). ردیف‌ها از `anbaryar_wizard_fresh_checks()` می‌آیند (بررسی‌های محیط نصب‌کننده CLI + پوشه conf قابل‌نوشتن + پوشه داده + فضای خالی دیسک ≥۵۰۰MB).
- فرم POST به `?step=1`: فیلد پنهان `csrf`، بخش «مسیرها»، فیلد `data_root` (با `.hint`)، فیلد `url_root` (با `.hint`)، ردیف `.actions` (جای خالی + دکمه `.btn.btn-primary` «ادامه به مرحله ۲» که وقتی `can_proceed` نادرست است `disabled` می‌شود).
- پاراگراف پایانی با استایل درون‌خطی: پیوند خدمت نصب با قیمت.

### گام ۲ — دیتابیس و مدیر
- کارت: عنوان + `.lead` + هشدار خطای شرطی.
- فرم POST به `?step=2` با `autocomplete="off"`: بخش «پایگاه‌داده» — `.field-row` (هاست `db_host` + پورت `db_port`)، `.field-row` (نام `db_name` + کاربر `db_user`)، گذرواژه `db_pass` (password)، پیشوند `db_prefix` (با hint)؛ دکمه نوع button با `id="check-db"` («بررسی اتصال») + ظرف نتیجه `#db-check-result` + **اسکریپت درون‌خطی بررسی اتصال** (fetch JSON به `?step=2&action=check-db`).
- بخش «حساب مدیر پنل»: `admin_login`، `.field-row` (`admin_pass` + `admin_pass2`، هر دو همیشه خالی رندر می‌شوند)، `company_name` (اختیاری).
- `.actions`: پیوند بازگشت `.btn.btn-secondary` به `?step=1` + دکمه ادامه.

### گام ۳ — انتخاب ویرایش
- کارت: عنوان + `.lead` (قانون یک نصب، یک دامنه) + هشدار خطای شرطی.
- فرم POST به `?step=3`: `.edition-cards` با دو `label.edition-card` رادیویی `name="edition"`: «انبارین» (`anbarin`، ۱۵ ماژول) و «پخشین» (`pakhshin`، ۳۰ ماژول) — کارت انتخاب‌شده در سورس فقط از راه `:focus-within`/checked مرورگر مشخص می‌شود، کلاس جدا ندارد.
- فیلد `license_domain` (اختیاری، placeholder `example.com`) + `.actions` (بازگشت به گام ۲ + ادامه).

### گام ۴ — نصب و راستی‌آزمایی (سه زیرحالت انحصاری)
- **الف) آماده اجرا** (هنوز POST نشده): `.lead` + جدول خلاصه ۵ ردیفی با استایل درون‌خطی (ویرایش/پایگاه‌داده/ورود مدیر/ریشه URL/پوشه داده) + فرم قفل‌شونده POST به `?step=4` با `data-anbaryar-wizard-lock`، نشانگر `#anbaryar-wizard-install-progress` (مخفی) و دکمه `#anbaryar-wizard-install-btn` («شروع نصب»).
- **ب) موفق**: `.alert.alert-ok` + `ul.check-list` راستی‌آزمایی (همه ok) + دکمه ورود به پنل + بخش «راهنمای کرون سی‌پنل» (`.code-box` با دستور کرون) + «قدم‌های بعد» (`ul.done-links` به‌صورت فهرست متنی) + گزارش نصب در `<details>`/`.log-box` (شرطی).
- **ج) ناموفق/ناقص**: هشدار خطا (شرطی) + `.alert.alert-warn` و فهرست راستی‌آزمایی با fail (شرطی، فقط اگر verify ساخته شده باشد) + `.log-box` گزارش (شرطی، بدون details) + فرم تلاش دوباره (همان قلاب قفل؛ متن دکمه «تلاش دوباره»).
- **اسکریپت قفل نصب** در انتهای شاخه fresh (هر سه زیرحالت): روی submit اول، دکمه‌ها disabled و متن «در حال نصب…» می‌گیرند و نشانگر پیشرفت دیده می‌شود؛ submit دوم رد می‌شود.

### صفحه خدمت نصب (install-service.php)
- قاب: همان `.wizard-wrap`/`.wizard-header` (عنوان «خدمت نصب انباریار») + `.card` + `.wizard-footer` اختصاصی خودش؛ **گام‌شمار ندارد**.
- حالت فرم: `.lead` معرفی + `.alert.alert-info` قیمت مقطوع + هشدار خطای شرطی + فرم POST به `install-service.php` با `autocomplete="off"`: `name`، `mobile` (با hint، `inputmode="tel"`)، `domain` (اختیاری)، `edition` (select با دو گزینه)، `notes` (textarea سه‌ردیفی) + `.actions` (بازگشت به ویزارد + «ثبت درخواست نصب»).
- حالت ثبت‌شده: `.alert.alert-ok` + شماره پیگیری (پاراگراف درشت درون‌خطی، مقدار با `dir="ltr"`) + `.lead` + هشدار ذخیره‌نشدن (شرطی) + `.code-box` پیام آماده پشتیبانی (با استایل درون‌خطی `direction:rtl;text-align:right`) + دکمه بازگشت.

## حالت‌ها

- **قفل installed:** وقتی `conf/conf.php` و قفل `installmodules.lock` هر دو باشند؛ هیچ فرمی نیست، فقط کارت اطلاع + پیوند ورود. نقطه پایانی check-db هم در این حالت (و partial) پیش از هر پردازشی رد می‌شود.
- **قفل partial:** conf.php هست ولی قفل نیست؛ کارت هشدار + دکمه «بررسی دوباره وضعیت»؛ ادامه نصب از ویزارد ممکن نیست.
- **گام‌گردانی اجباری:** گام ۲ بدون data_root/url_root در نشست به گام ۱ برمی‌گردد؛ گام ۳ بدون داده دیتابیس به گام ۲؛ گام ۴ بدون دیتابیس/ویرایش به گام ۱.
- **خطا:** یک `.alert.alert-error` بالای کارت هر گام با پیام فارسی دقیق (توکن نامعتبر، فیلد خالی، الگوی نام دیتابیس/پیشوند/ورود مدیر، گذرواژه کمتر از ۸ کاراکتر، عدم تطابق تکرار گذرواژه، خطای اتصال دیتابیس با نگاشت errno به فارسی). متن خام mysqli هرگز به کاربر نمی‌رسد.
- **بررسی اتصال (AJAX):** سه پیام نتیجه — «در حال بررسی اتصال…» (`.alert-info`)، موفق (`.alert-ok`؛ دو گونه: دیتابیس ساخته شد / خالی و آماده است)، ناموفق (`.alert-error`).
- **بارگذاری/در حال نصب:** فقط در گام ۴ — نشانگر متنی + قفل دکمه (اسکلت یا اسپینر ندارد).
- **خالی:** حالت خالی داده‌ای ندارد؛ فهرست‌های بررسی همیشه دست‌کم ردیف‌های محیط را دارند.
- **بدون دسترسی:** مفهوم کاربر/نقش ندارد (پیش از نصب است)؛ محافظ، وضعیت نصب و توکن CSRF نشست (`anbaryar_wizard`) است.

## تعامل‌ها و فرم‌ها

| فرم/تعامل | اکشن | فیلدها (name عین سورس) | قلاب/نکته |
|---|---|---|---|
| گام ۱ | POST `?step=1` | `csrf` (پنهان)، `data_root`، `url_root` | دکمه ادامه با `can_proceed` غیرفعال می‌شود |
| بررسی اتصال | POST JSON `?step=2&action=check-db` | بدنه JSON: `csrf`، `db_host`، `db_port`، `db_name`، `db_user`، `db_pass`، `db_prefix` | دکمه `#check-db`، خروجی `#db-check-result`، پاسخ `{ok, message}`؛ اسکریپت عین سورس در page.html هست — دست نخورد |
| گام ۲ | POST `?step=2` | `csrf`، `db_host`، `db_port`، `db_name`، `db_user`، `db_pass`، `db_prefix`، `admin_login`، `admin_pass`، `admin_pass2`، `company_name` | `admin_pass2` پس از اعتبارسنجی از نشست حذف می‌شود |
| گام ۳ | POST `?step=3` | `csrf`، `edition` (`anbarin`/`pakhshin`)، `license_domain` | رادیوها داخل `label.edition-card` |
| گام ۴ | POST `?step=4` | `csrf` | `data-anbaryar-wizard-lock` + `#anbaryar-wizard-install-btn` + `#anbaryar-wizard-install-progress` — قلاب‌های اسکریپت قفل‌اند، دست نخورند |
| خدمت نصب | POST `install-service.php` | `csrf`، `name`، `mobile`، `domain`، `edition` (select)، `notes` | موبایل با الگوی `09` + ۹ رقم (ارقام فارسی اول لاتین می‌شوند)؛ شماره پیگیری قالب `INS-<سال جلالی>-<۶ رقم>` |

همه فرم‌ها توکن CSRF نشست را دارند؛ گذرواژه‌ها فقط در نشست سرور می‌مانند و لاگ نمی‌شوند.

## نقشه جای‌نگهدارها (۳۱ جای‌نگهدار یکتا در page.html)

| جای‌نگهدار | مبدأ در PHP |
|---|---|
| `{{today_jalali}}` | `wizard_today_jalali()` در index.php — `anbaryar_format_jalali(..., '%Y/%m/%d — %H:%M')` با ارقام فارسی |
| `{{wizard_version}}` | ثابت `ANBARYAR_WIZARD_VERSION` در lib/wizard.php (مقدار فعلی 1.0.1) |
| `{{csrf_token}}` | `$_SESSION['csrf']` نشست `anbaryar_wizard` (هر دو صفحه) |
| `{{error_message}}` | متغیر `$error` هر گام/صفحه (پیام‌های فارسی اعتبارسنجی و اتصال) |
| `{{data_root}}` / `{{url_root}}` | گام ۱: مقدار پیش‌فرض/نشست — پیش‌فرض data_root برابر `dirname(htdocs)/documents` و url_root از scheme+host درخواست (`wizard_url_root()`) |
| `{{check_name}}` / `{{check_message}}` / `{{check_fix}}` | هر عضو `$freshChecks['checks']` از `anbaryar_wizard_fresh_checks()` (کلیدهای name/message/fix؛ fix فقط وقتی بررسی رد شده و راه‌حل دارد) |
| `{{db_host}}` / `{{db_port}}` / `{{db_name}}` / `{{db_user}}` / `{{db_pass}}` / `{{db_prefix}}` | آرایه `$f` گام ۲ (از نشست یا POST؛ پیش‌فرض‌ها: localhost / 3306 / خالی / خالی / خالی / llx_) |
| `{{admin_login}}` / `{{company_name}}` | همان آرایه `$f` گام ۲ (پیش‌فرض admin_login برابر admin) |
| `{{license_domain}}` | `$data['license_domain']` گام ۳؛ پیش‌فرض از host ریشه URL |
| `{{edition_label}}` | متن نمایشی ویرایش در جدول گام ۴: «انبارین (۱۵ ماژول)» یا «پخشین (۳۰ ماژول)» بر اساس `$data['edition']` |
| `{{verify_check_name}}` / `{{verify_check_message}}` | هر عضو `$verify['checks']` از `anbaryar_wizard_verify()` در lib/wizard.php |
| `{{install_log}}` | خط‌های `$logLines` موتور نصب (`implode("\n", $logLines)`، escape‌شده) |
| `{{cron_command}}` | `anbaryar_wizard_cron_command()` در lib/wizard.php (قالب `*/5 * * * * .../scripts/cron/cron_run_jobs.php <کلید-امنیتی> <ورود مدیر> > .../cron_run_jobs.php.log`) |
| `{{install_service_price_label}}` | ثابت `ANBARYAR_INSTALL_SERVICE_PRICE_LABEL` در lib/wizard.php (برچسب نمایشی قیمت خدمت نصب، D76) |
| `{{install_service_price}}` | `svc_toman(ANBARYAR_INSTALL_SERVICE_PRICE_TOMAN)` در install-service.php (تومان با جداکننده هزارگان فارسی ٬) |
| `{{svc_name}}` / `{{svc_mobile}}` / `{{svc_domain}}` / `{{svc_notes}}` | مقادیر POST برگشتی فرم خدمت نصب (`$_POST` escape‌شده) برای پرماندن فرم پس از خطا و پیام آماده |
| `{{svc_edition_label}}` | برچسب ویرایش در پیام آماده: «انبارین» یا «پخشین» |
| `{{tracking_ref}}` | `svc_ref_number()` در install-service.php: `INS-<سال جلالی>-<۶ رقم تصادفی>` |

نکته قیمت: قیمت خدمت نصب در سورس از ثابت درون‌محصولی lib/wizard.php می‌آید (تصمیم D76، منبع واحد نمایشی داخل محصول) — در بازنویسی **عدد قیمت را سخت‌ننویسید**؛ جای‌نگهدار باید بماند.

## قیود

- **جهت و زبان:** `dir="rtl"` و `lang="fa"` روی `<html>`؛ همه متن‌ها فارسی؛ اعداد نمایشی با ارقام فارسی و `tabular-nums` (قاعده body در wizard.css). فیلدهای فنی (مسیر، URL، نام دیتابیس، گذرواژه، دامنه) `dir="ltr"` دارند — جزو قراردادند.
- **تاریخ:** تاریخ هدر و پیام موفقیت جلالی است (قالب `%Y/%m/%d — %H:%M`، منطقه Asia/Tehran)؛ سال شماره پیگیری هم جلالی است.
- **موبایل:** در ۳۹۰px نباید اسکرول افقی باشد؛ wizard.css در ≤۶۴۰px کارت‌ها و `.field-row`/`.edition-cards` را تک‌ستونه می‌کند و دکمه‌های `.actions` تمام‌عرض می‌شوند؛ `overflow-x: clip` روی html/body هست.
- **دارک‌مود:** با `html[data-anbaryar-theme="dark"]` (سوئیچر `anbaryar-theme-toggle.js`) و همچنین خودکار با `prefers-color-scheme: dark` وقتی تم صریح light نیست. **صادقانه:** پالت دارک wizard.css پالت دارک خود ویکسی است (بوم `#25293C`، سطح `#2F3349` — در سربرگ خود فایل هم همین ثبت شده) و با پالت دارک یزدینا (`#262631`/`#353542`) که در صفحه‌های پنل حاکم است فرق دارد؛ بازنویس باید این ناهماهنگی را بداند و بدون دستور مدیر پالت را عوض نکند. رنگ‌های درون‌خطی `#93909e` در دارک با قاعده `[style*="#93909e"]` خنثی می‌شوند.
- **پالت روشن پیش‌فرض:** ویکسی — primary دکمه `#685DD8` (`--wz-primary`)، برند `#7367F0` (`--wz-primary-brand`)، hover `#5a50c4`.
- **وابستگی خارجی:** صفر؛ فونت وزیرمتن خودمیزبان با `@font-face` از `../fonts/`؛ هر دو صفحه `noindex, nofollow` و هدرهای امنیتی (nosniff/SAMEORIGIN/Referrer-Policy) دارند.

## اسکرین‌شات‌ها و کمبودها

**اسکرین‌شات موجود نیست** — از ویزارد و خدمت نصب در تور اسکرین‌شات ۲ دسامبر ۲۰۲۶ هیچ نمایی نیست (تور از پنل نصب‌شده شروع می‌شود و ویزارد پس از نصب قفل است) و هاست تست هنگام ساخت این بسته پایین بود؛ گرفتن نما نیازمند نصب تازه روی هاست زنده است. پس پوشه `screenshots/` در این بسته ساخته نشده و هیچ نمایی نباید از روی حدس بازسازی شود.

شکاف‌های دیگر:
- حالت‌های قفل (installed/partial) و هر سه زیرحالت گام ۴ در یک فایل پشت سر هم آمده‌اند؛ در محصول واقعی در هر درخواست فقط یکی رندر می‌شود (در page.html با کامنت `[حالت: ...]` جدا شده‌اند).
- فهرست بررسی گام ۱ پویاست و به محیط هاست بستگی دارد؛ در page.html سه ردیف نمونه (ok/fail/warn) آمده و بقیه ردیف‌ها عین همین الگو تکرار می‌شوند.
- مقدار واقعی قیمت خدمت نصب در این بسته نیامده است (فقط جای‌نگهدار)؛ مقدار از ثابت lib/wizard.php خوانده می‌شود.

## درباره section.css

`section.css` دو بلوک دارد: **بلوک ۱** کل فایل `wizard/wizard.css` (خط‌های ۱ تا ۳۶۵، عیناً و کامل — چون این CSS فقط مال همین دو صفحه است، برخلاف پوسته پنل گزیده‌برداری لازم نبود) و **بلوک ۲** فهرست سبک‌های درون‌خطی صفحه‌ها (جدول خلاصه گام ۴، پاراگراف‌های خاکستری، جعبه پیام آماده خدمت نصب و مانند آن) که در wizard.css نیستند و به‌صورت مرجع متنی با مبدأ هرکدام ثبت شده‌اند. توکن‌ها با پیشوند `--wz-*` تعریف می‌شوند (روشن در `:root`، دارک در `html[data-anbaryar-theme="dark"]` و تکرار خودکار در `prefers-color-scheme`).
