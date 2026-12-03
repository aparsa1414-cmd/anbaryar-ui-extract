# مشخصات بخش «اعتبار و چک» (module-credit) — SPEC

## هدف بخش

بخش اعتبار و چک ماژول انباریار در پنل دولیبار: صدور فاکتور نسیه با گیت سقف اعتبار، پرونده مالی هر مشتری (مانده، پرداخت، سررسید، تاریخچه، تماس، چک برگشتی)، گزارش سررسید و مانده همه مشتریان، گروه‌های قیمت، صف درخواست‌های افزایش اعتبار، دفتر چک‌های دریافتی و قالب چاپی فاکتور/پیش‌فاکتور/صورت‌حساب. این بسته فقط استخراج و مستندسازی است؛ هیچ سورسی ویرایش نشده است.

## مبدأ در سورس (شاخه p1/installer، سرشاخه 07fd7fed)

ریشه: `htdocs/anbaryar/credit/` در ریپو anbar (کپی محلی خوانده‌شده: `~/workspace/anbaryar/work/clone-head/htdocs/anbaryar/credit/`).

| نقش | مسیر در ریپو | خط |
|---|---|---|
| هدر مشترک (ناوبری + سبک کامپوننت + کارت اعتبار + گارد CSRF) | `htdocs/anbaryar/credit/_credit_head.php` | ۲۳۲ |
| فاکتور جدید | `htdocs/anbaryar/credit/new-invoice.php` | ۶۰۹ |
| مانده مشتری | `htdocs/anbaryar/credit/balance.php` | ۷۲۴ |
| گزارش سررسید و مانده | `htdocs/anbaryar/credit/report.php` | ۲۶۹ |
| گروه‌های قیمت | `htdocs/anbaryar/credit/groups.php` | ۳۰۲ |
| درخواست‌های افزایش اعتبار | `htdocs/anbaryar/credit/requests.php` | ۸۹ |
| فهرست چک‌ها | `htdocs/anbaryar/credit/cheques.php` | ۱۱۱ |
| کارت چک (ثبت/نمایش/تغییر وضعیت) | `htdocs/anbaryar/credit/cheque_card.php` | ۲۱۸ |
| چاپ فاکتور/پیش‌فاکتور/صورت‌حساب | `htdocs/anbaryar/credit/print.php` | ۳۸۳ |
| پوسته قاب پنل | `htdocs/anbaryar/css/anbaryar-shell.css` | ۶٬۸۶۳ |
| تاریخ‌پیکر جلالی (فقط کارت چک) | `htdocs/anbaryar/css/jalali-picker.css` + `htdocs/anbaryar/js/jalali-picker.js` | ۲۳۳ + ۲۵۶ |
| انتخاب‌گر مشتری جست‌وجوپذیر (فقط مانده) | `htdocs/anbaryar/js/anbaryar-customer-select.js` | ۲۲۴ |
| منطق داده اعتبار | `htdocs/anbaryar/lib/credit.php` (توابع `anbaryar_credit_*`) و `lib/cheque_attention.php` و کلاس `class/cheque.class.php` | — |

نکته‌های ساختاری مشترک:

- همه صفحه‌ها به‌جز `print.php` داخل قاب دولیبار (`llxHeader()`/`llxFooter()` از `htdocs/main.inc.php`) رندر می‌شوند و در ابتدای بدنه `anbaryar_credit_styles()` از `_credit_head.php` را صدا می‌زنند؛ آن تابع هم توکن‌های تم (`anbaryar_theme_print_styles()`) و هم سبک کامپوننت‌ها و هم اسکریپت قفل فرم (`anbaryarLockForm` برای فرم‌های `data-anbaryar-lock`) را چاپ می‌کند.
- `print.php` سند مستقل است: قاب دولیبار ندارد، خودش `<!DOCTYPE html>` کامل می‌سازد، `css/anbaryar.css` را پیوند می‌دهد و سبک چاپ را درون‌خطی از `anbaryar_print_doc_styles()` می‌آورد.
- ناوبری مشترک `anbaryar_credit_nav($current)` در `_credit_head.php`: شش آیتم ثابت (پیشخوان، فاکتور جدید، مانده مشتری، گزارش سررسید و مانده، درخواست‌های افزایش اعتبار، گروه‌های قیمت) + آیتم «گزارش‌ها» فقط برای مدیر. در `page.html` یک بار در ابتدای بدنه با صفحه جاری فرضی «فاکتور جدید» آمده است. `cheques.php` و `cheque_card.php` این ناوبری را صدا نمی‌زنند (به‌جای آن در بخش‌های خودشان آمده است).
- گارد CSRF: همه اقدام‌های نوشتنی POST با فیلد پنهان `token` (مقدار `newToken()` دولیبار) و عبور از `anbaryar_credit_guard_action()`؛ در بسته مقدار توکن `{{csrf_token}}` است.
- گارد دامنه بازاریاب (FEATURES-006): در new-invoice، balance، report، cheques، cheque_card و print، مشتری خارج از دامنه کاربر محدود با `accessforbidden('این مشتری مال شما نیست.')` رد می‌شود و هیچ داده‌ای از او برنمی‌گردد.

## قیود مشترک (قرارداد بازنویسی)

