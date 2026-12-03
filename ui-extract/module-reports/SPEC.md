# مشخصات صفحه‌های گزارش‌ها — ماژول انباریار — SPEC (بسته module-reports)

## هدف بسته

هفت صفحه گزارش مدیریتی ماژول انباریار (فهرست گزارش‌ها + شش گزارش) برای بازنویسی UI/UX: همه فقط برای مدیر، همه داخل قاب دولیبار (`llxHeader`/`llxFooter`) با کلاس بدنه `mod-stock page-anbaryar-reports` و سبک مشترک `anbaryar_credit_styles()`. در `page.html` هر هفت صفحه با کامنت بنر جدا پشت سر هم آمده‌اند؛ قاب پوسته (نوبار/سایدبار) تکرار نشده و در بسته پایلوت داشبورد مستند است.

## مبدأ در سورس (شاخه p1/installer، سرشاخه 07fd7fed)

| نقش | مسیر و تعداد خط |
|---|---|
| فهرست گزارش‌ها | `htdocs/anbaryar/reports/index.php` (۶۷ خط) |
| انقضای لات‌ها | `htdocs/anbaryar/reports/expiry.php` (۱۶۴ خط) |
| ارزش موجودی | `htdocs/anbaryar/reports/inventory-value.php` (۱۵۱ خط) |
| پرفروش‌ترین‌ها | `htdocs/anbaryar/reports/best-sellers.php` (۱۵۲ خط) |
| کالاهای کم‌گردش | `htdocs/anbaryar/reports/slow-moving.php` (۱۱۶ خط) |
| سود ناخالص | `htdocs/anbaryar/reports/profit.php` (۱۹۳ خط) |
| عملکرد بازاریاب | `htdocs/anbaryar/reports/marketers.php` (۱۰۶ خط) |
| داده‌ها و ناوبری گزارش‌ها | `htdocs/anbaryar/lib/reports.php` (۶۲۳ خط) — تابع ناوبری `anbaryar_reports_nav` در خط‌های ۱۵۵–۱۶۹ همین فایل است (نه `_credit_head.php`)؛ رندر نهایی با `anbaryar_module_nav_render` در `credit/_credit_head.php` (کلاس `anbaryar-credit-nav`) |
| ناوبری اصلی ماژول (فقط صفحه فهرست) | `anbaryar_credit_nav('reports')` در `htdocs/anbaryar/credit/_credit_head.php` (۲۳۲ خط) |
| سبک مشترک بدنه | `anbaryar_credit_styles()` در `htdocs/anbaryar/credit/_credit_head.php` + توکن‌های تم از `lib/theme.php` |
| پوسته | `htdocs/anbaryar/css/anbaryar-shell.css` (۶٬۸۶۳ خط) |

قرارداد مشترک داده (از سربرگ `lib/reports.php`): فقط فاکتورهای تأییدشده/بسته‌شده (`fk_statut IN (1,2)`)؛ ارزش موجودی/خوابیده = موجودی × میانگین قیمت خرید (pmp)؛ پرفروش‌ترین‌ها و بازاریاب: مبلغ = `SUM(total_ttc)` با مالیات؛ سود: درآمد = `SUM(total_ht)`. همه مرزهای بازه و شمارش روزها در PHP ساخته می‌شوند (ساعت پایگاه‌داده UTC است). خروجی CSV همه گزارش‌ها با پارامتر `export=csv` (نه `action`، تا گارد CSRF دولیبار رد نکند)، با BOM در مسیر مشترک `anbaryar_reports_csv_send` و خنثی‌سازی فرمول `anbaryar_reports_csv_safe`.

ناوبری گزارش‌ها (`anbaryar_reports_nav`) — ۷ پیوند به ترتیب: گزارش‌ها (index)، انقضای لات‌ها، ارزش موجودی، پرفروش‌ترین‌ها، کالاهای کم‌گردش، سود کالا و مشتری، عملکرد بازاریاب. صفحه جاری کلاس `anbaryar-credit-navlink active` و `aria-current="page"` می‌گیرد.

