# مشخصات صفحه‌های مدیریت ماژول انباریار — SPEC (بسته module-admin)

## هدف صفحه

پنج صفحه مدیریتی ماژول انباریار داخل پنل دولیبار که فقط کاربر مدیر (admin) می‌بیند: سنجش سلامت نصب، پشتیبان‌گیری و بازیابی، وضعیت به‌روزرسانی، خواندن تغییرات نسخه، و مدیریت نقش‌ها و روش ورود. هر پنج صفحه قاب دولیبار + پوسته ویکسی را دارند، عنوان و ناوبری تب مشترک مدیریت را نشان می‌دهند و الگوی دیداری غالبشان «جدول بررسی با نشان وضعیت» است.

## مبدأ در سورس (شاخه p1/installer، سرشاخه 07fd7fed)

| نقش | مسیر در ریپو |
|---|---|
| سلامت سیستم | `htdocs/anbaryar/admin/health.php` (۳۳۰ خط) — کلاس بدنه `mod-admin page-anbaryar-health` |
| پشتیبان و بازیابی | `htdocs/anbaryar/admin/backup.php` (۶۳۲ خط) — کلاس بدنه `mod-admin page-anbaryar-backup` |
| به‌روزرسانی | `htdocs/anbaryar/admin/update.php` (۱۱۷ خط) — کلاس بدنه `mod-admin page-anbaryar-update` |
| تغییرات نسخه | `htdocs/anbaryar/admin/changelog.php` (۱۱۴ خط) — کلاس بدنه `mod-admin page-anbaryar-changelog` |
| نقش‌ها و روش ورود | `htdocs/anbaryar/admin/roles.php` (۲۶۶ خط) — کلاس بدنه `mod-admin page-anbaryar-roles` |
| ابزار مشترک نمایش | `htdocs/anbaryar/admin/_anbaryar_admin.php` (۱۱۶ خط): `anbaryar_admin_tabs()`، `anbaryar_admin_check_row()`، `anbaryar_admin_pill()`، `anbaryar_admin_bytes()`، `anbaryar_admin_jalali_datetime()` |
| دانلود قالب‌های نمونه (بدون صفحه) | `htdocs/anbaryar/admin/samples.php` (۶۸ خط) — نقطه دانلود CSV، پایین همین SPEC |
| منوهای ماژول | `htdocs/anbaryar/core/modules/modAnbaryar.class.php` — آرایه `$this->menu` خط‌های ۱۸۴ تا ۶۷۳ (کل فایل ۶۷۵ خط است)؛ جدول کامل در انتهای همین SPEC |
| تعریف پنج نقش | `htdocs/anbaryar/lib/roles.php` — `anbaryar_roles_definition()` |
| قاب | `llxHeader()`/`llxFooter()` هسته دولیبار + `css/anbaryar-shell.css` (۶٬۸۶۳ خط) و `js/anbaryar-shell.js` — ساختار کامل قاب در بسته پایلوت داشبورد هست |

نکته: صفحه‌های تنظیمات (`admin/_anbaryar_admin.php` فقط ابزار مشترک است؛ تب‌های sms.php، appearance.php، customer_club.php، cart_reminder_settings.php و…) قلمرو این بسته نیستند و این‌جا استخراج نشده‌اند — فقط نامشان در ناوبری تب‌ها می‌آید چون آن ناوبری مشترک است.

## بلوک مشترک هر پنج صفحه

1. **قاب دولیبار** (نوبار + سایدبار + `#id-right > .fiche` + فوتر) — در page.html به‌صورت اسکلت آمده؛ آیتم جاری سایدبار با کلاس `anbaryar-current` نشانه می‌خورد.
2. **عنوان صفحه:** در health/backup/update/changelog با `load_fiche_titre('<عنوان>', '', 'title_setup')`؛ در roles با `<h2>` ساده («نقش‌ها و روش ورود»).
3. **ناوبری تب‌های مدیریت** — `anbaryar_admin_tabs('<کلید جاری>')`: یک `nav.anbaryar-admin-nav` با ۱۴ پیوند `.anbaryar-admin-tab` برای مدیر (سلامت سیستم، پشتیبان، به‌روزرسانی، تغییرات نسخه، نقش‌ها و روش ورود، پیامک‌ها، ظاهر و رنگبندی، گزارش پیامک‌ها، سبدهای رهاشده، تنظیمات یادآوری سبد، اعتبار و مانده‌ها + تنظیمات باشگاه، فهرست باشگاه، تعدیل امتیاز). تب جاری `.is-active` + `aria-current="page"`. در roles این ناوبری بعد از پاراگراف معرفی می‌آید؛ در چهار صفحه دیگر بلافاصله بعد از عنوان.
4. **پیام‌های رویداد** دولیبار (`setEventMessages`) بالای بدنه (موفقیت/خطا) — خروجی قاب هسته است، در بدنه page.html بلوک جدا ندارد.

