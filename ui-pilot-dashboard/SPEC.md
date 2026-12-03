# مشخصات صفحه پیشخوان انباریار — SPEC

## هدف صفحه

پیشخوان (داشبورد) ماژول انباریار در پنل دولیبار: نمای یک‌نگاهی مدیر/کاربر فروش از وضعیت امروز — فروش، موجودی، سررسیدهای اعتبار و موارد «نیازمند اقدام» — با چیدمان عین مرجع یزدینا (کارت YZD-UI-1) و توکن‌های ویکسی. کاربر از همین صفحه به ثبت فاکتور، گزارش‌ها و فهرست‌های عملیاتی می‌رسد.

## مبدأ در سورس (شاخه p1/installer، سرشاخه 07fd7fed)

| نقش | مسیر در ریپو |
|---|---|
| بدنه پیشخوان | `htdocs/anbaryar/index.php` (۴۵۷ خط؛ عنوان سربرگ فایل: «فاز ۲ VUEXY-EXACT») |
| قاب (هدر/فوتر) | `htdocs/main.inc.php` — توابع `llxHeader()`/`llxFooter()` هسته دولیبار؛ کلاس بدنه صفحه: `mod-admin page-anbaryar-dashboard` |
| پوسته قاب | `htdocs/anbaryar/css/anbaryar-shell.css` (۶٬۸۶۳ خط) + `htdocs/anbaryar/js/anbaryar-shell.js` |
| بارگذاری پوسته | نصب‌کننده در `anbaryar-installer/lib/activate.php` (گام ۵-ب‌۲) پیوند shell.css/js را به ثابت `MAIN_HTML_HEADER` دولیبار می‌افزاید |
| توکن‌های تم | `htdocs/anbaryar/lib/theme.php` — با قلاب `addHtmlHeader` در `htdocs/anbaryar/class/actions_anbaryar.class.php` به‌صورت `<style id="anbaryar-theme-tokens">` درون‌خطی تزریق می‌شود |
| سبک کامپوننت‌های بدنه | `htdocs/anbaryar/credit/_credit_head.php` — تابع `anbaryar_credit_styles()` (کارت، دکمه، جدول، pill، KPI) که صفحه پیشخوان صدا می‌زند |
| منوی سایدبار | `htdocs/anbaryar/core/modules/modAnbaryar.class.php` — آرایه `$this->menu` (۱ منوی بالا + ۲۳ آیتم چپ) |
| داده‌ها | توابع `anbaryar_dashboard_*` و `anbaryar_credit_*` در `htdocs/anbaryar/credit/_credit_head.php` و `htdocs/anbaryar/lib/` (roles.php، cheque_attention.php) |

نکته: پیشخوان، صفحه خانه دولیبار نیست؛ صفحه اختصاصی ماژول است (`/anbaryar/index.php`) که داخل همان قاب دولیبار رندر می‌شود.

## فهرست بلوک‌ها به ترتیب نمایش

### قاب (در همه صفحه‌های پنل ثابت است)
1. **نوبار بالا** — `header#id-top.side-nav-vert`: منوی افقی هسته دولیبار (`ul.tmenu`؛ آیتم فعال با `li.tmenusel`) + بلوک کاربر (`.login_block`): ابزارک‌های تزریق‌شده پوسته (دکمه منوی موبایل `.anbaryar-vx-mobile-btn` و سوئیچر دارک‌مود `#anbaryar-theme-toggle` در `.anbaryar-vx-nav-tools`)، نسخه دولیبار، نام کاربر، خروج.
2. **سایدبار** — `.side-nav > #id-left`: بلوک برند (`.anbaryar-vx-brand`، تزریق‌شده با JS پوسته)، جست‌وجوی منو (`.blockvmenusearch`)، منوی عمودی (`.vmenu`): هر آیتم یک `.blockvmenu > .menu_titre > a.vsmenu`؛ گروه «گزارش‌ها» زیرآیتم‌هایش را در `.menu_contenu` دارد؛ آیتم جاری با کلاس `anbaryar-current` (با JS پوسته بر اساس URL نشانه‌گذاری می‌شود). ۸ آیتم پایانی (ظاهر و رنگبندی تا گزارش پیامک‌ها) فقط برای مدیر دیده می‌شوند.
3. **محتوا** — `#id-right > .fiche` و فوتر نسخه دولیبار (`llxFooter`).

