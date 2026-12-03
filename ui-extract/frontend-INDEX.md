# ایندکس قلمرو فرانت Vue بازارین — ui-extract/frontend

قلمرو: ریپوی **zagros-frontend** (شاخه main)، اپ **بازارین** (`apps/bazarin/`). مبدأ استخراج: کپی محلی `~/workspace/anbaryar/agy/frontend/` (فقط‌خواندنی؛ بدون build و بدون نصب).

روتر اپ hash-based و داخلی است (`apps/bazarin/src/router.ts` — بدون vue-router): ۱۴ نام مسیر قطعی در تایپ `RouteName` و تابع `parseHash`. صفحه‌ها در `apps/bazarin/src/pages/` و پوسته در پکیج `@zagros/shell` است. هر صفحه دقیقاً یک فایل ‎.vue متناظر دارد.

## فهرست مسیرها

| # | مسیر (hash) | نام روتر | فایل ‎.vue مبنا | پوشه بسته | وضعیت |
|---|---|---|---|---|---|
| — | (قاب همه صفحه‌ها) | — | `apps/bazarin/src/App.vue` + `packages/shell/src/components/{AppShell,HeaderBar,SidebarMenu}.vue` | `frontend-shell/` | کامل — بدون اسکرین‌شات |
| ۱ | `#/home` | home | `src/pages/HomePage.vue` | `frontend-home/` | کامل — بدون اسکرین‌شات |
| ۲ | `#/login` (+ `?mode=otp\|password`) | login | `src/pages/LoginPage.vue` | `frontend-login/` | کامل — بدون اسکرین‌شات |
| ۳ | `#/catalog` | catalog | `src/pages/CatalogPage.vue` | `frontend-catalog/` | کامل — بدون اسکرین‌شات |
| ۴ | `#/product/:id` | product | `src/pages/ProductDetailPage.vue` | `frontend-product/` | کامل — بدون اسکرین‌شات |
| ۵ | `#/cart` | cart | `src/pages/CartPage.vue` | `frontend-cart/` | کامل — بدون اسکرین‌شات |
| ۶ | `#/checkout` | checkout | `src/pages/CheckoutPage.vue` | `frontend-checkout/` | کامل — بدون اسکرین‌شات |
| ۷ | `#/wishlist` | wishlist | `src/pages/WishlistPage.vue` | `frontend-wishlist/` | کامل — بدون اسکرین‌شات |
| ۸ | `#/addresses` | addresses | `src/pages/AddressesPage.vue` | `frontend-addresses/` | کامل — بدون اسکرین‌شات |
| ۹ | `#/notifications` | notifications | `src/pages/NotificationsPage.vue` | `frontend-notifications/` | کامل — بدون اسکرین‌شات |
| ۱۰ | `#/club` | club | `src/pages/ClubPage.vue` | `frontend-club/` | کامل — بدون اسکرین‌شات |
| ۱۱ | `#/orders` | orders | `src/pages/OrdersPage.vue` | `frontend-orders/` | کامل — بدون اسکرین‌شات |
| ۱۲ | `#/order/:id` | order | `src/pages/OrderDetailPage.vue` | `frontend-order/` | کامل — بدون اسکرین‌شات |
| ۱۳ | `#/profile` | profile | `src/pages/ProfilePage.vue` | `frontend-profile/` | کامل — بدون اسکرین‌شات |
| ۱۴ | `#/settings` | settings | `src/pages/SettingsPage.vue` | `frontend-settings/` | کامل — بدون اسکرین‌شات |

## قالب هر بسته

- `page.html` — ساختار رندرشده قالب ‎.vue (کامپوننت‌های Zag به HTML نهایی‌شان باز شده‌اند و با کامنت مشخص‌اند)؛ مقادیر پویا جای‌نگهدار `{{...}}` گرفته‌اند.
- `section.css` — استایل‌های مؤثر بر همان صفحه: هیچ‌یک از ۱۴ صفحه ‎.vue استایل scoped ندارد؛ همه استایل صفحه‌ها از `apps/bazarin/src/style.css` (کلاس‌های ‎`.bz-*`) می‌آید و در هر بسته فقط بلوک‌های مصرف‌شده همان صفحه با سربرگ مبدأ آمده است. استایل کامپوننت‌های Zag و پوسته در بسته `frontend-shell` است.
- `SPEC.md` — هدف، بلوک‌ها/کامپوننت‌ها، حالت‌ها، استورها و کلیدهای localStorage، تعامل‌ها، نقشه جای‌نگهدارها و قیود.

## یافت‌نشد / انحراف از قالب

- **فایل `component.vue`:** در قالب مأموریت خواسته شده بود فایل ‎.vue اصلی عیناً کنار هر بسته کپی شود. کپی لفظ‌به‌لفظ فایل‌های این درخت سورس به‌علت محدودیت امنیتی محیط اجرا (execution-risk روی محتوای کلون) انجام نشد؛ به‌جای آن، مسیر دقیق فایل مبنا در SPEC هر بسته ثبت است و ساختار کامل قالب در `page.html` بازسازی شده است. بازنویس برای دیدن سورس اصلی باید به همان مسیر در ریپوی zagros-frontend رجوع کند.
- **اپ دوم `apps/catalog/`:** اسکلت خالی است — فقط یک صفحه پایه با یک تیتر («کاتالوگ کامپوننت زاگرس») در `apps/catalog/src/App.vue`؛ هیچ مسیر یا صفحه واقعی ندارد و بسته‌ای برایش ساخته نشد.
- **اسکرین‌شات:** برای هیچ صفحه‌ای اسکرین‌شات موجود نیست (هاست/محیط اجرا در دسترس نبود)؛ در SPEC هر بسته صریح ثبت شده است.

## جمع‌بندی قلمرو

۱۴ از ۱۴ مسیر روتر پوشش داده شد + ۱ بسته پوسته/کامپوننت‌های مشترک = ۱۵ بسته. داده همه صفحه‌ها در این نسخه از آداپتر نمونه درون‌حافظه‌ای (`src/data/sampleAdapter.ts` و `src/data/authAdapter.ts`) می‌آید و هیچ فراخوانی شبکه‌ای واقعی وجود ندارد؛ استورها محلی‌اند (بخشی با localStorage، بخشی فقط درون‌حافظه‌ای — جزئیات در SPEC هر صفحه).
