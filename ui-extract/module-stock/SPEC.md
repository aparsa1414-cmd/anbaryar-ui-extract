# مشخصات بخش «انبار» ماژول انباریار — SPEC (module-stock)

## هدف بخش

شش صفحه عملیاتی انبار در پنل دولیبار: دفتر رویداد موجودی هر کالا (تاریخچه)، فهرست کامل کم‌موجودی‌ها با اقدام گروهی ساخت سفارش خرید، انبارگردانی با شمارش CSV و اصلاح مغایرت، انتقال موجودی بین انبارها، چاپ لیبل قیمت/بارکد کالا، و فهرست سفارش‌های معوق با لغو باقی‌مانده. مخاطب اصلی انباردار و مدیر است؛ چهار صفحه از شش صفحه فقط برای مدیرند.

## مبدأ در سورس (شاخه p1/installer، سرشاخه 07fd7fed)

| نقش | مسیر در ریپو |
|---|---|
| تاریخچه موجودی | `htdocs/anbaryar/stock/history.php` (۲۹۲ خط) |
| کم‌موجودی‌ها | `htdocs/anbaryar/stock/low-stock.php` (۲۶۳ خط) |
| انبارگردانی | `htdocs/anbaryar/stock/count.php` (۳۲۳ خط) |
| انتقال بین انبار | `htdocs/anbaryar/stock/transfer.php` (۲۱۷ خط) |
| چاپ لیبل | `htdocs/anbaryar/stock/labels.php` (۵۸۲ خط) |
| سفارش‌های معوق | `htdocs/anbaryar/stock/backorder.php` (۱۷۷ خط) |
| ناوبری مشترک انبار | تابع `anbaryar_stock_nav()` در `htdocs/anbaryar/credit/_credit_head.php` (خط‌های ۷۸–۹۹): ۶ تب (پیشخوان، کم‌موجودی‌ها، تاریخچه، انبارگردانی، انتقال، برچسب‌ها)؛ چهار تب آخر مدیر-فقط‌اند و برای غیرمدیر رندر نمی‌شوند |
| سبک مشترک | تابع `anbaryar_credit_styles()` در همان فایل (کارت، دکمه، جدول، بنر، pill، فرم، جدول کارتی موبایل، چاپ) + توکن‌های تم از `anbaryar_theme_print_styles()` در `htdocs/anbaryar/lib/theme.php` |
| پوسته قاب | `htdocs/anbaryar/css/anbaryar-shell.css` (۶٬۸۶۳ خط) — بازه‌های مرتبط این بخش در section.css آمده‌اند |
| داده تاریخچه | `htdocs/anbaryar/lib/stocklog.php` (خواندن دفتر `llx_anbaryar_stock_log` و CSV) |
| داده کم‌موجودی | `anbaryar_credit_low_stock()` در `htdocs/anbaryar/lib/credit.php` (موجودی کل همه انبارها، سورت موجودی صعودی) |
| داده سفارش معوق | `htdocs/anbaryar/class/backorder.class.php` (`Backorder::getOutstandingOrders()` و `cancelRemainder()`) |
| متن‌های سفارش معوق و برچسب وضعیت‌ها | `htdocs/anbaryar/langs/fa_IR/anbaryar.lang` خط‌های ۶۹–۹۱ (کلیدهای `Backorder*`) |
| قاب | `llxHeader()`/`llxFooter()` هسته دولیبار (`htdocs/main.inc.php`)؛ کلاس بدنه هر صفحه: history ‏`mod-product page-anbaryar-stocklog`، ‏low-stock ‏`page-anbaryar-low-stock`، ‏count ‏`page-anbaryar-count`، ‏transfer ‏`page-anbaryar-transfer`، ‏labels ‏`page-anbaryar-labels`؛ backorder بدون کلاس اختصاصی |

نکته: backorder.php تابع `anbaryar_credit_styles()` را صدا نمی‌زند و ناوبری انبار هم ندارد؛ با کلاس‌های هسته دولیبار رندر می‌شود (جزئیات در بخش کمبودها).

## فهرست بلوک‌ها به ترتیب نمایش