---

## ۱) فهرست گزارش‌ها — `reports/index.php`

- **بلوک‌ها به ترتیب:** عنوان `h2` «گزارش‌ها» ← زیرعنوان `.anbaryar-muted` ← ناوبری اصلی ماژول `anbaryar_credit_nav('reports')` (۷ پیوند؛ «گزارش‌ها» فعال) ← شبکه `.anbaryar-reports-grid` با ۶ کارت `.anbaryar-card.anbaryar-report-card` (عنوان `.anbaryar-report-card-title` + توضیح `.anbaryar-report-card-desc` + دکمه «مشاهده» ‎`.anbaryar-btn.anbaryar-btn-primary` در `.anbaryar-report-card-actions`).
- **کارت‌ها:** انقضای لات‌ها، ارزش موجودی، پرفروش‌ترین‌ها، کالاهای کم‌گردش، سود ناخالص، سررسید و مانده مشتریان (کارت ششم به `credit/report.php` می‌رود، بیرون پوشه reports). **کارت عملکرد بازاریاب در فهرست نیست** — فقط در ناوبری گزارش‌ها و منوی ماژول است؛ این ناهماهنگی عین سورس است و بازنویس نباید آن را «اصلاح» کند مگر با دستور جدا.
- **حالت‌ها:** خالی/خطا ندارد (فهرست ثابت از آرایه `$cards` در خود فایل). فرم ندارد.

## ۲) انقضای لات‌ها — `reports/expiry.php`

- **هدف:** لات‌های دارای موجودی با انقضای گذشته یا تا آستانه انتخابی (۳۰/۶۰/۹۰ روز، پیش‌فرض ۹۰). داده: `anbaryar_reports_expiring_lots($db, $maxDays, $warehouseId)` در `lib/reports.php`.
- **بلوک‌ها:** `h2` + زیرعنوان (مبنای ارزش) ← `anbaryar_reports_nav('expiry')` ← فرم فیلتر GET ← جدول یا کارت خالی.
- **فرم:** `method="GET"`، ‏`action` به خود صفحه؛ سبک درون‌خطی فرم عین سورس (`display:flex;gap:8px;...`). فیلدها: `select[name=days]#days.anbaryar-input` (گزینه‌ها «تا ۳۰/۶۰/۹۰ روز آینده»)، `select[name=warehouse]#warehouse.anbaryar-input` (گزینه ۰ = همه انبارها + هر انبار از جدول `entrepot`)، دکمه submit «نمایش» (primary)، پیوند «خروجی CSV» (secondary) با پارامترهای فعلی + `export=csv`.
- **جدول:** `.anbaryar-table.anbaryar-cards-table` در کارت با `overflow-x:auto`؛ ستون‌ها: کالا (برچسب پررنگ + مرجع در `.anbaryar-muted`)، لات/سری ساخت (خالی = «—»)، انبار (خالی = «—»)، موجودی لات، تاریخ انقضا (جلالی)، روزهای مانده («X روز گذشته» / «امروز» / «X روز مانده»)، ارزش. **رنگ ردیف درون‌خطی و جزو قرارداد است:** `days_left < 30` ←‏ `#fdecec`؛ ‏`< 60` ←‏ `#fff4d6`؛ وگرنه `#f3f4f6` (تابع `anbaryar_expiry_row_style` در خود فایل).
- **حالت خالی:** کارت با متن «لاتی تا {{days_fa}} روز آینده منقضی نمی‌شود.»

## ۳) ارزش موجودی — `reports/inventory-value.php`