الگوی ردیف بررسی (`anbaryar_admin_check_row`): `<tr>` با سه سلول — برچسب `.anbaryar-admin-cell-label`، نشان `.anbaryar-pill.anbaryar-pill-ok|warn|bad` با متن وضعیت، و توضیح `.anbaryar-admin-cell` که راه‌حل یا فرم اقدام (پس از `<br>`) هم می‌تواند داشته باشد. جدول‌های بررسی کلاس `noborder anbaryar-check-table` و استایل درون‌خطی `width:100%` دارند (در roles جدول وضعیت کلاس `noborder` تنها با `margin-bottom:20px` است).

## زیربخش صفحه‌ها

### ۱) سلامت سیستم — admin/health.php

**بلوک‌ها به ترتیب:** پاراگراف راهنما؛ جدول «لایسنس و دامنه» (۵ ردیف: دامنه لایسنس با فرم اقدام شرطی ثبت/انتقال، ویرایش، نسخه، شناسه نصب، زمان نخستین نصب)؛ جدول «سیستم» (۷ ردیف: نسخه PHP، افزونه‌ها، intl، حافظه، فضای دیسک، پوشه پشتیبان با فرم ساخت شرطی، قفل نصب)؛ جدول «پایگاه‌داده» (۳ ردیف: اتصال و شمار جدول، اندازه، مهاجرت‌ها)؛ جدول «کرون و پیامک» (۲ ردیف)؛ جدول «ماژول‌ها و API» (۲ ردیف)؛ جدول «نقش‌ها و دسترسی» (۱ ردیف: گروه‌های نقش)؛ جدول «به‌روزرسانی» (۱ تا ۲ ردیف: کانال + آخرین نسخه، دومی شرطی)؛ جدول «نت ملی» (۱ ردیف: URL خارجی)؛ بخش «ورود انبوه کالا و مشتری» (پاراگراف + ۵ دکمه پیوندی با استایل درون‌خطی یکسان: چهار دانلود از samples.php و پیوند ویزارد ورود هسته دولیبار `/imports/import.php?step=1` — برچسب: هسته دولیبار)؛ پاراگراف پایانی نشانی صفحه‌ها.

**حالت‌ها:** هر ردیف سه‌حالته ok/warn/bad است و متن توضیح/راه‌حل با حالت عوض می‌شود. فرم ثبت دامنه فقط در وضعیت not-recorded، فرم انتقال فقط در mismatch و فرم ساخت پوشه فقط وقتی پوشه آماده نیست رندر می‌شود. حالت بارگذاری/اسکلت ندارد؛ خطای صفحه‌ای ندارد (همه‌چیز در ردیف‌ها خلاصه می‌شود).

**فرم‌ها (همه POST + توکن دولیبار `token`):** `action=fix_domain_register` و `action=fix_domain_transfer` (هر دو با چک‌باکس `confirm_transfer=yes`)، `action=fix_backup_dir`.

### ۲) پشتیبان — admin/backup.php

**بلوک‌ها به ترتیب:** پاراگراف راهنما؛ هشدار ناهماهنگی دامنه `.anbaryar-alert.anbaryar-alert-danger` (شرطی)؛ هشدار حجم پوشه `.anbaryar-alert-warning` (شرطی، بالای ۱ گیگابایت)؛ **بلوک پیش‌نمایش بازیابی** (شرطی، فقط پس از restore_preview: جدول مقایسه ۶ ردیفی پشتیبان/نصب فعلی با ستون «متفاوت»، هشدار php-dump شرطی، هشدار بین‌نصبی شرطی، فرم اجرای بازیابی)؛ «پشتیبان تازه» (فرم create)؛ «بارگذاری پشتیبان» (فرم upload با فایل)؛ «پشتیبان‌های ثبت‌شده» (فهرست)؛ پاراگراف پایانی مسیر پوشه.

**حالت‌ها:** فهرست سه حالت دارد: جدول ثبت نیست (پیام مهاجرت ۰۰۳)، خالی («هنوز پشتیبانی ثبت نشده است.»)، یا جدول ردیف‌ها (فایل/اندازه/نوع/زمان جلالی/عملیات). ردیفِ فایلِ گمشده برچسب «(فایل نیست)» می‌گیرد و دکمه‌هایش حذف می‌شوند. دکمه‌های ساخت/بارگذاری وقتی عملیات لایسنس مجاز نیست `disabled` می‌شوند. نگه‌داری خودکار: فقط ۱۰ پشتیبان آخر می‌مانند (در پیام نتیجه گفته می‌شود).