### ناوبری مشترک (در history/low-stock و بقیه صفحه‌هایی که صدا می‌زنند)
- ردیف دکمه‌های `anbaryar_stock_nav`: ظرف flex درون‌خطی؛ دکمه جاری `anbaryar-btn-primary` + `aria-current="page"`، بقیه `anbaryar-btn-secondary`. در low-stock پیش از آن پیوند «→ بازگشت به پیشخوان» و تیتر صفحه می‌آید. (در page.html یک بار در ابتدای بسته با کامنت مبدأ آمده و در هر صفحه محل رندرش مشخص شده است.)

### ۱) تاریخچه موجودی — history.php
1. تیتر `h2` «تاریخچه موجودی» + پاراگراف راهنمای `.anbaryar-muted.anbaryar-noprint`.
2. **حالت انتخاب‌گر کالا** (وقتی `id` کالا نیست/نامعتبر است): بنر danger «کالایی با این شناسه پیدا نشد.» (فقط وقتی id داده شده باشد) + کارت جست‌وجو (فرم GET: برچسب + ورودی `#anbaryar-product-search` نام `q` + دکمه چسبان جست‌وجو)؛ زیر آن یکی از سه حالت: راهنمای خالی، «کالایی با این جست‌وجو پیدا نشد.»، یا فهرست پیوندی نتایج (حداکثر ۵۰) + یادداشت سقف.
3. **حالت نمایش کالا:** کارت سربرگ کالا (پس‌زمینه اطلاعاتی درون‌خطی): مرجع — نام کالا، موجودی کنونی همه انبارها، پیوند «تغییر کالا».
4. کارت فیلترها (فرم GET با فیلد مخفی `id`): از تاریخ/تا تاریخ (شمسی، `inputmode="numeric"`، جای‌نگهدار نمونه از ماه جاری و امروز)، سلکت کاربر (`fk_user`)، سلکت انبار (`fk_entrepot`)؛ نوار اقدام چسبان: «نمایش» (primary)، «خروجی CSV»، «چاپ» (`onclick="window.print()"`)، «حذف فیلترها».
5. بنر خطای تاریخ (شرطی).
6. جدول رویدادها `#anbaryar-stocklog-table` (`.anbaryar-table.anbaryar-cards-table`) در کارت با اسکرول افقی: ستون‌های تاریخ (جلالی با ساعت)، کاربر، انبار، تغییر (علامت‌دار و رنگی درون‌خطی)، موجودی پس از رویداد، دلیل، مرجع؛ سقف ۵۰۰ ردیف + یادداشت سقف (شرطی).

### ۲) کم‌موجودی‌ها — low-stock.php
1. پیوند بازگشت به پیشخوان، تیتر `h2`، ناوبری انبار.
2. بنرهای نتیجه اقدام گروهی (به ترتیب: خطاها danger، سفارش‌های ساخته‌شده ok با پیوند و نام تأمین‌کننده و شمار قلم، کالاهای ردشده warn با فهرست مرجع‌ها).
3. حالت خالی: پاراگراف «کالای کم‌موجودی نیست.»
4. حالت پر: شمار کالاها (`.anbaryar-muted`) + جدول (`.anbaryar-table.anbaryar-cards-table`): کالا (پیوند به کارت کالای هسته)، کد کالا (`dir="ltr"` با `unicode-bidi:isolate`)، موجودی فعلی (برجسته با رنگ درون‌خطی `#66401b`)، آستانه، کمبود، سلول اقدام (`.anbaryar-actions-cell`): «تاریخچه موجودی» و — شرطی — «سفارش خرید بساز».
5. شرطی (ماژول fournisseur فعال + حق ساخت سفارش خرید): جدول داخل فرم POST اقدام گروهی است: چک‌باکس هر سطر (`.anbaryar-bulk-sel`، نام `sel[]`)، چک‌باکس سربرگ `#anbaryar-bulk-all`، نوار چسبان با دکمه «ساخت سفارش خرید گروهی» و اسکریپت درون‌خطی انتخاب همه.