- **هدف:** ارزش موجودی به‌تفکیک انبار و دسته + جزئیات کالا × انبار. داده: `anbaryar_reports_inventory_value($db)`.
- **بلوک‌ها:** `h2` + زیرعنوان مبنا ← ناوبری `('inventory-value')` ← ردیف دکمه‌ها (CSV + دکمه `button` با `onclick="window.print()"` — قلاب چاپ عین سورس) ← سه کارت KPI (جمع کل ارزش / شمار کالای دارای موجودی / شمار انبار) ← `h3` تفکیک انبار (جدول + ردیف «جمع کل» پررنگ) ← `h3` تفکیک دسته (جدول + پانوشت دوباره‌شماری) ← `h3` جزئیات کالا × انبار ← پانوشت شرطی کالاهای بدون pmp.
- **فرم ندارد.** KPIها: `.anbaryar-kpi-big` داخل کارت‌های flex با `min-width:200px` (سبک درون‌خطی).
- **حالت‌ها:** خالی کلی: «موجودی قابل ارزش‌گذاری نیست؛ هیچ کالایی موجودی مثبت ندارد.» — خالی دسته (جداگانه): «کالای دارای موجودی در هیچ دسته‌ای نیست.» — پانوشت دسته ثابت است: «کالای عضو چند دسته در هر دسته حساب شده است؛ جمع کل گزارش، جدول انبارهاست.» — پانوشت شرطی: «{{no_pmp_count}} کالا میانگین قیمت خرید ندارند و ارزششان صفر حساب شده است.»

## ۴) پرفروش‌ترین‌ها — `reports/best-sellers.php`

- **هدف:** پرفروش‌ترین کالاها در بازه شمسی با تعداد، مبلغ فروش با مالیات و نمودار میله‌ای درون‌خطی. داده: `anbaryar_reports_range($_GET)` + `anbaryar_reports_best_sellers(..., 51)` — سقف نمایشی ۵۰؛ ردیف ۵۱ام فقط پرچم سقف است.
- **بلوک‌ها:** `h2` + زیرعنوان بازه («بازه: {{range_from_jalali}} تا {{range_to_jalali}}») ← بنر شرطی تاریخ نامعتبر ← ناوبری `('best-sellers')` ← فرم بازه ← پیام شرطی سقف ۵۰ ← جدول.
- **فرم GET:** `select[name=preset]#preset` (last30 «۳۰ روز گذشته» / month «ماه جاری شمسی» / year «سال جاری شمسی» / all «همه»؛ گزینه `custom` «بازه سفارشی» فقط وقتی بازه سفارشی فعال است اضافه می‌شود)، `input[name=jfrom]#jfrom` و `input[name=jto]#jto` (متنی، `style="width:140px"`، جای‌نگهدار نمونه با سال جلالی جاری)، `select[name=sort]#sort` (amount «مبلغ فروش» / qty «تعداد»)، submit «نمایش»، پیوند CSV (با `query_base`)، دکمه چاپ `onclick="window.print()"`.
- **جدول:** رتبه (ارقام فارسی)، کالا (برچسب؛ خالی = «(کالای حذف‌شده)»)، تعداد، مبلغ، نمودار: دو `div` تو در تو با سبک درون‌خطی — بیرونی `background:#f3f4f6` و میله `width:{{bar_pct}}%;height:14px;background:#7367f0` (درصد نسبت به بیشینه بر اساس کلید مرتب‌سازی).
- **حالت‌ها:** بنر تاریخ نامعتبر: کارت با `border-right:4px solid #ff9f43;background:#fff8ec` و `role="alert"` (متن دقیق در page.html). خالی: «در این بازه فروشی ثبت نشده است.» + دکمه «بازگشت به بازه پیش‌فرض». سقف: پاراگراف `.anbaryar-muted` «فقط ۵۰ کالای اول نشان داده شد…».

## ۵) کالاهای کم‌گردش — `reports/slow-moving.php`