**فرم‌ها و اکشن‌ها (همه POST + توکن، به‌جز دانلود):** `create` (بدون فیلد)، `upload` (`backup_file` از نوع file با `accept=".zip"` و `enctype="multipart/form-data"`)، `restore_preview` (`id` پنهان — فقط پیش‌نمایش)، `restore_test` (`id` پنهان — آزمودن روی دیتابیس موقت)، `restore_apply` (`id` + چک‌باکس `confirm_restore=yes` + در ناهماهنگی `confirm_cross_install=yes`)، و دانلود GET با `action=download&id=<ردیف>&token=<توکن>`. گیت‌های سرور (checksum SHA-256، مسیر ناامن ZIP، گیت بین‌نصبی) در SPEC تعامل ثبت‌اند ولی دیداری نیستند؛ خروجی دیداری‌شان پیام رویداد است.

### ۳) به‌روزرسانی — admin/update.php

**بلوک‌ها:** جدول وضعیت ۳ ردیفی (نسخه نصب‌شده/کانال/آخرین به‌روزرسانی ثبت‌شده)؛ جدول «سابقه به‌روزرسانی» (شرطی؛ حداکثر ۵ رویداد از فایل JSONL: زمان/از نسخه/به نسخه)؛ سپس یکی از سه حالت کانال: (الف) کانال تنظیم نشده: پاراگراف؛ (ب) کانال هست: عنوان «بررسی نسخه تازه» + یکی از سه زیرحالت — خطای خواندن (`.anbaryar-alert-warning` با `role="alert"` + پاراگراف راهنما)، به‌روز است (`.anbaryar-alert-success` با `role="status"`)، نسخه تازه هست (هشدار + «یادداشت انتشار» شرطی + «اعمال به‌روزرسانی (از خط فرمان)» با بلوک `<pre dir="ltr">` دستور و پاراگراف توضیح آپدیتر)؛ پاراگراف پایانی (اعمال فقط از خط فرمان، D63).

**حالت‌ها و تعامل:** هیچ فرم و دکمه‌ای ندارد — صفحه کاملاً فقط‌خواندنی است. هدرهای `Cache-Control: no-store` دارد (در HTML دیده نمی‌شود).

### ۴) تغییرات نسخه — admin/changelog.php

**بلوک‌ها:** پاراگراف «نسخه نصب‌شده شما: **{{installed_version_fa}}**»؛ سپس یا پیام نبود فایل تغییرنگار (قرمز درون‌خطی) یا جریان بخش‌ها: برای هر `## ` یک `<h3 style="margin-top:28px;">` (بخش هم‌شماره با نسخه نصب‌شده pill سبز «نسخه نصب‌شده شما» می‌گیرد)، برای هر `### ` یک `<h4 style="margin:16px 0 6px;">` و برای هر `- ` یک `<li>` در `<ul style="margin:0;padding-right:20px;line-height:2;">`. متن از `anbaryar-installer/CHANGELOG.fa.md` خوانده و کامل escape می‌شود (هیچ HTML خامی از فایل به صفحه نمی‌رسد).

**حالت‌ها و تعامل:** فقط‌خواندنی، بدون فرم. اگر پوشه نصب‌کننده حذف شده باشد صفحه با همان سربرگ و پیام فارسی رندر می‌شود (صفحه سفید/خطای خام هرگز).

### ۵) نقش‌ها و روش ورود — admin/roles.php

**بلوک‌ها:** `<h2>` + پاراگراف معرفی؛ ناوبری تب‌ها؛ جدول وضعیت ۴ ردیفی (ماژول/زنجیره احراز هویت/OTP/کلید کاوه‌نگار — با سربرگ `<th>مورد/وضعیت/توضیح</th>` و همان الگوی check_row)؛ فرم «تعمیر» (`repair_auth`) با توضیح کناری؛ عنوان «نقش‌های پیش‌فرض» + جدول ۵ ردیفی نقش‌ها (نقش/توضیح/اعضا/دسترسی)؛ فرم «بازسازی نقش‌ها» (`rebuild_roles`)؛ عنوان «سپردن کاربر به نقش» + فرم (`assign_user`)؛ عنوان «روش ورود» + فرم (`save_login_method`)؛ پاراگراف نکته پایانی.

**پنج نقش (از `anbaryar_roles_definition()` در lib/roles.php):**