### ۳) انبارگردانی — count.php
1. تیتر `h2` + پاراگراف راهنما؛ بنرهای خطا (هر خطا یک بنر danger) و بنر موفقیت (style درون‌خطی success عین سورس).
2. کارت «۱) بارگذاری شمارش»: فرم POST چندبخشی (`enctype="multipart/form-data"`، `action=compare`): سلکت انبار (`#c-wh`، نام `wh`، required)، انتخاب‌گر فایل سفارشی (`.anbaryar-count-field` > `.anbaryar-file-picker`: ورودی فایل پنهان `#anbaryar-csv-file` نام `csvfile` + برچسب دکمه‌ای `.anbaryar-file-trigger` + نام فایل `#anbaryar-csv-file-name`؛ اسکریپت درون‌خطی نمایش نام فایل)، ناحیه متن چسباندن شمارش (`#c-text`، نام `csvtext`، `dir="ltr"`، کلاس `anbaryar-count-csv`)، دکمه «مقایسه با موجودی واقعی».
3. کارت «۲) مغایرت‌ها — تأیید و اصلاح» (فقط وقتی مغایرت هست): جدول هسته `.noborder` با style درون‌خطی (اصلاح؟/کالا/موجودی واقعی/شمرده‌شده/اختلاف) + فیلدهای مخفی `countedqty[pid]` و `deltaqty[pid]` + فرم POST `action=apply` با دکمه «ثبت اصلاحات مغایرت».

### ۴) انتقال بین انبار — transfer.php
1. تیتر `h2` + پاراگراف راهنما؛ بنرهای خطا (danger) و موفقیت.
2. کارت فرم POST (`action=transfer`): بلوک کالا در دو حالت — ورودی شناسه عددی (`#t-product`، نام `productid`) + راهنما، یا نمایش کالا (مرجع — نام + پیوند «تغییر کالا») + فیلد مخفی `productid`.
3. ردیف سه‌ستونه flex: سلکت انبار مبدأ (`#t-from`/`from_wh`)، سلکت انبار مقصد (`#t-to`/`to_wh`)، ورودی مقدار (`#t-qty`/`qty`، `inputmode="decimal"`).
4. خط موجودی کنونی مبدأ (شرطی) + نوار چسبان: «ثبت انتقال» (primary) و پیوند «دفتر رویداد موجودی».

### ۵) چاپ لیبل — labels.php
1. تیتر `h2` + پاراگراف راهنما + `<style>` درون‌خطی CSS شبکه لیبل (تابع `anbaryar_labels_css()` در خود فایل).
2. بلوک پیش‌نمایش (فقط بعد از POST با `action=preview`): بنر کالاهای مشکل‌دار (warn)، بنر «کالای قابل چاپی نیست» (danger، وقتی هیچ قلم سالمی نیست)، هشدار حذف خودکار فراداده در اندازه ۵۰×۳۰ (warn، شرطی)، جدول خلاصه (کالا/بارکد/قیمت و سطح مصرف‌شده/تعداد)، بنر سقف ۱۰۰۰ لیبل (danger، شرطی — جای شبکه و فرم چاپ را می‌گیرد)، خط جمع لیبل‌ها، شبکه نمونه لیبل‌ها (`.anb-labels-grid`؛ از هر قلم فقط یک نمونه) و فرم چاپ (POST با `target="_blank"` و `mode=print` و فیلدهای مخفی تنظیمات و `pid[]`/`qty[]`).
3. کارت تنظیم: فرم جست‌وجوی کالا (GET: `#anb-q` نام `q` + دکمه جست‌وجو؛ فیلد مخفی `id` شرطی) + یادداشت سقف ۵۰ نتیجه (شرطی)؛ فرم انتخاب (POST `action=preview`): جدول انتخاب (چک‌باکس `pid[k]`، کالا، بارکد، ورودی تعداد `qty[k]` بین ۱ تا ۲۰۰)، ردیف تنظیمات: اندازه لیبل (`#anb-size`/`size` از `ANBARYAR_LABEL_SIZES`: ‏۵۰×۳۰ و ۸۰×۵۰ میلی‌متر)، چیدمان (`#anb-layout`/`layout`: ‏a4/single)، سطح قیمت (`#anb-level`/`level` ۱ تا ۵؛ وقتی مشتری انتخاب شده disabled است)، مشتری (`#anb-soc`/`socid`)؛ یادداشت ناقص‌بودن فهرست مشتری بالای ۵۰۰ (شرطی)؛ سه چک‌باکس نمایش قیمت/کد ملی/تاریخ چاپ؛ یادداشت حاشیه چاپگر؛ دکمه چسبان «پیش‌نمایش».
4. **سند چاپ مستقل** (`mode=print`، POST): سند HTML جدا بیرون قاب دولیبار — دکمه چاپ، اطلاعیه‌های مشکل‌دار/فراداده/سقف/خالی (`.anb-print-notice`) و شبکه `.anb-labels-grid` با تکرار هر لیبل به تعدادش؛ قواعد `@page` برحسب چیدمان (A4 با حاشیه ۸mm، یا تکی هم‌اندازه لیبل بدون حاشیه و `page-break-after` برای هر لیبل جز آخری با کلاس `last`). هر لیبل (`.anb-label` + کلاس اندازه `s50x30`/`s80x50` و ابعاد mm درون‌خطی): نام کالا (حداکثر دو خط)، قیمت (شرطی)، تصویر بارکد (`<img>` از همان صفحه با `mode=barcode&id=…`)، ارقام بارکد لاتین (`.anb-label-code`)، کد ملی (شرطی)، تاریخ چاپ جلالی (شرطی).