- **هدف:** کالاهای دارای موجودی که دست‌کم به‌اندازه آستانه (۳۰/۶۰/۹۰/۱۸۰ روز، پیش‌فرض ۹۰) نفروخته‌اند یا هرگز نفروخته‌اند. داده: `anbaryar_reports_slow_moving($db, $days)`. خروجی CSV این صفحه هدرها را خودش دستی می‌فرستد (نه `anbaryar_reports_csv_send`).
- **بلوک‌ها:** `h2` + زیرعنوان ← ناوبری `('slow-moving')` ← فرم ← دو کارت KPI (جمع ارزش خوابیده / شمار کالاهای کم‌گردش) ← جدول.
- **فرم GET:** `select[name=days]#days` (در page.html برای یکتایی id در فایل تجمیعی `days-slow` شده است — **در سورس id دقیقاً `days` است**؛ بازنویس هنگام برگرداندن هر صفحه جدا، id سورس را نگه دارد)، submit «نمایش»، CSV، چاپ.
- **جدول:** کالا، موجودی، ارزش خوابیده، آخرین فروش (جلالی یا «فروش نداشته»)، روزهای از آخرین فروش (یا «—»). **ردیف هرگزنفروخته** سبک درون‌خطی `background:#fdecec` می‌گیرد.
- **حالت خالی:** «کالای کم‌گردشی در این آستانه نیست.» (در این حالت KPIها هم رندر نمی‌شوند.)

## ۶) سود ناخالص — `reports/profit.php`

- **هدف:** سود ناخالص هر کالا و هر مشتری از فاکتورهای تأییدشده؛ مبنا در زیرعنوان شفاف است: فروش بدون مالیات − بهای ثبت‌شده روی ردیف فاکتور، و برای ردیف بدون بها، pmp فعلی کالا. داده: `anbaryar_reports_profit($db, $from, $to)`. CSV هر دو بخش را در یک فایل با ردیف عنوان بخش می‌آورد.
- **بلوک‌ها:** `h2` + زیرعنوان مبنا و بازه ← بنر شرطی تاریخ نامعتبر (عین پرفروش‌ترین‌ها) ← ناوبری `('profit')` ← فرم بازه (preset/jfrom/jto + نمایش + CSV + چاپ؛ **فیلد مرتب‌سازی ندارد**) ← سه کارت KPI (فروش بدون مالیات / بهای خرید / سود ناخالص کل) ← `h3` سود هر کالا ← `h3` سود هر مشتری.
- **جدول کالا:** کالا (نام از `anbaryar_profit_product_name`: «بدون کالا» برای ردیف بدون کالا، «(کالای حذف‌شده)» برای برچسب و مرجع خالی)، تعداد، فروش (بدون مالیات)، بها، سود ناخالص، حاشیه (یک رقم اعشار + «٪» یا «—»). **سلول سود منفی** سبک درون‌خطی `background:#fdecec` می‌گیرد (در هر دو جدول).
- **جدول مشتری:** مشتری (خالی = «—»)، شمار فاکتور، فروش (بدون مالیات)، سود ناخالص. (ستون بها در جدول مشتری صفحه نیست ولی در CSV هست.)
- **حالت خالی:** هر دو بخش خالی باشند: «در این بازه فاکتور تأییدشده‌ای نیست.» + بازگشت به بازه پیش‌فرض.

## ۷) عملکرد بازاریاب — `reports/marketers.php`