### بدنه پیشخوان (`.anbaryar-vx-dash.yzd-dash`)
1. **هیرو** — `section.yzd-dash-hero`: بج «نمای کلی امروز»، عنوان پیشخوان + تاریخ امروز (جلالی)، زیرعنوان ثابت، دو دکمه اقدام («ثبت فاکتور جدید» primary، «گزارش مانده و سررسید» secondary).
2. **ردیف توجه** — `#anbaryar-attention`: تا ۵ چیپ پیوندی `.yzd-dash-attention-chip` با نقطه وضعیت (`.yzd-dash-dot` با تون `is-success`/`is-warning`/`is-danger`/`is-info`):
   - `#tile-low-stock` کم‌موجودی — شرطی: فقط دامنه نامحدود
   - `#tile-due-today` سررسید امروز — زیرمتن سه‌حالته: سررسید گذشته (با مبلغ)، مانده امروز (با مبلغ)، یا «مشکلی نیست»
   - `#tile-pending-orders` سفارش‌های در انتظار تأیید
   - `#tile-purchase-orders` سفارش‌های خرید در راه — شرطی: فقط دامنه نامحدود
   - `#tile-cheque-attention` چک‌های نیازمند اقدام — شرطی: مدیر یا حق `facture/lire`؛ اگر خواندن داده ممکن نشود مقدار «نامشخص» و تون هشدار می‌گیرد
3. **کارت‌های KPI** — `section.yzd-dash-kpi-grid`: چهار کارت `.yzd-dash-kpi-card` (برچسب + پیوند «مشاهده» + عدد بزرگ `.anbaryar-kpi-big` + زیرنویس + مینی‌اسپارک‌لاین SVG):
   - `#kpi-sales-today` فروش امروز (زیرنویس: دیروز + درصد تغییر با فلش ▲/▼ و کلاس `yzd-dash-delta-up/down`؛ اسپارک‌لاین خطی ۷ روز)
   - `#kpi-sales-month` فروش ماه جاری جلالی (زیرنویس: ماه قبل؛ اسپارک‌لاین میله‌ای ۸ سطلی)
   - `#kpi-inventory` ارزش موجودی کل — شرطی: فقط دامنه نامحدود (زیرنویس: تعداد انبار؛ اسپارک‌لاین ناحیه‌ای ثابت)
   - `#kpi-credit` مانده نسیه کل (زیرنویس: شمار مشتریان از سقف گذشته + پیوند گزارش؛ اسپارک‌لاین میله‌ای ثابت)
4. **بدنه تحلیلی** — `.yzd-dash-analytics-grid`:
   - `#anbaryar-sales-chart` نمودار فروش ۳۰ روز اخیر: SVG ‏(۷۲۰×۱۹۲) با ۵ خط شبکه، ناحیه گرادیانی، خط روند، و برای هر روز یک ستون + نقطه + ناحیه کلیک‌پذیر؛ ردیف برچسب روزهای جلالی (هر پنجمین + آخری)؛ خط خوانش `#anbaryar-chart-readout`.
   - `#anbaryar-best-sellers` پرفروش‌ترین‌های ماه: جدول ۵ ردیفی (کالا/تعداد/مبلغ).
5. **جداول آخرین‌ها** — `.yzd-dash-two-col`:
   - `#anbaryar-recent-orders` آخرین سفارش‌ها: جدول ۵ ردیفی (مشتری/شماره سفارش/مبلغ/بج وضعیت/تاریخ جلالی)؛ بج وضعیت: پیش‌نویس `anbaryar-pill-warn`، لغوشده `anbaryar-pill-bad`، بقیه `anbaryar-pill-info`.
   - `#anbaryar-low-stock` کم‌موجودی‌ها — شرطی: فقط دامنه نامحدود: جدول حداکثر ۵ ردیفی (کالا + مرجع/موجودی فعلی برجسته هشدار/آستانه/دکمه «سفارش خرید بساز»).
6. **درخواست‌های افزایش اعتبار** — `#anbaryar-credit-requests` — شرطی: فقط مدیر: جدول درخواست‌های باز (مشتری/سقف درخواستی/دلیل/تاریخ جلالی).

## حالت‌ها