| کلید | نام | توضیح (عین سورس) | دسترسی |
|---|---|---|---|
| `owner` | مالک | همه دسترسی‌ها — صاحب فروشگاه و مدیر نصب. | همه (`rights: all`) |
| `accountant` | حسابدار | فاکتورها، بانک، مالیات و حاشیه سود؛ بدون دسترسی به کاربر و تنظیمات. | فهرست حق‌های فاکتور/بانک/مالیات و… |
| `warehouseman` | انباردار | کالا، انبار، ارسال و دریافت؛ بدون فاکتور، بانک و کاربر. | فهرست حق‌های کالا/انبار/ارسال و… |
| `marketer` | بازاریاب | مشتری، پیش‌فاکتور و سفارش؛ بدون بانک، انبار و کاربر. | فهرست حق‌های مشتری/پیش‌فاکتور/سفارش و… |
| `viewer` | مشاهده‌گر | فقط خواندن — هیچ ساخت، ویرایش و حذفی ندارد. | فقط حق‌های خواندن |

**حالت‌ها:** ستون اعضا خالی = «—» خاکستری؛ گروه ساخته‌نشده در ستون دسترسی = «ساخته نشده» (وگرنه «{{n}} حق» با ارقام فارسی). هر عضو یک فرم درون‌ردیفی `remove_user` با دکمه «برداشتن» و `confirm()` جاوااسکریپتی دارد.

**فرم‌ها (همه POST به خود صفحه + توکن):** `repair_auth`، `rebuild_roles`، `remove_user` (`user_id` و `role_key` پنهان)، `assign_user` (selectهای `user_id` و `role_key` هر دو required)، `save_login_method` (چک‌باکس `otp_enabled=1`، گذرواژه `sms_api_key` — همیشه خالی رندر می‌شود و کلید هرگز نمایش داده نمی‌شود، چک‌باکس `sms_api_key_clear=1`، متن `sms_sender`).

## حالت مشترک بدون دسترسی

هر پنج صفحه در ابتدای خود `if (!$user->admin) accessforbidden();` دارند؛ کاربر غیرمدیر صفحه خطای دسترسی هسته دولیبار را می‌بیند و هیچ‌کدام از بلوک‌های بالا رندر نمی‌شود.

## نقشه جای‌نگهدارها (۱۰۵ جای‌نگهدار یکتا در page.html)

### قاب و مشترک
| جای‌نگهدار | مبدأ |
|---|---|
| `{{csrf_token}}` | `newToken()` دولیبار — فیلد پنهان `token` همه فرم‌ها |
| `{{csrf_token_urlencoded}}` | `rawurlencode(newToken())` در href دانلود پشتیبان |
| `{{user_login}}` / `{{dolibarr_version}}` / `{{dolibarr_footer}}` | کاربر واردشده و نسخه/فوتر `llxHeader`/`llxFooter` هسته |
| `{{url_home}}` / `{{url_tools}}` / `{{url_user_card}}` / `{{url_logout}}` | نشانی‌های قاب هسته (وابسته به ماژول‌های فعال) |
| `{{icon_menu}}` / `{{icon_theme_toggle}}` / `{{icon_logout}}` | آیکن‌های تزریق‌شده پوسته/هسته |

### سلامت (health.php)
| جای‌نگهدار | مبدأ |
|---|---|
| `{{domain_status_label}}` / `{{domain_status_message}}` | `anbaryar_license_domain_status()` در lib/license.php: برچسب «می‌خواند/نمی‌خواند/ثبت نشده/خط فرمان» و پیام وضعیت |
| `{{current_domain}}` / `{{recorded_domain}}` | `anbaryar_current_domain()` و کلید `recorded` همان وضعیت |
| `{{license_edition}}` / `{{license_edition_label}}` / `{{license_version}}` | `anbaryar_license_info()`: ویرایش (`anbarin`/`pakhshin`)، برچسب فارسی‌اش و نسخه |
| `{{install_id_status}}` / `{{install_id_detail}}` / `{{installed_at_status}}` / `{{installed_at_jalali}}` | همان info؛ زمان با `anbaryar_admin_jalali_datetime()` |
| `{{php_status_label}}` / `{{php_version_detail}}` | `PHP_VERSION` و مقایسه با 8.1 |
| `{{extensions_status_label}}` / `{{extensions_detail}}` / `{{intl_status_label}}` / `{{intl_detail}}` | `extension_loaded()` برای فهرست افزونه‌های لازم + intl |
| `{{memory_status_label}}` | `ini_get('memory_limit')` |
| `{{disk_free_label}}` / `{{data_root}}` | `disk_free_space(DOL_DATA_ROOT)` با `anbaryar_admin_bytes()` و ثابت `DOL_DATA_ROOT` |
| `{{backup_dir}}` / `{{backup_dir_status_label}}` | `DOL_DATA_ROOT . '/anbaryar-backups'` و وضعیت بود/نبود و قابل‌نوشتن‌بودن |
| `{{install_lock_status_label}}` / `{{install_lock_detail}}` | بودن فایل `installmodules.lock` در پوشه داده |
| `{{db_name}}` / `{{db_tables_count}}` / `{{db_size_label}}` | `anbaryar_read_db_credentials()` و شمار/اندازه از information_schema؛ شمار با ارقام فارسی |
| `{{migrations_status_label}}` / `{{migrations_detail}}` | جدول `<پیشوند>anbaryar_migrations` (فهرست نسخه‌های انجام‌شده) |
| `{{cron_count_label}}` / `{{cron_last_run_detail}}` | جدول `<پیشوند>cronjob`: شمار کارها و آخرین اجرا (جلالی) |
| `{{sms_key_status_label}}` / `{{sms_key_detail}}` | ثابت `ANBARYAR_SMS_API_KEY` (فقط بود/نبود؛ مقدار هرگز چاپ نمی‌شود) |
| `{{modules_count_label}}` / `{{modules_detail}}` / `{{api_status_label}}` / `{{api_detail}}` | شمار ثابت‌های `MAIN_MODULE_%` روشن، انتظار ویرایش (۱۵/۳۰) و ثابت `MAIN_MODULE_API` |
| `{{role_groups_status_label}}` / `{{role_groups_detail}}` | بودن هر پنج گروه نقش با نام دقیق (`UserGroup::fetch`) |
| `{{update_channel_label}}` / `{{update_channel_detail}}` / `{{channel_version_label}}` / `{{channel_version_detail}}` | `license['update_url']`، اعتبارسنجی هاست (.ir/localhost) و `anbaryar_check_update()` در lib/update.php |