- **هدف:** هر بازاریاب چند فاکتور و چقدر فروش (با مالیات) در بازه؛ مبنای انتساب فیلد بازاریاب فاکتور (`commercial_id`). داده: `anbaryar_reports_marketers($db, $from, $to, $scope)` با دامنه مشتری کاربر از `anbaryar_user_customer_scope` در `lib/roles.php` (کاربر محدودشونده فقط فروش مشتریان خودش را می‌بیند؛ fail-closed).
- **بلوک‌ها:** `h2` + زیرعنوان بازه و مبنا ← بنر شرطی تاریخ نامعتبر ← ناوبری `('marketers')` ← فرم بازه ← جدول یا کارت خالی.
- **فرم GET:** preset/jfrom/jto عین دو گزارش بازه‌ای + **دو فیلد پنهان** `mainmenu=anbaryar` و `leftmenu=anbaryar_report_marketers` + submit «نمایش» + پیوند CSV (`export=csv` پیش از query_base). **دکمه چاپ ندارد.**
- **جدول — تفاوت ساختاری مهم:** کلاس `noborder` هسته دولیبار با `style="width:100%;border-collapse:collapse;"` و سلول‌های `style="padding:8px;"` (سربرگ‌ها هم `text-align:right;padding:8px`)؛ **نه** `anbaryar-table`/`anbaryar-cards-table` و **بدون `data-label`** — پس در موبایل به کارت تبدیل نمی‌شود و فقط `overflow-x:auto` کارت والد نجاتش می‌دهد. ستون‌ها: بازاریاب (نام نمایشی)، شمار فاکتور، فروش با مالیات (تومان). نام کاربری (`login`) فقط در CSV هست.
- **حالت خالی:** پاراگراف `.anbaryar-muted` داخل کارت: «در این بازه فاکتور تأییدشده‌ای با بازاریاب ثبت‌شده نیست. یک فاکتور با فیلد «بازاریاب» صادر کنید یا بازه را عوض کنید.»
- **نقص سورس (عیناً ثبت می‌شود):** در ۱۰۶ خط فایل، پس از جدول `llxFooter()` و `$db->close()` دیده نمی‌شود؛ بازنویس چیزی اضافه نکند مگر با دستور جدا.

---

## حالت‌های مشترک

- **خالی:** هر گزارش متن خالی دقیق خودش را دارد (بالا)؛ هیچ‌کدام اسکلت/placeholder مشترک ندارند.
- **بارگذاری:** وجود ندارد؛ همه صفحه‌ها کامل سمت سرور رندر می‌شوند.
- **خطا:** خطای اختصاصی صفحه‌ها فقط بنر «تاریخ نامعتبر» (بازه‌ای‌ها) است؛ خطای پایگاه‌داده بنر جدا ندارد و به رفتار هسته دولیبار می‌رسد.
- **بدون دسترسی:** گارد یکسان ابتدای هر هفت فایل: `if (!$user->admin) accessforbidden();` — کاربر غیرمدیر صفحه را اصلاً نمی‌بیند (حذف خاکستری/جزئی وجود ندارد؛ تنها استثنای دامنه، محدودیت مشتری بازاریاب است که در خود صفحه بازاریاب اعمال می‌شود ولی گارد مدیر همان است).

## تعامل‌ها و فرم‌ها (مشترک)

- همه فرم‌ها GET و بدون توکن CSRF عملیاتی‌اند؛ خروجی CSV با `export=csv` از همان URL می‌آید و دانلود فایل است، نه صفحه.
- چاپ: دکمه‌های `window.print()` در ارزش موجودی، پرفروش‌ترین‌ها، کم‌گردش و سود؛ بلوک `@media print` سبک مشترک (در section.css) ناوبری و دکمه‌ها را پنهان می‌کند. انقضا، فهرست و بازاریاب دکمه چاپ ندارند.
- قلاب JS تنها همین `onclick="window.print()"`ها و اسکریپت قفل فرم `anbaryarLockForm` در `anbaryar_credit_styles()` است (فقط برای فرم‌های دارای `data-anbaryar-lock`؛ هیچ‌کدام از فرم‌های این بسته آن صفت را ندارند).
- ورودی تاریخ جلالی، فیلد متنی ساده با قالب «سال/ماه/روز» است؛ هیچ datepicker یا وابستگی خارجی‌ای نیست.

## نقشه جای‌نگهدارها (page.html: ‏۸۹ نمونه، ۶۷ یکتا)