### ۶) سفارش‌های معوق — backorder.php
1. ظرف `.anbaryar-stock-page` با `dir="rtl"`؛ تیتر با `load_fiche_titre` (عنوان «سفارش‌های معوق»، آیکن `fa-truck`).
2. پیام موفقیت (`.ok`، شرطی پس از لغو) و خطاها (`.error`).
3. فرم فیلتر مشتری (GET، کلاس `.anbaryar-stock-filter`): ورودی عددی `#customer_id` نام `customer_id` + دکمه `.button` «اعمال فیلتر».
4. حالت خالی: `.opacitymedium` «سفارش معوقی یافت نشد».
5. به‌ازای هر سفارش یک `<section class="anbaryar-stock-card">`: تیتر (نام مشتری — «سفارش:» مرجع با `dir="ltr"` — تاریخ جلالی) و به‌ازای هر ردیف یک `.anbaryar-stock-line`: نام قلم، مقدار سفارش/ارسال‌شده/باقی‌مانده، برچسب وضعیت («در انتظار ارسال» یا «ارسال ناقص؛ باقی‌مانده در انتظار ارسال») و — شرطی — فرم لغو باقی‌مانده (POST، کلاس `.anbaryar-stock-cancel`: فیلدهای مخفی `token`/`order_id`/`line_id`، ورودی مقدار لغو پیش‌پر با باقی‌مانده، ورودی دلیل لغو حداکثر ۵۱۲ نویسه، دکمه «ثبت لغو باقی‌مانده»).

## حالت‌ها