- **خالی:** هر جدول حالت خالی خودش را دارد و به‌جای جدول یک پاراگراف `.anbaryar-muted.yzd-dash-empty` می‌آید (متن دقیق هرکدام در کامنت‌های dashboard.html هست): پرفروش‌ترین‌ها «در این ماه هنوز فروشی ثبت نشده است.»، آخرین سفارش‌ها «هنوز سفارشی ثبت نشده است.»، کم‌موجودی‌ها «کالای کم‌موجودی نیست.»، درخواست‌ها «درخواست افزایش اعتبار بازی نیست.». نمودار وقتی داده فروش ۳۰ روزه خالی باشد اصلاً رندر نمی‌شود. چیپ‌های توجه در حالت سالم زیرمتن «مشکلی نیست» و تون `is-success` می‌گیرند.
- **بارگذاری:** حالت بارگذاری/اسکلت ندارد؛ صفحه کامل سمت سرور رندر می‌شود.
- **خطا:** خطای اختصاصی صفحه ندارد؛ تنها حالت خطای داده‌ای، چیپ چک است («نامشخص» + «خواندن اطلاعات ممکن نشد»).
- **بدون دسترسی:** گارد ابتدای صفحه: کاربر بدون `admin` و بدون هر دو حق `facture/lire` و `stock/lire` با `accessforbidden()` دولیبار رد می‌شود. دامنه محدود مشتری (`scope`): چیپ کم‌موجودی، چیپ سفارش خرید، کارت ارزش موجودی و جدول کم‌موجودی کلاً حذف می‌شوند (نه خاکستری — رندر نمی‌شوند)؛ کارت درخواست‌ها فقط برای مدیر است.

## تعامل‌ها و فرم‌ها

- **فرم جست‌وجوی منو** در سایدبار (`.blockvmenusearch`، POST) — تنها فرم صفحه.
- **نمودار فروش:** کلیک یا Enter/Space روی ناحیه هر روز (`rect.anbaryar-chart-bar` با `tabindex="0"` و `role="button"`) متن خط خوانش را با برچسب همان روز («تاریخ جلالی — مبلغ») عوض می‌کند؛ اسکریپت درون‌خطی عین سورس در dashboard.html هست و قلاب آن کلاس `.anbaryar-chart-bar` و id‏ `#anbaryar-chart-readout` است — دست نخورد.
- **سوئیچر دارک‌مود** در نوبار: صفت `data-anbaryar-theme` روی `<html>` را عوض می‌کند و انتخاب در localStorage می‌ماند (با احترام به `prefers-color-scheme` در بار اول) — منطق در `js/anbaryar-shell.js`.
- **سایدبار جمع‌شونده:** در دسکتاپ ≥۹۹۲px با کلاس `anbaryar-menu-collapsed` روی `<html>` به ۷۸px جمع می‌شود و با هاور باز می‌شود؛ دکمه پین `.anbaryar-vx-pin` در برند.
- بقیه عناصر صفحه پیوندهای GET ساده‌اند؛ هیچ فرم نوشتنی (POST عملیاتی) در بدنه پیشخوان نیست، پس توکن CSRF در این صفحه مصرف نمی‌شود — ولی قرارداد کلی بسته (BRIEF.md) برای صفحه‌های دیگر لازم است.

## نقشه جای‌نگهدارها (۹۱ جای‌نگهدار یکتا در dashboard.html)