| جای‌نگهدار | مبدأ در PHP |
|---|---|
| `{{warehouse_id}}` / `{{warehouse_name}}` / `{{days}}` / `{{days_fa}}` | انقضا: `GETPOSTINT('days')`/`GETPOSTINT('warehouse')` و فهرست انبارها از کوئری `entrepot` در خود `expiry.php` |
| `{{lot_product_label}}` / `{{lot_product_ref}}` / `{{lot_batch}}` / `{{lot_warehouse}}` / `{{lot_qty}}` / `{{lot_expiry_jalali}}` / `{{lot_days_left_text}}` / `{{lot_value}}` | ردیف‌های `anbaryar_reports_expiring_lots()` در `lib/reports.php`؛ قالب‌بندی با `anbaryar_expiry_qty`/`anbaryar_expiry_days_text`/`anbaryar_credit_jalali_date`/`anbaryar_credit_format_amount` |
| `{{inv_total_value}}` / `{{inv_product_count}}` / `{{inv_warehouse_count}}` / `{{inv_total_qty}}` / `{{no_pmp_count}}` | `anbaryar_reports_inventory_value()`: کلیدهای `total`/`by_warehouse`/`no_pmp_count` و شمارش یکتای `fk_product` در خود صفحه |
| `{{wh_name}}` / `{{wh_products}}` / `{{wh_qty}}` / `{{wh_value}}` | ردیف‌های `by_warehouse` همان تابع |
| `{{cat_name}}` / `{{cat_products}}` / `{{cat_value}}` | ردیف‌های `by_category` همان تابع |
| `{{detail_label}}` / `{{detail_ref}}` / `{{detail_warehouse}}` / `{{detail_qty}}` / `{{detail_pmp}}` / `{{detail_value}}` | ردیف‌های `details` همان تابع |
| `{{range_from_jalali}}` / `{{range_to_jalali}}` / `{{query_base}}` / `{{jfrom}}` / `{{jto}}` / `{{jalali_year_fa}}` | مشترک بازه‌ای‌ها: `anbaryar_reports_range($_GET)` در `lib/reports.php` + `anbaryar_credit_jalali_date`؛ سال از `anbaryar_gregorian_to_jalali` در `lib/jalali.php`؛ `query_base` رشته preset/sort/jfrom/jto ساخته خود صفحه |
| `{{rank}}` / `{{bs_label}}` / `{{bs_ref}}` / `{{bs_qty}}` / `{{bs_amount}}` / `{{bar_pct}}` | `anbaryar_reports_best_sellers()`؛ درصد میله نسبت به بیشینه ستون مرتب‌سازی، محاسبه در خود `best-sellers.php` |
| `{{tied_value}}` / `{{slow_count}}` / `{{slow_label}}` / `{{slow_ref}}` / `{{slow_qty}}` / `{{slow_value}}` / `{{slow_last_sale}}` / `{{slow_days_since}}` | `anbaryar_reports_slow_moving()`؛ جمع ارزش خوابیده در خود `slow-moving.php` جمع می‌شود |
| `{{total_revenue}}` / `{{total_cost}}` / `{{total_profit}}` | کلید `total` از `anbaryar_reports_profit()` |
| `{{profit_product_name}}` / `{{profit_product_ref}}` / `{{profit_qty}}` / `{{profit_revenue}}` / `{{profit_cost}}` / `{{profit_amount}}` / `{{profit_margin}}` | ردیف‌های `by_product`؛ نام با `anbaryar_profit_product_name` و حاشیه با `anbaryar_profit_margin_text` در خود `profit.php` |
| `{{cust_name}}` / `{{cust_invoices}}` / `{{cust_revenue}}` / `{{cust_profit}}` | ردیف‌های `by_customer` از `anbaryar_reports_profit()` |
| `{{marketer_name}}` / `{{marketer_invoices}}` / `{{marketer_amount}}` | ردیف‌های `anbaryar_reports_marketers()` در `lib/reports.php` |

همه مبلغ‌ها با `anbaryar_credit_format_amount()` (تومان، ارقام فارسی) و همه تعداد/موجودی‌ها با `anbaryar_reports_qty()` یا `anbaryar_fa_digits()` قالب می‌شوند. پیشوند نشانی‌ها در سورس `DOL_URL_ROOT` است؛ در page.html ریشه `/` فرض شده.