- **خالی:** history (بدون رویداد: کارت «برای این کالا با فیلترهای کنونی رویدادی ثبت نشده است.»؛ جست‌وجوی کالا: راهنما یا «کالایی با این جست‌وجو پیدا نشد.»)؛ low-stock («کالای کم‌موجودی نیست.»)؛ count (نبود مغایرت به‌صورت خطا گزارش می‌شود: «هیچ مغایرتی نیست — موجودی همه سطرها با شمارش یکسان است.»)؛ labels (فهرست انتخاب: «برای انتخاب کالا، جست‌وجو کنید.» / «کالایی با این جست‌وجو پیدا نشد.»؛ پیش‌نمایش بدون قلم سالم: بنر danger)؛ backorder (`.opacitymedium` «سفارش معوقی یافت نشد»).
- **بارگذاری:** هیچ‌کدام حالت بارگذاری/اسکلت ندارند؛ همه سمت سرور رندر می‌شوند. تنها سازوکار ضدتکرار، قفل فرم `data-anbaryar-lock` در فرم اقدام گروهی low-stock است (اسکریپت `anbaryarLockForm` در `anbaryar_credit_styles()`).
- **خطا:** history: بنر خطای تاریخ (قالب نامعتبر یا بازه وارونه) و بنر کالای پیدا‌نشده. low-stock: بنرهای خطای اقدام گروهی (ماژول غیرفعال، نبود مجوز، هیچ سطری انتخاب نشده، شکست ساخت سفارش هر تأمین‌کننده با rollback همان گروه). count: فهرست خطاها هرکدام بنر danger (فایل بزرگ‌تر از ۱ مگابایت، سطر ناقص، کد تکراری، کالای پیدا‌نشده، کالای بچ‌دار، شکست تراکنش اصلاح). transfer: بنرهای danger (مقدار نامعتبر، انبار یکسان، کالای بچ‌دار، موجودی ناکافی مبدأ با ذکر موجودی، شکست تراکنش). labels: کالای مشکل‌دار از چاپ حذف و با نام و دلیل در بنر warn فهرست می‌شود. backorder: `.error` با متن‌های زبان (مقدار/دلیل نامعتبر).
- **بدون دسترسی:** history/count/transfer/labels فقط مدیر (`$user->admin` وگرنه `accessforbidden()`). low-stock: مدیر یا `facture/lire` یا `stock/lire`؛ اقدام گروهی علاوه بر آن نیازمند ماژول fournisseur فعال و حق `fournisseur/commande/creer` است — در غیر این صورت چک‌باکس و دکمه‌ها اصلاً رندر نمی‌شوند (فهرست فقط‌خواندنی). backorder: مدیر یا `stock/lire` یا `commande/lire`؛ فرم لغو فقط برای مدیر یا `commande/creer`؛ دامنه محدود مشتری (`anbaryar_user_customer_scope`) فهرست را به مشتری‌های مجاز کاربر محدود می‌کند. backorder وقتی قابلیت در ویرایش نصب فعال نباشد (`Backorder::isAvailable()` نادرست) فقط پیام `.error` «این امکان در نسخه فعلی فعال نیست» را نشان می‌دهد و تمام می‌شود.

## تعامل‌ها و فرم‌ها

| صفحه | فرم | متد/اکشن | فیلدها و قلاب‌ها |
|---|---|---|---|
| history | جست‌وجوی کالا | GET به خود صفحه | `q` (`#anbaryar-product-search`) |
| history | فیلترها | GET به خود صفحه | مخفی `id`؛ `date_from` (`#f-from`)، `date_to` (`#f-to`)، `fk_user` (`#f-user`)، `fk_entrepot` (`#f-wh`)؛ پیوند CSV با `export=csv` در query؛ چاپ با `window.print()` |
| low-stock | اقدام گروهی | POST به خود صفحه، `data-anbaryar-lock` | مخفی `token` (CSRF دولیبار) و `action=bulkorder`؛ `sel[]`؛ اسکریپت انتخاب همه با `#anbaryar-bulk-all` و `input.anbaryar-bulk-sel` — دست نخورد |
| count | مقایسه شمارش | POST چندبخشی به خود صفحه | مخفی `token`، `action=compare`؛ `wh` (`#c-wh`)، فایل `csvfile` (`#anbaryar-csv-file`)، متن `csvtext` (`#c-text`)؛ اسکریپت نام فایل با `#anbaryar-csv-file-name` — دست نخورد |
| count | ثبت اصلاحات | POST به خود صفحه | مخفی `token`، `action=apply`، `wh`؛ `fixids[]`، `countedqty[pid]`، `deltaqty[pid]` |
| transfer | ثبت انتقال | POST به خود صفحه | مخفی `token`، `action=transfer`؛ `productid` (ورودی یا مخفی)، `from_wh` (`#t-from`)، `to_wh` (`#t-to`)، `qty` (`#t-qty`) |
| labels | جست‌وجوی کالا | GET به خود صفحه | `q` (`#anb-q`)؛ مخفی `id` شرطی |
| labels | پیش‌نمایش | POST به خود صفحه | مخفی `token`، `action=preview`؛ `pid[k]`، `qty[k]`، `size` (`#anb-size`)، `layout` (`#anb-layout`)، `level` (`#anb-level`)، `socid` (`#anb-soc`)، چک‌باکس‌های `show_price`/`show_natcode`/`show_date` |
| labels | چاپ | POST با `target="_blank"` به خود صفحه | مخفی `token`، `mode=print`، `size`، `layout`، `level`، `socid`، پرچم‌های نمایشی (فقط وقتی روشن‌اند)، `pid[k]`/`qty[k]` |
| labels | تصویر بارکد | GET `?mode=barcode&id=…` | خروجی PNG (HTML نیست)؛ بارکد نامعتبر/کالای ناموجود = 404 |
| backorder | فیلتر مشتری | GET به خود صفحه | `customer_id` (`#customer_id`) |
| backorder | لغو باقی‌مانده | POST به خود صفحه | مخفی `token`، `order_id`، `line_id`؛ `quantity`، `reason`؛ موفقیت با redirect به `?cancelled=1` |