| جای‌نگهدار | مبدأ در PHP |
|---|---|
| `{{dashboard_title}}` | `index.php`: متغیر `$anbaryarDashTitle` بر اساس ویرایش لایسنس (`ANBARYAR_LICENSE_EDITION`): «پیشخوان انباریار» / «پیشخوان پخشین» / «پیشخوان انبارین» |
| `{{today_label}}` / `{{today_jalali}}` | `anbaryar_format_jalali(...)` / `anbaryar_credit_jalali_date($today)` — تاریخ امروز به قالب «٪A ٪d ٪B ٪Y» جلالی |
| `{{month_label}}` | نام ماه جلالی جاری + سال، از `anbaryar_jalali_month_names()` |
| `{{low_stock_count}}` / `{{low_stock_sub}}` / `{{low_stock_tone}}` | `count($lowStock)` از `anbaryar_credit_low_stock()`؛ زیرمتن «زیر آستانه هشدار» یا «مشکلی نیست»؛ تون `is-warning`/`is-success` |
| `{{due_today_count}}` / `{{due_sub}}` / `{{due_tone}}` | `$creditSummary` از `anbaryar_dashboard_credit_summary()`: شمار/جمع سررسید امروز و گذشته؛ تون بر اساس overdue/due_today |
| `{{pending_orders_count}}` / `{{pending_sub}}` / `{{pending_tone}}` | `anbaryar_dashboard_pending_orders_count()` |
| `{{purchase_orders_count}}` / `{{purchase_sub}}` / `{{purchase_tone}}` | `count($purchaseOrders)` از `anbaryar_dashboard_pending_purchase_orders()` |
| `{{cheque_attention_value}}` / `{{cheque_sub}}` / `{{cheque_tone}}` | `anbaryar_cheque_attention_count()`؛ مقدار می‌تواند «نامشخص» باشد (خطای خواندن) |
| `{{sales_today}}` / `{{sales_yesterday}}` / `{{sales_month}}` / `{{sales_prev_month}}` | `anbaryar_dashboard_sales()` برای بازه‌های امروز/دیروز/ماه جلالی جاری/ماه قبل؛ قالب مبلغ با `anbaryar_credit_format_amount()` (تومان، ارقام فارسی) |
| `{{sales_change_pct}}` / `{{sales_change_arrow}}` / `{{sales_change_class}}` | درصد تغییر امروز نسبت به دیروز؛ فلش ▲/▼؛ کلاس `yzd-dash-delta-up`/`yzd-dash-delta-down`؛ اگر فروش دیروز صفر باشد کل این بخش چاپ نمی‌شود |
| `{{spark7_line_points}}` / `{{spark7_area_points}}` | مختصات محاسبه‌شده از ۷ روز آخر `$salesByDay` (نرمال‌سازی روی بیشینه) |
| `{{spark_bucket_bars}}` | ۸ ستون `<rect>` از سطل‌های ۴روزه فروش ۳۰ روز |
| `{{inventory_value}}` / `{{inventory_warehouses}}` | `anbaryar_dashboard_inventory_value()`: ارزش موجودی به قیمت خرید + شمار انبارها |
| `{{credit_balance}}` / `{{over_limit_note}}` | `$creditSummary['balance']` و شمار مشتریان از سقف گذشته (`over_limit`) |
| `{{chart_line_points}}` / `{{chart_area_points}}` / `{{chart_max_amount}}` | مختصات خط/ناحیه نمودار از `$salesByDay` (۳۰ روز) و بیشینه روزانه |
| `{{node_*}}` (x, y, h, cx, cy, day, amount, label) | هر گره روزانه نمودار: `data-day` تاریخ میلادی، `data-amount` مبلغ خام، `data-label` «تاریخ جلالی — مبلغ قالب‌بندی‌شده» |
| `{{day_label_1}}` … `{{day_label_30}}` | شماره روز جلالی هر یک از ۳۰ روز (فقط خانه‌های ۱، ۶، ۱۱، ۱۶، ۲۱، ۲۶ و ۳۰ متن دارند) |
| `{{today_amount}}` / `{{peak_day_jalali}}` | فروش امروز و تاریخ جلالی روز پرفروش در خط خوانش نمودار |
| `{{product_id}}` / `{{product_label}}` / `{{product_qty}}` / `{{product_amount}}` | ردیف‌های پرفروش‌ترین‌ها از `anbaryar_dashboard_best_sellers()` |
| `{{order_customer}}` / `{{order_id}}` / `{{order_ref}}` / `{{order_total}}` / `{{order_status_label}}` / `{{order_status_pill_class}}` / `{{order_date_jalali}}` | ردیف‌های آخرین سفارش‌ها از `anbaryar_dashboard_customer_recent_orders()`؛ برچسب وضعیت از `anbaryar_dashboard_order_status_label()` |
| `{{product_ref}}` / `{{product_stock}}` / `{{product_threshold}}` | ردیف‌های کم‌موجودی از `anbaryar_credit_low_stock()` |
| `{{pending_requests_count}}` / `{{request_socid}}` / `{{request_customer}}` / `{{request_limit}}` / `{{request_reason}}` / `{{request_date_jalali}}` | ردیف‌های درخواست اعتبار از `anbaryar_credit_pending_requests()` |
| `{{icon_view_arrow}}` | SVG درون‌خطی پیوند «مشاهده» (متغیر `$icoViewArrow` در index.php؛ ۱۶×۱۶، stroke جاری) |
| `{{icon_menu}}` / `{{icon_pin}}` / `{{icon_theme_toggle}}` / `{{icon_logout}}` | آیکن‌های قاب که پوسته/هسته تزریق می‌کنند (SVG در JS پوسته و `img_picto` دولیبار) |
| `{{user_login}}` / `{{dolibarr_version}}` / `{{dolibarr_footer}}` | نام کاربر واردشده، نسخه دولیبار (در اسکرین‌شات: ‎24.0.3) و خط فوتر `llxFooter()` |
| `{{url_home}}` … `{{url_tools}}` / `{{url_user_card}}` / `{{url_logout}}` / `{{search_action}}` | نشانی‌های منوی بالایی و بلوک کاربر هسته دولیبار (وابسته به ماژول‌های فعال نصب) |