## قیود

- **جهت و زبان:** `dir="rtl"` و `lang="fa"`؛ همه متن‌ها فارسی؛ اعداد با ارقام فارسی و `tabular-nums`.
- **تاریخ:** همه تاریخ‌های نمایشی جلالی‌اند؛ ورودی بازه هم جلالی متنی است و مرز میلادی فقط در PHP ساخته می‌شود.
- **موبایل 390px:** نباید اسکرول افقی صفحه باشد؛ جدول‌های `.anbaryar-cards-table` در ≤768px به کارت تبدیل می‌شوند و برچسب سلول از `data-label` می‌آید — پس `data-label`ها جزو قراردادند. استثنا: جدول بازاریاب `noborder` است و `data-label` ندارد (بالا ثبت شد).
- **دارک‌مود:** فقط با `html[data-anbaryar-theme="dark"]`؛ پالت تیره یزدینا (بوم ‎#262631، کارت/سایدبار ‎#353542، برجسته ‎#414150–#4F4D54، منوی فعال ‎#0060FF، فیروزه‌ای ‎#0DCAF0).
- **پالت روشن پیش‌فرض:** ویکسی — primary ‎#7367F0، ‏primary-dark ‎#685dd8. رنگ‌های درون‌خطی ردیف‌ها (`#fdecec`/`#fff4d6`/`#f3f4f6`) و میله نمودار (`#7367f0`) عین سورس‌اند و در دارک‌مود هم در سورس override ندارند.
- **وابستگی خارجی:** صفر؛ هیچ فونت/کتابخانه/نشانی خارجی در صفحه‌ها نیست.

## اسکرین‌شات‌ها و کمبودها

پوشه `screenshots/` از تور ۲ دسامبر ۲۰۲۶ شش فایل دارد: `13-reports.png` (فهرست)، `14-report-expiry.png`، `15-report-inventory-value.png`، `16-report-best-sellers.png`، `17-report-slow-moving.png`، `18-report-profit.png`. **برای گزارش عملکرد بازاریاب (marketers) اسکرین‌شات موجود نیست** — در تور گرفته نشده است. اسکرین‌شات دارک و موبایل هیچ‌کدام از صفحه‌ها هم وجود ندارد؛ گرفتنشان نیازمند هاست تست زنده است.

## درباره section.css

گزیده مبدأدار است، نه کل پوسته: توکن‌های روشن `css/anbaryar-shell.css` خط‌های ۹–۱۰۲ و دارک خط‌های ۱۰۳–۱۸۳، نازک‌سازی تب‌های ناوبری خط‌های ۲۴۱۴–۲۵۲۲ (GEMINI-MIN-2؛ شامل `.anbaryar-credit-nav` و نوار دکمه‌ای گزارش‌ها)، فهرست گزارش‌ها خط‌های ۲۸۹۲–۲۹۷۳ (`.anbaryar-reports-grid` و کارت گزارش)، دارک‌مود تب‌های گزارش خط‌های ۶۲۶۳–۶۲۷۹؛ به‌علاوه بازنویسی کامل سبک‌های درون‌خطی تابع `anbaryar_credit_styles()` در `credit/_credit_head.php` (کارت، دکمه، جدول، KPI، بنر، فرم، کارت‌جدول موبایل و چاپ). سبک‌های درون‌خطی خود صفحه‌ها (فرم‌های flex، رنگ ردیف‌ها، میله نمودار، KPIهای flex) CSS جدا ندارند و عین سورس داخل `page.html` مانده‌اند. بازه‌های حذف‌شده پوسته مربوط به صفحه‌های دیگرند؛ اگر بازنویس به قاعده‌ای ارجاع‌نشده برخورد کرد، مبدأش فایل کامل پوسته است.