همه اقدام‌های نوشتنی با توکن CSRF دولیبار (`newToken()` و گارد `anbaryar_credit_guard_action` / `CSRFCHECK_WITH_TOKEN`) محافظت می‌شوند؛ بازنویس نباید نام فیلدها، اکشن‌ها و توکن را حذف یا تغییر دهد.

## نقشه جای‌نگهدارها (۸۶ جای‌نگهدار یکتا، ۱۵۴ کاربرد در page.html)

| جای‌نگهدار | مبدأ در PHP |
|---|---|
| `{{csrf_token}}` | `newToken()` دولیبار در همه فرم‌های POST |
| `{{self_url}}` / `{{self_url_with_id}}` | `$_SERVER['PHP_SELF']` (و با `?id=` کالا در history) |
| `{{search_q}}` | `GETPOST('q')` در history و labels |
| `{{found_product_ref}}` / `{{found_product_label}}` / `{{product_history_url}}` | ردیف‌های جست‌وجوی کالا در history (سقف ۵۰) |
| `{{product_id}}` / `{{product_ref}}` / `{{product_label}}` | کالای انتخاب‌شده (`Product::fetch`) یا ردیف کم‌موجودی/انتخاب لیبل |
| `{{total_stock}}` | جمع `product_stock.reel` کالا در history، با `anbaryar_stocklog_format_qty()` |
| `{{date_from_input}}` / `{{date_to_input}}` / `{{date_error}}` | ورودی‌های `date_from`/`date_to` و پیام خطای پارس جلالی در history |
| `{{example_month_start_jalali}}` / `{{example_today_jalali}}` | اول ماه جاری و امروز جلالی با ارقام فارسی (جای‌نگهدار نمونه ورودی تاریخ) |
| `{{log_user_id}}` / `{{log_user_name}}` / `{{warehouse_id}}` / `{{warehouse_label}}` | گزینه‌های سلکت کاربر (از دفتر همان کالا) و انبار (`llx_entrepot`) |
| `{{csv_url}}` | query ساخته‌شده با `http_build_query` شامل فیلترها و `export=csv` |
| `{{row_datetime_jalali}}` / `{{row_user_name}}` / `{{row_warehouse_label}}` / `{{row_qty_change}}` / `{{row_qty_style}}` / `{{row_stock_after}}` / `{{row_reason}}` / `{{row_ref}}` | ردیف‌های `anbaryar_stocklog_fetch()`؛ style تغییر برحسب علامت (سبز/قرمز درون‌خطی) |
| `{{bulk_error}}` / `{{bulk_skipped_refs}}` | خطاها و مرجع کالاهای بدون قیمت تأمین‌کننده در اقدام گروهی low-stock |
| `{{po_ref}}` / `{{po_url}}` / `{{po_supplier}}` / `{{po_lines_count}}` | پیش‌نویس `CommandeFournisseur` ساخته‌شده برای هر تأمین‌کننده |
| `{{low_stock_count}}` / `{{product_stock}}` / `{{product_threshold}}` / `{{product_shortage}}` | ردیف‌های `anbaryar_credit_low_stock()` و قالب‌بندی `$fmtQty` (ارقام فارسی) |
| `{{count_error}}` / `{{applied_message}}` | خطاهای مراحل شمارش و پیام موفقیت با مرجع جلسه `INV-YYYYMMDD-XXXX` |
| `{{real_qty}}` / `{{counted_qty}}` / `{{delta_qty}}` (+ `{{counted_qty_raw}}` / `{{delta_qty_raw}}`) | ردیف مغایرت count: موجودی واقعی انبار، شمرده‌شده، اختلاف؛ نسخه raw برای فیلدهای مخفی فرم اصلاح |
| `{{product_id_input}}` / `{{qty_input}}` / `{{stock_from}}` / `{{transfer_error}}` / `{{transfer_success}}` | وضعیت فرم transfer: ورودی‌ها، موجودی مبدأ و پیام‌ها (موفقیت شامل مرجع `TR-YYYYMMDD-XXXX`) |
| `{{problems_count}}` / `{{problems_list}}` | کالاهای حذف‌شده از چاپ با نام و دلیل (بارکد نامعتبر/بدون قیمت/سقف ۲۰۰ قلم) در labels |
| `{{meta_warning}}` | پیام حذف خودکار کد ملی/تاریخ در اندازه ۵۰×۳۰ (`anbaryar_labels_meta_warning()`) |
| `{{product_label_or_ref}}` / `{{product_price_formatted}}` / `{{used_level}}` / `{{label_qty}}` | ردیف خلاصه پیش‌نمایش لیبل: قیمت با `anbaryar_credit_format_amount()` و سطح مصرف‌شده |
| `{{total_labels}}` / `{{items_count}}` | جمع نسخه‌ها و شمار اقلام قابل چاپ |
| `{{size_key}}` / `{{size_title}}` / `{{size_w}}` / `{{size_h}}` / `{{layout}}` / `{{level}}` / `{{level_fa}}` | `ANBARYAR_LABEL_SIZES` در `lib/labels.php` و تنظیمات فرم لیبل |
| `{{product_name}}` / `{{product_barcode}}` / `{{product_national_code}}` / `{{print_date_jalali}}` | داده لیبل از `anbaryar_labels_product()`؛ تاریخ چاپ از `anbaryar_credit_jalali_date()` |
| `{{preselect_product_id}}` / `{{row_index}}` | شناسه ازپیش‌انتخاب‌شده (زبانه کارت کالا/`ids`) و اندیس ردیف در آرایه‌های `pid[]`/`qty[]` |
| `{{customer_id}}` / `{{customer_name}}` | مشتری فیلتر backorder و گزینه‌های سلکت مشتری در labels (`llx_societe`) |
| `{{backorder_error}}` | متن‌های زبان `BackorderInvalidQuantity`/`BackorderInvalidReason` |
| `{{order_id}}` / `{{order_ref}}` / `{{order_date_jalali}}` / `{{customer_name}}` | سربرگ سفارش معوق از `Backorder::getOutstandingOrders()`؛ تاریخ با `anbaryar_format_jalali()` |
| `{{line_id}}` / `{{line_name}}` / `{{ordered_qty}}` / `{{shipped_qty}}` / `{{remaining_qty}}` / `{{remaining_qty_raw}}` / `{{line_status_label}}` | ردیف سفارش معوق: مقادیر با قالب‌بندی ارقام فارسی؛ raw برای مقدار پیش‌فرض فیلد لغو؛ برچسب وضعیت از کلیدهای `BackorderPending`/`BackorderPartialPending` |