### پشتیبان (backup.php)
| جای‌نگهدار | مبدأ |
|---|---|
| `{{domain_mismatch_message}}` | پیام `anbaryar_license_domain_status()` در وضعیت mismatch |
| `{{backups_total_size}}` | `anbaryar_backup_total_size()` با `anbaryar_admin_bytes()` |
| `{{preview_filename}}` / `{{backup_id}}` | ردیف انتخاب‌شده جدول `<پیشوند>anbaryar_backups` |
| `{{preview_manifest_db_name}}` / `{{preview_manifest_version}}` / `{{preview_manifest_edition}}` / `{{preview_manifest_domain}}` / `{{preview_manifest_dump_method}}` / `{{preview_manifest_created_jalali}}` | `anbaryar_backup_read_manifest()` از manifest.json داخل ZIP؛ زمان با قالب جلالی |
| `{{current_db_name}}` / `{{current_version}}` / `{{current_edition}}` / `{{current_domain}}` | نصب فعلی: اعتبارنامه conf و `anbaryar_license_info()` |
| `{{backup_filename}}` / `{{backup_size_label}}` / `{{backup_type}}` / `{{backup_created_jalali}}` | ردیف‌های فهرست (filename/size_bytes با bytes/type/created_at با جلالی) |
| `{{backup_dir}}` | `DOL_DATA_ROOT . '/anbaryar-backups'` در پاراگراف پایانی |

### به‌روزرسانی و تغییرات (update.php / changelog.php)
| جای‌نگهدار | مبدأ |
|---|---|
| `{{current_version}}` | `license['version']` یا پیش‌فرض `1.0.0` (در پیش‌نمایش پشتیبان هم همین معنا) |
| `{{update_channel_label}}` | نشانی کانال یا «تنظیم نشده» |
| `{{last_update_label}}` / `{{last_update_detail}}` | آخرین رویداد فایل `anbaryar-update-history.jsonl` کنار ریشه اسناد |
| `{{history_at}}` / `{{history_from}}` / `{{history_to}}` | رویدادهای همان فایل (حداکثر ۵، تازه‌ترین اول) |
| `{{update_check_error}}` / `{{new_version}}` / `{{release_notes_fa}}` | `anbaryar_check_update()`: خطا یا manifest کانال (version و release_notes_fa) |
| `{{dol_document_root}}` | ثابت `DOL_DOCUMENT_ROOT` در دستور خط فرمان |
| `{{installed_version_fa}}` | ثابت `ANBARYAR_VERSION` با ارقام فارسی (`anbaryar_fa_digits`) |
| `{{changelog_version_heading}}` / `{{changelog_group_heading}}` / `{{changelog_item}}` | سطرهای `## `/`### `/`- ` فایل `anbaryar-installer/CHANGELOG.fa.md` (escape‌شده) |