hrefهای داخل بدنه و سایدبار عین سورس با پیشوند ریشه (`DOL_URL_ROOT`) نوشته شده‌اند؛ در نصب واقعی این پیشوند معمولاً خالی یا مسیر نصب است.

## قیود

- **جهت و زبان:** `dir="rtl"` و `lang="fa"` روی `<html>`؛ همه متن‌ها فارسی؛ اعداد با ارقام فارسی و `tabular-nums`.
- **تاریخ:** همه تاریخ‌های نمایشی جلالی‌اند (امروز، ماه جاری، تاریخ سفارش/درخواست، محور نمودار)؛ تنها تاریخ میلادی صفحه `data-day` گره‌های نمودار است که دیده نمی‌شود.
- **موبایل:** در ۳۹۰px نباید اسکرول افقی باشد؛ جدول‌ها در موبایل به کارت تبدیل می‌شوند (قواعد `.anbaryar-cards-table` در dashboard.css؛ برچسب هر سلول از `data-label` می‌آید — پس `data-label`ها جزو قرارداده‌اند).
- **دارک‌مود:** فقط با `html[data-anbaryar-theme="dark"]`؛ پالت تیره یزدینا (بوم ‎#262631، کارت/سایدبار ‎#353542، برجسته ‎#414150–#4F4D54، منوی فعال ‎#0060FF، فیروزه‌ای ‎#0DCAF0).
- **پالت روشن پیش‌فرض:** ویکسی — primary ‎#7367F0، ‏primary-dark ‎#685dd8.
- **وابستگی خارجی:** صفر؛ فونت وزیرمتن خودمیزبان است و هیچ URL خارجی در صفحه نیست.

## اسکرین‌شات‌ها و کمبودها

پوشه `screenshots/` فقط یک فایل دارد: `dashboard-light-desktop-1280.png` (روشن، دسکتاپ ۱۲۸۰×۸۰۰، از تور ۲ دسامبر ۲۰۲۶؛ داده‌ها صفر/خالی چون نصب آزمایشی تازه بود). **اسکرین‌شات دارک، موبایل و حالت پر از داده وجود ندارد** — گرفتنشان نیازمند هاست تست زنده است که هنگام ساخت این بسته پایین بود؛ پس جای این سه نما فعلاً خالی است و نباید از روی حدس بازسازی شوند.

## درباره dashboard.css

گزیده‌ای از `css/anbaryar-shell.css` است، نه کل آن: توکن‌های روشن (خط‌های ۹–۱۰۲) و دارک (۱۰۳–۱۸۳)، پایه و اسکلت (۱۸۴–۲۲۸)، نوبار (۲۲۹–۳۷۶)، سایدبار (۳۷۷–۶۰۴)، کارت/جدول/فرم/دکمه عمومی (۶۰۵–۷۵۲)، نشانگرهای وضعیت (۷۵۳–۸۳۳)، دسترس‌پذیری و موبایل (۱۶۰۳–۱۷۴۲)، بی‌کروم‌کردن `.fiche` و چاپ (۲۳۴۴–۲۴۱۲) و بخش کامل پیشخوان YZD-UI-1 (خط‌های ۵۵۵۴–۶۲۴۴)؛ به‌علاوه ۵۶ قاعده درون‌خطی کامپوننت از تابع `anbaryar_credit_styles()` در `_credit_head.php`. روی هر بلوک در خود فایل، مبدأ دقیقش نوشته شده است. بازه‌های حذف‌شده مربوط به صفحه‌های دیگر (ورود، گزارش‌ها، انبار، هسته دولیبار و قلم‌های کنتراست Samp) هستند و برای بازطراحی این صفحه لازم نیستند؛ اگر بازنویس به قاعده‌ای ارجاع‌نشده برخورد کرد، مبدأش فایل کامل پوسته است.