hrefهای بدنه عین سورس با پیشوند ریشه (`DOL_URL_ROOT`) نوشته شده‌اند؛ در نصب واقعی این پیشوند معمولاً خالی یا مسیر نصب است.

## قیود

- **جهت و زبان:** `dir="rtl"` و `lang="fa"`؛ همه متن‌ها فارسی؛ اعداد نمایشی با ارقام فارسی و `tabular-nums`. استثناهای عمدی سورس: کد کالا در low-stock و بارکد و ارقام زیر بارکد در labels با `dir="ltr"` لاتین می‌مانند (خوانایی اسکنر و استاندارد EAN)؛ متن CSV شمارش در count هم `dir="ltr"` است.
- **تاریخ:** همه تاریخ‌های نمایشی جلالی‌اند (تاریخ رویداد با ساعت، ورودی بازه شمسی، تاریخ سفارش معوق، تاریخ چاپ لیبل، مرجع‌های جلسه `INV-`/`TR-` با تاریخ جلالی).
- **موبایل:** در ۳۹۰px نباید اسکرول افقی باشد؛ جدول‌های `.anbaryar-cards-table` در موبایل کارت می‌شوند و برچسب هر سلول از `data-label` می‌آید — `data-label`ها جزو قراردادند. جدول مغایرت count (`.noborder` هسته) این رفتار را ندارد.
- **دارک‌مود:** فقط با `html[data-anbaryar-theme="dark"]`؛ پالت تیره یزدینا (بوم ‎#262631، کارت/سایدبار ‎#353542، برجسته ‎#414150–#4F4D54، منوی فعال ‎#0060FF، فیروزه‌ای ‎#0DCAF0). سند چاپ لیبل و خود لیبل‌ها همیشه روشن‌اند (چاپ فیزیکی).
- **پالت روشن پیش‌فرض:** ویکسی — primary ‎#7367F0، ‏primary-dark ‎#685dd8.
- **وابستگی خارجی:** صفر؛ فونت وزیرمتن خودمیزبان است و هیچ URL خارجی در صفحه‌ها نیست (تصویر بارکد از همان نصب تولید می‌شود).

## اسکرین‌شات‌ها و کمبودها

پوشه `screenshots/` سه فایل از تور ۲ دسامبر ۲۰۲۶ دارد: `10-stock-history.png` (تاریخچه موجودی)، `11-stock-labels.png` (چاپ لیبل)، `12-stock-low-stock.png` (کم‌موجودی‌ها). برای count، ‏transfer و backorder اسکرین‌شات موجود نیست و نمای دارک/موبایل هیچ‌کدام از شش صفحه هم نیست؛ گرفتنشان نیازمند هاست تست زنده است.

کمبودها و ناهمسانی‌های صادقانه سورس (عیناً در page.html حفظ شده‌اند تا بازنویس آگاهانه تصمیم بگیرد):
- **count.php در این سرشاخه ناتمام تمام می‌شود:** فایل در خط ۳۲۳، درست پس از بلوک مغایرت، پایان می‌یابد و `llxFooter()` و بستن دیتابیس ندارد.
- **transfer.php کلاس بنر موفقیتِ تعریف‌نشده دارد:** موفقیت با `anbaryar-banner-success` چاپ می‌شود ولی در `anbaryar_credit_styles()` فقط `anbaryar-banner-ok` تعریف شده است.
- **backorder.php بیرون از سیستم سبک ماژول است:** `anbaryar_credit_styles()` و ناوبری انبار را ندارد؛ کلاس‌های `.anbaryar-stock-page/-card/-line/-filter/-cancel` در هیچ‌یک از فایل‌های CSS پروژه (`anbaryar-shell.css` و `anbaryar.css`) تعریف نشده‌اند و ظاهرش عملاً از کلاس‌های هسته دولیبار (`.error`، ‏`.ok`، ‏`.button`، ‏`.opacitymedium`) می‌آید؛ متن‌هایش هم به‌جای رشته ثابت، از فایل زبان می‌آیند.
- **بنر موفقیت count** به‌جای کلاس آماده، style درون‌خطی success دارد (عین سورس نگه داشته شد).

## درباره section.css

گزیده مبدأدار است، نه کل پوسته. بلوک‌ها: (۱) بازسازی عین رشته‌های تابع `anbaryar_credit_styles()` در `credit/_credit_head.php` (کارت/دکمه/بنر/جدول/فرم/pill/جدول کارتی موبایل/چاپ + اسکریپت قفل فرم در خود تابع است و CSS نیست)؛ (۲) CSS شبکه لیبل از تابع `anbaryar_labels_css()` در `stock/labels.php`؛ (۳) سبک‌های درون‌خطی سند چاپ لیبل از بخش `mode=print` همان فایل؛ (۴) پوسته، بخش تاریخچه: `css/anbaryar-shell.css` خط‌های ۱۱۰۵–۱۱۳۵؛ (۵) پوسته، فرم شمارش: خط‌های ۲۶۸۰–۲۸۹۰؛ (۶) پوسته، صفحه‌های نمای انبار: خط‌های ۴۵۸۶–۴۷۷۰. توکن‌های تم روشن (خط‌های ۹–۱۰۲) و دارک (۱۰۳–۱۸۳) پوسته در بسته پایلوت داشبورد آمده‌اند و اینجا تکرار نشده‌اند. روی هر بلوک در خود فایل، مبدأ دقیقش نوشته شده است. برای backorder بلوک CSSای وجود ندارد (به کمبودهای بالا نگاه کنید).