### نقش‌ها (roles.php)
| جای‌نگهدار | مبدأ |
|---|---|
| `{{module_status_label}}` / `{{module_status_detail}}` | `isModEnabled('anbaryar')` |
| `{{auth_chain_label}}` / `{{auth_chain_detail}}` | `anbaryar_auth_mode_status()` در lib/auth.php |
| `{{otp_status_label}}` / `{{otp_status_detail}}` | `anbaryar_otp_enabled()` در lib/otp.php |
| `{{sms_key_status_label}}` / `{{sms_key_status_detail}}` | `anbaryar_sms_is_placeholder(ANBARYAR_SMS_API_KEY)` در lib/sms.php |
| `{{role_name}}` / `{{role_desc}}` / `{{role_key}}` | `anbaryar_roles_definition()` در lib/roles.php |
| `{{role_rights_label}}` | شمار حق‌های گروه (`anbaryar_role_right_count()`) با ارقام فارسی، یا «ساخته نشده» |
| `{{member_label}}` / `{{member_user_id}}` | `anbaryar_role_members()`: login + نام کامل و rowid کاربر |
| `{{option_user_id}}` / `{{option_user_label}}` | کاربران فعال (`statut = 1`) برای select سپردن |
| `{{sms_api_key_placeholder}}` / `{{sms_sender_placeholder}}` | متن راهنمای ورودی‌ها بر اساس تنظیم‌بودن کلید/خط (مقدار کلید هرگز در placeholder هم نمی‌آید؛ خط ارسالِ تنظیم‌شده در placeholder دیده می‌شود) |

## جدول کامل منوهای ماژول

مبدأ: آرایه `$this->menu` در `core/modules/modAnbaryar.class.php` (خط‌های ۱۸۴ تا ۶۷۳). **۲۹ آیتم: ۱ منوی بالا + ۲۸ منوی چپ.** شرط فعال‌بودن همه یکسان است: `isModEnabled("anbaryar")`؛ `target` همه خالی و `mainmenu` همه `anbaryar` است. ستون «شرط دسترسی» عین عبارت `perms` سورس است (کوتاه‌شده خوانا: admin = ‏`$user->admin`).