- **جهت و زبان:** `dir="rtl"` و `lang="fa"`؛ همه متن‌ها فارسی؛ اعداد نمایشی با ارقام فارسی و `tabular-nums`.
- **تاریخ:** همه تاریخ‌های نمایشی جلالی‌اند (با `anbaryar_credit_jalali_date()` / `anbaryar_credit_jalali_datetime()`). ورودی تاریخ در کارت چک متنی و به قالب «سال/ماه/روز شمسی» است و با تاریخ‌پیکر جلالی (`AnbaryarJalali`) کامل می‌شود؛ فیلدهای تاریخ دولیبار (سررسید فاکتور، تاریخ پرداخت) خروجی `Form::selectDate()` هسته‌اند (سه select روز/ماه/سال با پسوند نام فیلد: `day`/`month`/`year` چسبیده به نام پایه).
- **مبلغ:** همه مبالغ با `anbaryar_credit_format_amount()` — تومان، ارقام فارسی، جداکننده هزارگان.
- **موبایل:** در ۳۹۰px نباید اسکرول افقی باشد؛ جدول‌ها با کلاس `anbaryar-cards-table` در ≤۷۶۸px به کارت تبدیل می‌شوند و برچسب هر سلول از `data-label` می‌آید — پس `data-label`ها جزو قراردادند و نباید حذف شوند. نوار اقدام `.anbaryar-sticky-cta` پایین صفحه می‌چسبد و فرم‌های فاکتور/پرداخت `padding-bottom:132px` دارند.
- **دارک‌مود:** فقط با `html[data-anbaryar-theme="dark"]`؛ پالت تیره یزدینا (بوم ‎#262631، کارت/سایدبار ‎#353542، برجسته ‎#414150–#4F4D54، منوی فعال ‎#0060FF، فیروزه‌ای ‎#0DCAF0).
- **پالت روشن پیش‌فرض:** ویکسی — primary ‎#7367F0، ‏primary-dark ‎#685dd8 (در پوسته ‎#5a50c4 برای `--anb-primary-dark`).
- **وابستگی خارجی:** صفر؛ فونت وزیرمتن خودمیزبان است و هیچ URL خارجی در هیچ صفحه‌ای نیست.
- **حالت بارگذاری:** هیچ‌کدام از ۸ صفحه حالت بارگذاری/اسکلت ندارد؛ همه کامل سمت سرور رندر می‌شوند. تنها رفتار «در حال انجام» قفل فرم است: دکمه‌ها غیرفعال و متن‌شان با `data-anbaryar-busy-text` («در حال انجام…») عوض می‌شود.
- **بدون دسترسی (الگوی مشترک):** هر صفحه گارد خودش را دارد و با `accessforbidden()` دولیبار رد می‌کند؛ جزئیات هر صفحه در بخش خودش آمده است.

---

## ۱) فاکتور جدید — `credit/new-invoice.php` (۶۰۹ خط)

**هدف:** صدور فاکتور فروش برای یک مشتری با قیمت درست همان مشتری (ویژه تک‌مشتری > گروهی > سطح قیمت > پایه) و گیت سقف اعتبار: در ویرایش‌های «پخشین و بالاتر» اگر مانده + مبلغ فاکتور از سقف بگذرد، صدور هم در UI (دکمه قرمز غیرفعال + بنر) و هم سرورساید مسدود می‌شود؛ در «انبارین» فقط هشدار کهربایی است و مسدودسازی نیست. ذخیره پیش‌نویس از گیت سخت معاف است.

**بلوک‌ها به ترتیب:**
1. تیتر `h2` «فاکتور جدید» + زیرعنوان muted با تاریخ امروز جلالی.
2. ناوبری مشترک با کلید `new-invoice`.
3. شرطیِ موفقیت: بنر `anbaryar-banner-ok` + ردیف اقدام‌ها (چاپ فاکتور به `print.php?type=facture&facid=` در پنجره تازه، فرم ارسال پیامک صدور، «فاکتور جدید»، «پرونده مالی مشتری»).
4. شرطیِ مسدودیت سرورساید: بنر خطر `#anbaryar-block-banner-server` با دکمه پرش به فرم درخواست (`anbFocusRequest`).
5. فرم GET انتخاب مشتری (`select#socid` با `onchange` submit خودکار) + دکمه «نمایش».
6. شرطیِ خالی کل: بنر info «هنوز مشتری‌ای ثبت نشده است» + پیوند ساخت مشتری هسته.
7. شرطیِ مشتری انتخاب‌شده: خط سطح قیمت، کارت اعتبار (`anbaryar_credit_card()` از هدر مشترک)، بنر info درخواست در انتظار (اگر هست)، فرم صدور، و فرم درخواست افزایش اعتبار (اگر درخواست در انتظاری نیست).

**فرم‌ها و تعامل‌ها:**

| فرم | method / action | فیلدها و نام‌ها | قلاب‌ها |
|---|---|---|---|
| انتخاب مشتری | GET به همان صفحه (`PHP_SELF`) | `socid` (select) | `onchange="this.form.submit()"` |
| ارسال پیامک صدور | POST به `new-invoice.php?socid=` ، `data-anbaryar-lock` | پنهان: `token`، `action=send_sms`، `facid` | ادعای اتمی ضدتکرار سرورساید؛ دکمه `data-anbaryar-busy-text` |
| صدور / پیش‌نویس | POST به `new-invoice.php?socid=` ، `id="anbaryar-invoice-form"` ، `data-anbaryar-lock` | پنهان: `token`، `action` (`id="anbaryar-form-action"`، پیش‌فرض `issue`)؛ ردیف‌ها: `productid[]` (پنهان)، `qty[]` (`.anb-qty`)، `discount[]` (`.anb-disc`)؛ `paymethod` (credit/cash/card)؛ سررسید از `selectDate('duedate')` → `duedateday`/`duedatemonth`/`duedateyear` | جست‌وجوی کالا `#anbaryar-product-search` + نتایج `#anbaryar-product-results` (`.anbaryar-product-result[data-pid]`) + دکمه `#anbaryar-add-line`؛ توابع `anbAddLine`/`anbRecalc`/`anbAddSelected`/`anbRenderResults`/`anbBarcodeMatch`/`anbPrefillRequest`/`anbFocusRequest`؛ داده‌های JSON درون‌خطی `ANB_PRODUCTS`/`ANB_BALANCE`/`ANB_LIMIT`/`ANB_BLOCKING`/`ANB_LIMITTEXT`/`ANB_RESTORE_LINES`؛ دکمه صدور `#anbaryar-issue-btn` در رندر `disabled` است و فقط JS فعالش می‌کند؛ «ذخیره پیش‌نویس» `type=button` است و با onclick مقدار action را `save_draft` می‌کند |
| درخواست افزایش اعتبار | POST به `new-invoice.php?socid=` ، `data-anbaryar-lock`، ظرف `#anbaryar-credit-request` | پنهان: `token`، `action=request_increase`؛ `requested_limit` (number، required)، `reason` (text) | سقف درخواستی پس از مسدودیت پیش‌پر می‌شود: مانده + مبلغ فاکتور (یا سقف + ۱) |

**حالت‌ها:** خالیِ مشتری (بنر ساخت مشتری)؛ خالیِ کالا (بنر ساخت کالا در کارت اقلام)؛ خالیِ اقلام (`#anbaryar-empty-lines`: «هنوز کالایی اضافه نشده است.»)؛ راهنمای افزودن بدون انتخاب (`#anbaryar-add-hint`، پیش‌فرض مخفی)؛ هشدار موجودی در ردیف (`.anb-stock-warn`: «موجودی صفر است» / «موجودی کمتر از تعداد است») — هشدار است، نه مسدودیت؛ بدون JS: بنر `noscript` و دکمه صدور غیرفعال می‌ماند؛ پس از POST ناموفق اقلام/تعداد/تخفیف/روش پرداخت/سررسید عیناً برمی‌گردند (`ANB_RESTORE_LINES`). **بدون دسترسی:** فقط مدیر یا دارنده حق `facture/creer`؛ و گارد دامنه بازاریاب.

**جای‌نگهدارهای اصلی:** `{{today_jalali}}` (تاریخ امروز جلالی)، `{{socid}}`، `{{customer_id}}`/`{{customer_name}}` (فهرست مشتریان)، `{{price_level_label}}`، کارت اعتبار: `{{credit_balance}}`/`{{credit_limit}}`/`{{credit_state_pill_class}}`/`{{credit_state_label}}`/`{{credit_pct_valuenow}}`/`{{credit_pct_width}}`/`{{credit_bar_color}}`/`{{credit_pct_text}}` (از `anbaryar_credit_card()` و `anbaryar_credit_pct()`)، `{{pending_requested_limit}}`، صدور موفق: `{{issued_invoice_id}}`/`{{issued_invoice_ref}}`/`{{issued_total}}`، مسدودیت: `{{blocked_message}}`، کالا: `{{products_count}}`/`{{product_id}}`/`{{product_label}}`/`{{product_ref}}`/`{{product_price}}`/`{{product_stock_text}}` (از آرایه `$products` و JSON ‏`ANB_PRODUCTS`)، ردیف قلم: `{{line_*}}` (از خروجی JS ‏`anbAddLine`)، سررسید: `{{due_day}}`/`{{due_month}}`/`{{due_year}}`، `{{prefill_requested_limit}}`.

---

## ۲) مانده مشتری — `credit/balance.php` (۷۲۴ خط)

**هدف:** پرونده مالی یک مشتری در یک صفحه: مانده و سقف با نوار درصد، و شش زبانه — فاکتورهای باز (+ ثبت پرداخت)، پرداخت‌ها، سررسیدها (+ یادآوری پیامکی)، تاریخچه (با بلوک پیامک)، تماس‌ها و یادداشت‌ها، و چک‌های برگشتی. خروجی‌های فرعی: چاپ صورت‌حساب (`print.php?type=statement`) و دانلود CSV صورت‌حساب (`?export=statement_csv`، بدون HTML).

**بلوک‌ها به ترتیب:**
1. تیتر `h2` «مانده مشتری» + ناوبری مشترک با کلید `balance`.
2. فرم GET انتخاب مشتری — در این صفحه نسخه پیشرفته دارد: `form.anbaryar-customer-picker-form` با `.anbaryar-customer-picker[data-anbaryar-customer-picker]`، select به‌نام `socid` و بلوک جست‌وجوی تایپی مخفی (`#socid-search`، فهرست `#socid-options`، وضعیت زنده `#socid-search-status`) که `js/anbaryar-customer-select.js` فعالش می‌کند؛ بدون JS همان select کار می‌کند.
3. بدون انتخاب: راهنمای muted؛ بدون هیچ مشتری: بنر info ساخت مشتری؛ صفحه همین‌جا تمام می‌شود.
4. خط بازگشت به پرونده مشتری هسته (`/societe/card.php?socid=`) + نام و سطح قیمت.
5. کارت «چک‌های در جریان» (جمع چک‌های registered/deposited) و شرطیِ هشدار چک برگشتی (بنر خطر + پیوند به زبانه cheques).
6. دو کارت مانده کل (با نوار درصد و متن درصد) و سقف اعتبار (با گونه درخواست در انتظار یا فرم درخواست افزایش درون کارت).
7. ردیف دکمه‌های صورت‌حساب: «چاپ صورت‌حساب» و «خروجی CSV صورت‌حساب».
8. نوار زبانه‌ها (همان الگوی `.anbaryar-credit-nav`؛ پارامتر `tab`؛ زبانه cheques شرطیِ مدیر یا `facture/lire`).
9. بدنه زبانه فعال (فقط یکی رندر می‌شود؛ در page.html هر شش زبانه پشت سر هم با شناسه `tab-*` آمده‌اند تا همه استخراج شوند).

**زبانه‌ها:**

- **open (پیش‌فرض):** جدول فاکتورهای باز (شماره/تاریخ/مبلغ/مانده/سررسید/روزهای تأخیر با pill-bad/دکمه «ثبت پرداخت» به‌ازای هر ردیف با `payfacid` و لنگر `#anbaryar-payform`) + فرم ثبت پرداخت `#anbaryar-payform`. خالی: «فاکتور بازی نیست — این مشتری بدهی ندارد.»
- **payments:** جدول پرداخت‌ها (تاریخ/فاکتور/روش/مبلغ). خالی: «هنوز پرداختی ثبت نشده است.»
- **due:** جدول سررسیدها با بج وضعیت چهارحالته (بدون سررسید / تأخیر pill-bad / سررسید امروز pill-warn / N روز مانده pill-ok) و فرم یادآوری پیامکی در ردیف — فقط برای فاکتور سررسیدگذشته یا سررسیدِ امروز و دارای حق نوشتن؛ بقیه ردیف‌ها متن راهنما می‌گیرند و دکمه ندارند. خالی: «سررسیدی نیست — فاکتور بازی وجود ندارد.»
- **history:** بلوک «پیامک‌های این مشتری» (شمار ارسال موفق + آخرین ارسال + حداکثر ۲۰ ردیف لاگ: تاریخ/نوع/وضعیت/متن؛ وضعیت می‌تواند پسوند «(آزمایشی)» بگیرد) و جدول تاریخچه اعتبار با سقف ۵۰تایی و دکمه «نمایش رویدادهای بیشتر» (`hist` پنجاه‌تا پنجاه‌تا). خالی‌ها: «پیامکی برای این مشتری ثبت نشده است.» / «تاریخچه‌ای برای این مشتری ثبت نشده است.» خطای خواندن لاگ پیامک بلوک پیامک را بی‌صدا حذف می‌کند و صفحه نمی‌شکند.
- **contacts:** رویدادهای Agenda هسته برای همین مشتری (حداکثر ۱۰۰؛ پیش‌فرض فقط تماس‌های کاربر، با `showsys=1` رویدادهای سیستمی هم با بج «سیستمی»)؛ دکمه «ثبت تماس تازه» به فرم هسته Agenda می‌رود (`/comm/action/card.php?action=create&socid=&backtopage=`) و ساخت تماس فرم جدا ندارد. بج وضعیت: انجام‌شده pill-ok / گذشته pill-warn / پیش‌رو pill-info. خالی دو گونه دارد (کاربری / با سیستمی).
- **cheques:** برای هر چک وصول‌شده یک کارت‌فرم «ثبت برگشت چک» (فقط مدیر/`facture/creer`) + جدول چک‌های برگشتی همین مشتری (صیادی/مبلغ/سررسید/نمایش چک). خالی: «چک برگشتی برای این مشتری ثبت نشده است.»

**فرم‌ها:**

| فرم | method / action | فیلدها |
|---|---|---|
| انتخاب مشتری | GET به همان صفحه | `socid` |
| درخواست افزایش (درون کارت سقف) | POST به `balance.php?socid=` ، `data-anbaryar-lock` | `token`، `action=request_increase`، `requested_limit` (required) — بدون فیلد دلیل در این صفحه |
| ثبت پرداخت | POST به `balance.php?socid=&tab=open` ، `data-anbaryar-lock` | `token`، `action=add_payment`، `facid` (پنهان)، `amount` (پیش‌پر: مانده کل یا مانده فاکتور انتخاب‌شده)، `paymethod` (cash/card)، تاریخ از `selectDate('paydate')` → `paydateday`/`paydatemonth`/`paydateyear`، `note` |
| یادآوری پیامکی (در ردیف زبانه due) | POST به `balance.php?socid=&tab=due` ، `data-anbaryar-lock` | `token`، `action=remind`، `facid` |
| ثبت برگشت چک (زبانه cheques) | POST (کلاس فرم: `anbaryar-card`) به `balance.php?socid=&tab=cheques` | `token`، `action=bounce_cheque`، `cheque_id` |

**حالت‌ها/دسترسی:** فقط مدیر یا دارنده حق `facture/lire`؛ اقدام‌های نوشتنی هرکدام حق جدا دارند (`request_increase` و `remind`: ‏`facture/creer`؛ `add_payment`: ‏`facture/paiement`) و POST بدون حق یا بدون توکن رد می‌شود؛ گارد دامنه بازاریاب هم پیش از همه اقدام‌ها اعمال می‌شود. پرداخت بیشتر از مانده خطای صریح می‌گیرد.

**جای‌نگهدارهای اصلی:** مشتری/سطح قیمت مثل صفحه ۱؛ `{{cheques_in_progress_total}}`؛ کارت‌ها: `{{credit_balance}}`/`{{credit_limit}}`/`{{credit_pct_*}}`/`{{pending_requested_limit}}`؛ فاکتور باز: `{{invoice_ref}}`/`{{invoice_date_jalali}}`/`{{invoice_total}}`/`{{invoice_remaining}}`/`{{invoice_due_jalali}}`/`{{invoice_overdue_days}}`/`{{invoice_id}}` (از `anbaryar_credit_open_invoices()`)؛ پرداخت: `{{pay_facid}}`/`{{pay_amount_prefill}}`/`{{pay_prefill_label}}`/`{{payform_invoice_suffix}}`/`{{pay_day}}`/`{{pay_month}}`/`{{pay_year}}` و `{{payment_*}}` (از `anbaryar_credit_payments()`)؛ سررسید: `{{due_status_pill_class}}`/`{{due_status_label}}`؛ تماس: `{{contact_*}}` و `{{contacts_backtopage_urlencoded}}` (از `anbaryar_credit_contacts()`)؛ پیامک/تاریخچه: `{{sms_*}}`/`{{history_*}}` (از `anbaryar_credit_history()` و لاگ پیامک)؛ چک برگشتی: `{{cleared_cheque_*}}`/`{{bounced_cheque_*}}`.

---

## ۳) گزارش سررسید و مانده — `credit/report.php` (۲۶۹ خط)

**هدف:** فهرست همه مشتریان بدهکار با مانده، سقف، درصد سقف رنگی و نزدیک‌ترین سررسید؛ با چهار فیلتر، جست‌وجوی نام، صفحه‌بندی و خروجی CSV/چاپ. کارت پایانی صفحه صریح می‌گوید فرمول کمیسیون بازاریاب هنوز قطعی نیست و هیچ گزارش کمیسیونی ساخته نمی‌شود (صداقت فروش).

**بلوک‌ها:** تیتر (در حالت چاپ زیرعنوان شمارشی)؛ ناوبری مشترک با کلید `report`؛ سه کارت KPI (مانده نسیه کل / مشتری بدهکار / از سقف گذشته با عدد قرمز)؛ نوار فیلتر (`.anbaryar-credit-nav`: همه `all` / سررسید امروز `due_today` / سررسید گذشته `overdue` / از سقف گذشته `over_limit`)؛ دکمه‌های «خروجی CSV» و «چاپ گزارش»؛ فرم GET جست‌وجو (`.anbaryar-noprint`)؛ بازخورد شمارشی جست‌وجو؛ جدول؛ صفحه‌بندی (`.anbaryar-noprint`)؛ کارت کمیسیون.

**فرم/تعامل:** تنها فرم، جست‌وجو است: GET به `report.php` با `filter` پنهان و `q` (نام مشتری). جست‌وجو فقط جدول را پالایه می‌کند؛ KPI و CSV از کل فیلتر می‌آیند (در حالت چاپ با جست‌وجوی فعال، KPI هم از زیرمجموعه جست‌وجو می‌آید). صفحه‌بندی: `page` و `perpage` ‏(۲۰/۵۰/۰=همه)؛ پیوند چاپ `perpage=0&print=1` می‌سازد و صفحه چاپ با اسکریپت درون‌خطی `window.print()` خودش چاپ را صدا می‌زند. خروجی CSV با `export=csv` است (پارامتر export، نه action) و سلول‌های متنی ضد تزریق فرمول‌اند.

**حالت‌ها:** خالیِ فیلتر: «مشتری بدهکاری با این فیلتر نیست.»؛ خالیِ جست‌وجو: «مشتری‌ای با این نام در این فهرست نیست.»؛ درصد سقف: بدون سقف «—»، وگرنه pill ‏ok/warn (≥۸۰٪)/bad (از سقف گذشته)؛ تأخیر: pill-bad «N روز تأخیر» یا «—». **دسترسی:** مدیر یا `facture/lire`؛ دامنه بازاریاب روی KPI و CSV هم اعمال می‌شود.

**جای‌نگهدارهای اصلی:** `{{report_filter}}`، `{{report_total_balance}}`/`{{report_debtor_count}}`/`{{report_over_limit_count}}` (از `anbaryar_credit_due_report()`)، `{{report_search_q}}`/`{{report_search_found_count}}`/`{{report_total_rows}}`، ردیف: `{{report_customer_id}}`/`{{report_customer_name}}`/`{{report_customer_balance}}`/`{{report_customer_limit}}`/`{{report_pct_pill_class}}`/`{{report_pct_text}}`/`{{report_nearest_due_jalali}}`/`{{report_overdue_days}}`/`{{report_open_count}}`، صفحه‌بندی: `{{page_from}}`/`{{page_to}}`/`{{page_prev}}`/`{{page_next}}`/`{{page_current_fa}}`/`{{report_perpage}}`.

---

## ۴) گروه‌های قیمت — `credit/groups.php` (۳۰۲ خط)

**هدف:** قیمت یکسان برای همه اعضای یک گروه مشتری (مثلاً سوپرمارکت‌ها). اولویت قیمت: ویژه تک‌مشتری > گروهی > سطح قیمت > پایه. فقط مدیر.

**بلوک‌ها:** تیتر + زیرعنوان اولویت قیمت؛ ناوبری مشترک با کلید `groups`؛ شرطیِ بنر هشدار سقف ۵۰۰ کالا؛ کارت «گروه تازه»؛ حالت خالی («هنوز گروهی ساخته نشده است.»)؛ و به‌ازای هر گروه یک کارت: تیتر گروه + شمار عضو + توضیح، فرم حذف گروه، pillهای اعضا (هرکدام با فرم درون‌خطی برداشتن)، فرم افزودن عضو، جدول قیمت‌های گروهی (شرطی)، فرم ثبت قیمت گروهی.

**فرم‌ها (همه POST به همان صفحه، با `token` پنهان؛ این صفحه `data-anbaryar-lock` ندارد):**

| action | فیلدها | قلاب/نکته |
|---|---|---|
| `create_group` | `label` (required)، `note` | — |
| `delete_group` | `groupid` | `onclick` دکمه: `confirm(...)` با نام گروه؛ فقط گروه خالی (بدون عضو و قیمت) حذف می‌شود، وگرنه خطای شمارشی |
| `remove_member` | `groupid`، `socid` | فرم درون pill عضو؛ `confirm('این مشتری از گروه برداشته شود؟')`؛ `aria-label` دکمه نام عضو را دارد |
| `add_member` | `groupid`، `socid` (select مشتری) | عضو تکراری پیام هشدار می‌گیرد، نه موفقیت |
| `delete_price` | `groupid`، `productid` | `confirm(...)` با نام کالا و مبلغ |
| `set_price` | `groupid`، `productid` (select کالا)، `price` (number، required) | فهرست کالا سقف ۵۰۰ دارد (با بنر هشدار) |

**حالت‌ها/دسترسی:** فقط `admin` (بدون حق جایگزین). خطاها با پیام‌های رویدادی دولیبار (`setEventMessages`) برمی‌گردند: نام گروه خالی، مشتری انتخاب‌نشده، قیمت نامعتبر، گروه پیدانشده و…

**جای‌نگهدارهای اصلی:** `{{group_id}}`/`{{group_label}}`/`{{group_note}}`/`{{group_members_count}}` (از `anbaryar_credit_groups()`)، `{{member_id}}`/`{{member_name}}`، `{{customer_id}}`/`{{customer_name}}`، `{{product_id}}`/`{{product_label}}`/`{{product_ref}}`، قیمت گروهی: `{{group_price_product_id}}`/`{{group_price_product_label}}`/`{{group_price_product_ref}}`/`{{group_price_amount}}`.

---

## ۵) درخواست‌های افزایش اعتبار — `credit/requests.php` (۸۹ خط)

**هدف:** صف مدیر برای تصمیم روی درخواست‌های افزایش سقف: تأیید سقف مشتری را به مبلغ درخواستی می‌رساند و در تاریخچه ثبت می‌شود؛ رد فقط وضعیت را عوض می‌کند. فقط مدیر.

**بلوک‌ها:** تیتر + پاراگراف راهنما؛ ناوبری مشترک با کلید `requests`؛ خالی: کارت «درخواستی در انتظار نیست.»؛ وگرنه کارت جدول (مشتری پیوند به پرونده مالی او / سقف کنونی / سقف درخواستی / دلیل / تاریخ درخواست جلالی با ساعت / سلول تصمیم).

**فرم تصمیم (در هر ردیف، POST به همان صفحه، `data-anbaryar-lock`):** پنهان `token` و `requestid`؛ `note` (text، اختیاری، «توضیح (اختیاری)»)؛ دو دکمه submit با `name="action"` و مقدار `approve` (primary) / `reject` (danger) — پس action در name/value دکمه است، نه فیلد پنهان. هر دو دکمه `onclick` ‏`confirm(...)` با نام مشتری و سقف درخواستی همان ردیف دارند.

**حالت‌ها/دسترسی:** فقط `admin`. حالت بارگذاری ندارد؛ پس از تصمیم، پیام رویدادی موفقیت/خطا می‌آید و صف دوباره خوانده می‌شود.

**جای‌نگهدارها:** `{{request_id}}`، `{{request_socid}}`، `{{request_customer}}`، `{{request_current_limit}}` (می‌تواند «—» باشد)، `{{request_requested_limit}}`، `{{request_reason}}` (خالی = «—»)، `{{request_date_jalali}}` (از `anbaryar_credit_pending_requests()`).

---

## ۶) فهرست چک‌ها — `credit/cheques.php` (۱۱۱ خط)

**هدف:** فهرست چک‌های دریافتی با میان‌برهای سررسید و حالت «نیازمند اقدام»، و درگاه ثبت چک تازه. این صفحه ناوبری اعتبار را ندارد؛ `anbaryar_module_nav_render()` را با یک آیتم «فهرست چک‌ها» صدا می‌زند و کل بدنه در `<div dir="rtl">` است. عنوان llxHeader هم پسوند «— انباریار» ندارد.

**بلوک‌ها:** ناوبری تک‌آیتمی؛ ردیف شش دکمه (ثبت چک دریافتی primary؛ همه چک‌های باز؛ چک‌های نیازمند اقدام `attention=1`؛ سررسید امروز `due=today`؛ سررسید گذشته `due=overdue`؛ تا ۷ روز آینده `due=next7`)؛ فرم GET فیلتر مشتری؛ جدول یا حالت خالی/خطا.

**فرم فیلتر:** GET به `cheques.php`، کلاس `anbaryar-card`: `socid` (number، `inputmode="numeric"`، برچسب «مشتری») + پنهان `due` (حفظ فیلتر سررسید) + پنهان `attention=1` (شرطی) + دکمه «اعمال فیلتر».

**حالت‌ها:** خطا فقط در حالت توجه: کارت با `role="alert"`: «خواندن چک‌های نیازمند اقدام ممکن نشد.»؛ خالی: «چکی برای نمایش وجود ندارد.»؛ وضعیت‌ها: ثبت‌شده/واگذار به بانک/وصول‌شده/برگشتی/عودت/نامشخص (در این صفحه بج pill ندارند، متن ساده‌اند). ردیف‌های خارج از دامنه بازاریاب در حلقه رندر رد می‌شوند. **دسترسی:** مدیر یا `facture/lire` + گارد دامنه.

**جای‌نگهدارها:** `{{cheques_socid}}`، `{{cheques_due_filter}}`، ردیف از `anbaryar_cheque_list()`/`anbaryar_cheque_attention_list()`: `{{cheque_sayadi}}`، `{{cheque_customer_name}}` (حذف‌شده = «مشتری حذف‌شده»)، `{{cheque_amount}}`، `{{cheque_due_jalali}}`، `{{cheque_status_label}}`، `{{cheque_id}}`.

---

## ۷) کارت چک — `credit/cheque_card.php` (۲۱۸ خط)

**هدف:** ثبت چک دریافتی، نمایش جزئیات و تاریخچه وضعیت یک چک، و تغییر وضعیت آن (ثبت‌شده → واگذار به بانک/وصول/برگشتی/عودت و مسیرهای مجاز بعدی). بدون ناوبری درون‌ماژولی؛ بدنه در `<div dir="rtl">`؛ تنها صفحه این بخش که `jalali-picker.css`/`jalali-picker.js` را بارگذاری می‌کند.

**حالت‌ها و بلوک‌ها:**
- بدون `action=create` و بدون `action=view&id>0`: redirect به `cheques.php` (HTML ندارد).
- **create:** بنرهای خطای اعتبارسنجی (بالای کارت) + کارت فرم ثبت با ۸ فیلد ترتیبی که با حلقه روی آرایه فیلدهای سورس ساخته می‌شوند + یادداشت ثابت اتصال فاکتور + نوار چسبان با دکمه ثبت. ساخت چک بدون حق نوشتن (`facture/creer` یا مدیر) ممنوع است.
- **view:** کارت جزئیات (صیادی، مشتری، بانک — شعبه، مبلغ، سررسید جلالی، وضعیت)، «فاکتورهای مرتبط» (خالی: «فاکتوری متصل نیست.»)، «تاریخچه وضعیت» (هر رویداد: «از ← به — تاریخ جلالی»؛ رویداد اول «ثبت اولیه»)، و فرم تغییر وضعیت (شرطی). چک پیدانشده: کارت «چک پیدا نشد.»

**فرم‌ها:**

| فرم | method / action | فیلدها |
|---|---|---|
| ثبت چک | POST به `cheque_card.php` ، `data-anbaryar-lock` | `token`، `action=create`؛ `sayadi` (text)، `bank` (text)، `branch` (text)، `account_iban` (text)، `amount` (number, min=1)، `due_date` (text جلالی)، `drawer_name` (text)، `socid` (number) — هر ۸ فیلد `required`؛ فیلد `invoice_ids[]` در POST پشتیبانی می‌شود ولی در این فرم فیلدی برایش ارائه نشده است |
| تغییر وضعیت | POST به `cheque_card.php` ، `data-anbaryar-lock` | `token`، `action=transition`، `id`؛ `to_status` (select؛ گزینه‌ها به وضعیت جاری بستگی دارند: از registered هر چهار، از deposited سه‌تا، از cleared فقط bounced)، `action_date` (text جلالی، اختیاری، placeholder ‏«۱۴۰۵/۰۹/۰۹») |

**اعتبارسنجی/خطا:** صیادی ۱۶ رقمی («شناسه صیادی باید ۱۶ رقم باشد.»)، مبلغ > ۰، تاریخ جلالی معتبر (تبدیل سرورساید به میلادی)؛ خطای تغییر وضعیت: «تغییر وضعیت انتخاب‌شده مجاز نیست.» پس از POST ناموفق مقادیر پست‌شده در فرم برمی‌گردند. موفق: redirect به نمای همان چک. **قلاب JS:** اسکریپت درون‌خطی انتهای صفحه روی `DOMContentLoaded` برای `due_date` و `action_date` ‏`AnbaryarJalali.attach(el, id+"_")` می‌زند، دکمه «بستن تقویم» (`.ajp-btn`) به `.ajp-foot` پاپ‌آپ اضافه می‌کند و Escape پاپ‌آپ را می‌بندد. **دسترسی:** خواندن: مدیر یا `facture/lire`؛ نوشتن: مدیر یا `facture/creer` + گارد دامنه.

**جای‌نگهدارها:** ورودی‌ها: `{{cheque_sayadi_input}}`/`{{cheque_bank_input}}`/`{{cheque_branch_input}}`/`{{cheque_iban_input}}`/`{{cheque_amount_input}}`/`{{cheque_due_input}}`/`{{cheque_drawer_input}}`/`{{cheque_socid_input}}` و `{{cheque_form_error}}`؛ نمایش از `anbaryar_cheque_get()`: `{{cheque_id}}`/`{{cheque_sayadi}}`/`{{cheque_customer_name}}`/`{{cheque_bank}}`/`{{cheque_branch}}`/`{{cheque_amount}}`/`{{cheque_due_jalali}}`/`{{cheque_status_label}}`/`{{cheque_invoices_text}}`/`{{cheque_action_date_input}}` و رویداد: `{{event_from_label}}`/`{{event_to_label}}`/`{{event_date_jalali}}`.

---

## ۸) چاپ — `credit/print.php` (۳۸۳ خط)

**هدف:** قالب چاپی A4 فارسی سه سند روی یک اسکلت: فاکتور فروش (`type=facture&facid=`)، پیش‌فاکتور (`type=propale&propalid=` — Propale عملی دولیبار) و صورت‌حساب مشتری (`type=statement&socid=`). سند مستقل بدون قاب دولیبار؛ فونت وزیرمتن خودمیزبان از `css/anbaryar.css`.

**بلوک‌ها (facture/propale):** دکمه چاپ `.anbaryar-print-actions` (در چاپ مخفی)؛ سربرگ `.anbaryar-print-head` با ردیف عنوان + بج وضعیت (`.anbaryar-print-title-row`)، شماره، تاریخ جلالی، سررسید (فاکتور) یا «اعتبار قیمت تا» (پیش‌فاکتور)، توضیحات (شرطی) و بلوک فروشنده؛ خطوط خریدار (نام/نشانی/تلفن/موبایل — هرکدام شرطی)؛ جدول اقلام در `.anbaryar-print-table-wrap` (ردیف/شرح کالا/تعداد/قیمت واحد/تخفیف ٪/مالیات ٪/جمع)؛ جمع‌ها `.anbaryar-print-totals` (جمع اقلام/مالیات/مبلغ نهایی)؛ امضاها `.anbaryar-print-sign` (مهر و امضای فروشنده / امضای خریدار).

**بج‌های وضعیت فاکتور:** پیش‌نویس/پیش‌نویس برگشت pill-warn؛ لغوشده/برگشت pill-bad؛ پرداخت‌شده pill-ok؛ تأییدشده pill-info. **پیش‌فاکتور:** پیش‌نویس warn؛ تأییدشده info؛ پذیرفته‌شده/فاکتور‌شده ok؛ ردشده/لغوشده bad؛ نامشخص info.

**گونه statement:** سربرگ «صورت‌حساب مشتری» + تاریخ صدور؛ همان بلوک فروشنده/خریدار؛ نوار خلاصه سه‌تایی (مانده کل / سقف اعتبار / درصد مصرف سقف — سقف یا درصد بدون سقف «—»)؛ جدول «فاکتورهای باز» (۸ ستون؛ خالی: ردیف «فاکتور بازی ندارد — بدهی این مشتری صفر است.»)؛ «پرداخت‌های اخیر» (فقط ۱۰ پرداخت آخر + زیرعنوان شمار کل وقتی بیشتر است؛ خالی: «پرداختی ثبت نشده است.»)؛ جمع «مانده قابل پرداخت»؛ امضاها.

**حالت‌ها/دسترسی:** سند یا مشتری پیدانشده و مشتری خارج از دامنه با `accessforbidden()` تمام می‌شود (صفحه چاپی رندر نمی‌شود)؛ دسترسی خواندن: مدیر یا `facture/lire`. حالت بارگذاری/فرم ندارد؛ تنها تعامل دکمه چاپ (`window.print()`). قواعد چاپ: `@page A4` با حاشیه 12mm، تکرار سربرگ جدول، جلوگیری از شکستن ردیف/جمع/امضا.

**جای‌نگهدارها:** سند: `{{doc_title}}`/`{{doc_ref}}`/`{{doc_date_jalali}}`/`{{doc_due_jalali}}`/`{{doc_status_label}}`/`{{doc_status_pill_class}}`/`{{doc_note_public}}`/`{{doc_total_ht}}`/`{{doc_total_vat}}`/`{{doc_total_ttc}}`؛ فروشنده/خریدار: `{{seller_name}}`/`{{seller_address}}`/`{{seller_phone}}`/`{{buyer_name}}`/`{{buyer_address}}`/`{{buyer_phone}}`/`{{buyer_mobile}}`؛ خط: `{{line_row_no_fa}}`/`{{line_label}}`/`{{line_qty_fa}}`/`{{line_unit_price}}`/`{{line_discount_pct_fa}}`/`{{line_vat_pct_fa}}`/`{{line_total_ttc}}`؛ صورت‌حساب: `{{stmt_*}}` (از `anbaryar_credit_balance()`/`anbaryar_credit_pct()`/`anbaryar_credit_open_invoices()`/`anbaryar_credit_payments()`).

---

## نقشه جای‌نگهدارها (جمع‌بندی)

در `page.html` در مجموع **۲۸۸ کاربرد** و **۱۸۶ جای‌نگهدار یکتا** با الگوی `{{...}}` هست (شمارش ماشینی روی فایل نهایی). `{{csrf_token}}` در همه فرم‌های POST مشترک است (مقدار `newToken()`). نگاشت هر خانواده در بخش همان صفحه آمده است؛ قاعده کلی: مبالغ از `anbaryar_credit_format_amount()`، تاریخ‌ها از توابع جلالی همان فایل/هدر، و داده‌های فهرستی از توابع `anbaryar_credit_*` در `lib/credit.php` و `anbaryar_cheque_*` در `class/cheque.class.php` می‌آیند.

## اسکرین‌شات‌ها و کمبودها

پوشه `screenshots/` شش فایل از تور ۲ دسامبر ۲۰۲۶ دارد (روشن، دسکتاپ؛ داده آزمایشی نصب تست):

| فایل | صفحه |
|---|---|
| `04-invoice-new.png` | فاکتور جدید (new-invoice) |
| `05-credit-balance.png` | مانده مشتری (balance) |
| `06-credit-report.png` | گزارش سررسید و مانده (report) |
| `07-price-groups.png` | گروه‌های قیمت (groups) |
| `08-credit-requests.png` | درخواست‌های افزایش اعتبار (requests) |
| `09-cheques.png` | فهرست چک‌ها (cheques) |

**اسکرین‌شات موجود نیست:** برای `cheque_card.php` (ثبت/نمایش چک) و `print.php` (هر سه گونه چاپ) هیچ اسکرین‌شاتی در تور ۲ دسامبر نیست؛ نمای دارک، موبایل 390px و حالت پر از داده هم برای هیچ‌کدام از ۸ صفحه وجود ندارد. گرفتنشان نیازمند هاست تست زنده است که هنگام ساخت این بسته پایین بود؛ این نماها از روی حدس بازسازی نشده‌اند. زبانه‌های balance به‌جز نمای پیش‌فرض هم اسکرین‌شات جدا ندارند.

شکاف‌های استخراج: (۱) قاب دولیبار (نوبار/سایدبار/فوتر) در این بسته تکرار نشده و مرجعش بسته پایلوت داشبورد است؛ (۲) خروجی‌های غیرHTML (CSV گزارش و CSV صورت‌حساب) فقط در متن SPEC مستند شده‌اند، فایل نمونه ندارند؛ (۳) HTML ردیف‌های ساخته‌شده با JS در new-invoice (ردیف قلم و نتیجه جست‌وجو) از روی رشته‌های خروجی همان توابع JS سورس بازسازی شده است، نه از رندر زنده.

## درباره section.css

`section.css` گزیده مبدأدار است، نه کل پوسته. بلوک‌ها به ترتیب فایل:

1. **سبک کامپوننت‌های اعتبار** — از تابع `anbaryar_credit_styles()` در `htdocs/anbaryar/credit/_credit_head.php` (خط‌های ۱۱۸ تا ۲۳۲؛ در سورس رشته الحاقی PHP است و این‌جا بازچیده‌شده به CSS خوانا آمده): ناوبری `.anbaryar-credit-nav`، کارت، دکمه‌ها، بنرها، نوار درصد، KPI، جدول، pillها، ورودی، انتخاب‌گر مشتری، برچسب، نوار چسبان، قواعد موبایل کارت‌جدول (≤768px) و چاپ.
2. **قواعد درون‌خطی صفحه‌ها** — `<style>` تک‌خطی new-invoice.php و balance.php (چسبان‌ماندن `.anbaryar-sticky-cta` و `padding-bottom:132px` برای `#anbaryar-invoice-form` و `#anbaryar-payform > form`).
3. **سبک چاپ** — از تابع `anbaryar_print_doc_styles()` در `htdocs/anbaryar/credit/print.php` (خط‌های ۵۷ تا ۹۱، بازچیده‌شده): خانواده `.anbaryar-print*` و قواعد `@page`/`@media print`.
4. **گزیده `htdocs/anbaryar/css/anbaryar-shell.css`** با بازه‌های دقیق: توکن‌های روشن (خط‌های ۹–۱۰۲)، توکن‌های دارک یزدینا (۱۰۳–۱۸۳)، پایه و اسکلت (۱۸۴–۲۲۸)، کارت/جدول/فرم/دکمه عمومی (۶۰۵–۷۵۲)، نشانگرهای وضعیت (۷۵۳–۸۳۳)، دسترس‌پذیری و موبایل (۱۶۰۳–۱۷۴۲)، بی‌کروم‌کردن `.fiche` و چاپ (۲۳۴۴–۲۴۱۲)، نازک‌سازی تب‌های ناوبری اعتبار GEMINI-MIN-2 (۲۴۱۳–۲۵۲۰)، دارک‌مود تب‌های اعتبار (۶۲۶۳–۶۲۹۰).
5. **کل `htdocs/anbaryar/css/jalali-picker.css`** (خط‌های ۱ تا ۲۳۳) — فقط کارت چک آن را بارگذاری می‌کند.

روی هر بلوک در خود فایل، سربرگ کامنتی مبدأ (فایل + بازه خط) هست. بازه‌های حذف‌شده پوسته مربوط به صفحه‌های دیگر (داشبورد، انبار، ورود، گزارش‌ها و…) است؛ اگر بازنویس به قاعده‌ای ارجاع‌نشده برخورد کرد، مبدأش فایل کامل پوسته است. استایل‌های درون‌خطی `style="..."` روی عناصر (چیدمان flex و فاصله‌ها) عین سورس داخل `page.html` مانده‌اند و در section.css تکرار نشده‌اند.