| # | نوع | عنوان | leftmenu | URL | شرط دسترسی |
|---|---|---|---|---|---|
| ۱ | بالا (top) | انباریار | — (fk_menu=0) | `/anbaryar/index.php?mainmenu=anbaryar&leftmenu=anbaryar_dashboard` | admin یا حق facture/creer یا facture/lire یا stock/lire |
| ۲ | چپ | پیشخوان | `anbaryar_dashboard` | `/anbaryar/index.php?mainmenu=anbaryar&leftmenu=anbaryar_dashboard` | admin یا facture/lire یا stock/lire |
| ۳ | چپ | فاکتور جدید | `anbaryar_invoice` | `/anbaryar/credit/new-invoice.php?mainmenu=anbaryar&leftmenu=anbaryar_invoice` | admin یا facture/creer |
| ۴ | چپ | مانده مشتری | `anbaryar_balance` | `/anbaryar/credit/balance.php?mainmenu=anbaryar&leftmenu=anbaryar_balance` | admin یا facture/lire |
| ۵ | چپ | گزارش سررسید و مانده | `anbaryar_report` | `/anbaryar/credit/report.php?mainmenu=anbaryar&leftmenu=anbaryar_report` | admin یا facture/lire |
| ۶ | چپ | گروه‌های قیمت | `anbaryar_groups` | `/anbaryar/credit/groups.php?mainmenu=anbaryar&leftmenu=anbaryar_groups` | admin |
| ۷ | چپ | درخواست‌های افزایش اعتبار | `anbaryar_requests` | `/anbaryar/credit/requests.php?mainmenu=anbaryar&leftmenu=anbaryar_requests` | admin |
| ۸ | چپ | تاریخچه موجودی | `anbaryar_stocklog` | `/anbaryar/stock/history.php?mainmenu=anbaryar&leftmenu=anbaryar_stocklog` | admin |
| ۹ | چپ | گزارش انقضای لات‌ها | `anbaryar_expiry` | `/anbaryar/reports/expiry.php?mainmenu=anbaryar&leftmenu=anbaryar_expiry` | admin |
| ۱۰ | چپ | گزارش‌ها | `anbaryar_reports` | `/anbaryar/reports/index.php?mainmenu=anbaryar&leftmenu=anbaryar_reports` | admin |
| ۱۱ | چپ (زیر «گزارش‌ها») | ارزش موجودی | `anbaryar_report_invvalue` | `/anbaryar/reports/inventory-value.php?mainmenu=anbaryar&leftmenu=anbaryar_report_invvalue` | admin |
| ۱۲ | چپ (زیر «گزارش‌ها») | پرفروش‌ترین‌ها | `anbaryar_report_bestsellers` | `/anbaryar/reports/best-sellers.php?mainmenu=anbaryar&leftmenu=anbaryar_report_bestsellers` | admin |
| ۱۳ | چپ (زیر «گزارش‌ها») | کالاهای کم‌گردش | `anbaryar_report_slowmoving` | `/anbaryar/reports/slow-moving.php?mainmenu=anbaryar&leftmenu=anbaryar_report_slowmoving` | admin |
| ۱۴ | چپ (زیر «گزارش‌ها») | سود کالا و مشتری | `anbaryar_report_profit` | `/anbaryar/reports/profit.php?mainmenu=anbaryar&leftmenu=anbaryar_report_profit` | admin |
| ۱۵ | چپ | چاپ لیبل کالا | `anbaryar_labels` | `/anbaryar/stock/labels.php?mainmenu=anbaryar&leftmenu=anbaryar_labels` | admin |
| ۱۶ | چپ | کم‌موجودی‌ها | `anbaryar_low_stock` | `/anbaryar/stock/low-stock.php?mainmenu=anbaryar&leftmenu=anbaryar_low_stock` | admin یا facture/lire یا stock/lire |
| ۱۷ | چپ | ظاهر و رنگبندی | `anbaryar_appearance` | `/anbaryar/admin/appearance.php?mainmenu=anbaryar&leftmenu=anbaryar_appearance` | admin |
| ۱۸ | چپ | سلامت سیستم | `anbaryar_health` | `/anbaryar/admin/health.php?mainmenu=anbaryar&leftmenu=anbaryar_health` | admin |
| ۱۹ | چپ | پشتیبان | `anbaryar_backup` | `/anbaryar/admin/backup.php?mainmenu=anbaryar&leftmenu=anbaryar_backup` | admin |
| ۲۰ | چپ | به‌روزرسانی | `anbaryar_update` | `/anbaryar/admin/update.php?mainmenu=anbaryar&leftmenu=anbaryar_update` | admin |
| ۲۱ | چپ | تغییرات نسخه | `anbaryar_changelog` | `/anbaryar/admin/changelog.php?mainmenu=anbaryar&leftmenu=anbaryar_changelog` | admin |
| ۲۲ | چپ | نقش‌ها و روش ورود | `anbaryar_roles` | `/anbaryar/admin/roles.php?mainmenu=anbaryar&leftmenu=anbaryar_roles` | admin |
| ۲۳ | چپ | تنظیمات پیامک | `anbaryar_sms` | `/anbaryar/admin/sms.php?mainmenu=anbaryar&leftmenu=anbaryar_sms` | admin |
| ۲۴ | چپ | گزارش پیامک‌ها | `anbaryar_sms_log` | `/anbaryar/admin/sms-log.php?mainmenu=anbaryar&leftmenu=anbaryar_sms_log` | admin |
| ۲۵ | چپ | سبدهای رهاشده | `anbaryar_abandoned` | `/anbaryar/admin/abandoned_carts.php?mainmenu=anbaryar&leftmenu=anbaryar_abandoned` | admin |
| ۲۶ | چپ | تنظیمات باشگاه | `anbaryar_club` | `/anbaryar/admin/customer_club.php?mainmenu=anbaryar&leftmenu=anbaryar_club` | admin یا حق `anbaryar->admin` |
| ۲۷ | چپ | فهرست باشگاه | `anbaryar_club_list` | `/anbaryar/admin/customer_club_list.php?mainmenu=anbaryar&leftmenu=anbaryar_club_list` | admin یا حق `anbaryar->admin` |
| ۲۸ | چپ | تعدیل امتیاز | `anbaryar_club_adjust` | `/anbaryar/admin/customer_club_adjust.php?mainmenu=anbaryar&leftmenu=anbaryar_club_adjust` | admin یا حق `anbaryar->admin` |
| ۲۹ | چپ | تنظیمات یادآوری سبد | `anbaryar_cart_settings` | `/anbaryar/admin/cart_reminder_settings.php?mainmenu=anbaryar&leftmenu=anbaryar_cart_settings` | admin |

نکته: صفحه پیکربندی ماژول در دولیبار (`config_page_url` توصیف‌گر) `roles.php@anbaryar` است. چهار آیتم ۱۱ تا ۱۴ در سورس با `fk_menu` گره‌خورده به «گزارش‌ها» تعریف شده‌اند و در سایدبار زیر همان گروه (`.menu_contenu`) می‌نشینند.

## بدون صفحه دیداری — admin/samples.php

`admin/samples.php` (۶۸ خط) **هیچ صفحه دیداری ندارد**: نقطه دانلود فایل است. فقط مدیر؛ پارامتر GET به نام `f` با سفیدفهرست چهار کلید — `products` ← ‏`products-fa.csv`، `prices` ← ‏`prices-fa.csv`، `customers` ← ‏`customers-fa.csv`، `stock` ← ‏`stock-fa.csv` — و پاسخ `text/csv` با `Content-Disposition: attachment`. کلید نامعتبر: متن ساده فارسی با کد ۴۰۰؛ فایل پیدا نشود: متن ساده فارسی با کد ۴۰۴. تنها سطح دیداری آن در محصول، چهار دکمه دانلود در بخش «ورود انبوه» صفحه سلامت است (در page.html همین بسته، صفحه ۱).

## قیود

- **جهت و زبان:** `dir="rtl"` و `lang="fa"` روی `<html>` (قاب دولیبار)؛ همه متن‌ها فارسی؛ شمارها و اندازه‌ها با ارقام فارسی (`anbaryar_fa_digits` و `anbaryar_admin_bytes`) و زمان‌ها جلالی (`anbaryar_admin_jalali_datetime`: قالب `YYYY/MM/DD — HH:MM`).
- **موبایل:** در ۳۹۰px نباید اسکرول افقی باشد؛ ناوبری تب‌ها در موبایل نوار اسکرول‌خور افقی می‌شود (بلوک ۵ section.css) و هدف لمسی تب‌ها حداقل ۴۴px است.
- **دارک‌مود:** فقط با `html[data-anbaryar-theme="dark"]`؛ پالت تیره یزدینا (بوم ‎#262631، کارت/سایدبار ‎#353542، برجسته ‎#414150–#4F4D54، منوی فعال ‎#0060FF، فیروزه‌ای ‎#0DCAF0).
- **پالت روشن پیش‌فرض:** ویکسی — primary ‎#7367F0، ‏primary-dark ‎#685dd8.
- **وابستگی خارجی:** صفر؛ هیچ URL خارجی در این صفحه‌ها نیست (خود صفحه سلامت همین را برای کل کد ماژول می‌سنجد).
- **توکن‌ها:** همه فرم‌ها و حتی دانلود GET فیلد/پارامتر `token` دولیبار را دارند — در بازنویسی حذف نشوند.

## اسکرین‌شات‌ها و کمبودها

پوشه `screenshots/` پنج فایل از تور ۲ دسامبر ۲۰۲۶ دارد (روشن، دسکتاپ، نصب آزمایشی): `20-admin-health.png`، `21-admin-backup.png`، `22-admin-update.png`، `23-admin-changelog.png`، `24-admin-roles.png`. **اسکرین‌شات دارک و موبایل هیچ‌کدام از پنج صفحه وجود ندارد** و نمای حالت‌های شرطی (پیش‌نمایش بازیابی، نسخه تازه در کانال، فهرست پر پشتیبان) هم در تور نیست؛ این حالت‌ها فقط از روی سورس استخراج شده‌اند و نباید برایشان نما حدس زده شود.

شکاف‌های دیگر:
- قاب دولیبار در page.html اسکلتی است (نوبار کوتاه‌شده و فقط آیتم‌های مدیریتی سایدبار)؛ قاب کامل و هر ۲۸ آیتم منو در بسته پایلوت داشبورد و جدول منوی همین SPEC هست.
- متن واقعی CHANGELOG.fa.md در بسته نیامده است (فایل بیرون ماژول، در پوشه نصب‌کننده روی هاست است و محتوایش نسخه‌به‌نسخه عوض می‌شود)؛ فقط الگوی رندرش استخراج شده.
- فهرست حق‌های تکی هر نقش (ده‌ها ردیف در lib/roles.php) در صفحه نمایش داده نمی‌شود — صفحه فقط شمار حق‌ها را نشان می‌دهد؛ پس در استخراج هم فقط شمار آمده است.

## درباره section.css

`section.css` شش بلوک مبدأدار دارد: **بلوک ۱** سبک درون‌خطی تابع `anbaryar_admin_tabs()` در `_anbaryar_admin.php` (ناوبری تب‌ها + سلول‌های ردیف بررسی)؛ **بلوک ۲** بازه ۷۵۳–۸۳۵ پوسته (pillهای وضعیت و `.anbaryar-alert-*`)؛ **بلوک ۳** بازه ۲۴۱۷–۲۵۲۰ (ناوبری مدیریت داخل قاب + موبایلش)؛ **بلوک ۴** بازه ۶۲۶۳–۶۲۷۹ (دارک‌مود تب فعال/هاور)؛ **بلوک ۵** بازه ۶۸۴۰–۶۸۶۳ (موبایل انتهای فایل)؛ **بلوک ۶** فهرست مرجع سبک‌های درون‌خطی خود صفحه‌ها. این صفحه‌ها CSS اختصاصی جدا ندارند؛ بقیه سبکشان (جدول‌های `noborder`، دکمه‌های `.button`، عنوان‌ها) از هسته دولیبار و بخش‌های عمومی پوسته می‌آید که در بسته پایلوت داشبورد پوشش داده شده است.
