# مشخصات صفحه اعلان‌ها — SPEC (frontend-notifications)

## هدف

فهرست اعلان‌های کاربر با خواندن تکی/همه و حذف؛ همان داده‌ای که پاپ‌اور اعلان‌های هدر پوسته هم از آن تغذیه می‌شود.

## مبدأ در سورس

| نقش | مسیر |
|---|---|
| صفحه | `apps/bazarin/src/pages/NotificationsPage.vue` — ریشه صفحه `main.bz-page` است |
| مسیر | `#/notifications` — نام روتر `notifications`؛ عنوان پوسته: «اعلان‌ها» |
| داده | فقط استور محلی اعلان‌ها؛ واکشی شبکه‌ای ندارد (loading/error صفحه در عمل همیشه خالی‌اند) |

## بلوک‌ها

کارت «اعلان‌ها»: سربرگ با دکمه ghost «خواندن همه» (فقط وقتی خوانده‌نشده هست)؛ هر اعلان یک بنر (`.bz-banner`) — خوانده‌نشده با بوردر شروع آبی (`.bz-banner--info`): عنوان + بج primary «خوانده‌نشده»، توضیح، تاریخ جلالی ساخت، و اقدام‌های ghost «خوانده شد» (فقط خوانده‌نشده) و «حذف».

## حالت‌ها

- **empty:** «اعلانی ندارید.» + دکمه «مشاهدهٔ کاتالوگ».
- داده اولیه: اگر localStorage خالی باشد، ۵ اعلان نمونه بذرگذاری می‌شود (دو اعلان سیستمی نمونه + به‌روزرسانی سفارش‌ها و پیشنهاد ویژه).

## استورها

- `useNotifications` (`src/notifications.ts`) — کلید localStorage: ‏`anbaryar-bazarin-notifications-v1`؛ اکشن‌ها: `markAsRead`، ‏`markAllAsRead`، ‏`removeNotification`، ‏`clearNotifications`؛ شمارنده `unreadCount` بج هدر و منوی پوسته را تغذیه می‌کند. تایپ اعلان همان `ShellNotification` پکیج shell است (id, title, description?, href?, unread, createdAt?).

## نقشه جای‌نگهدارها

| جای‌نگهدار | مبدأ |
|---|---|
| `{{notification.id}}` / `{{notification.title}}` / `{{notification.description}}` | رکورد اعلان استور |
| `{{notification.created_jalali}}` | `formatJalali(new Date(createdAt))` |

## قیود

RTL و فارسی؛ تاریخ‌ها جلالی؛ موبایل 390px بدون اسکرول افقی (بنرها wrap می‌شوند)؛ دارک‌مود با توکن‌ها؛ صفر وابستگی خارجی.

## اسکرین‌شات

**اسکرین‌شات موجود نیست.**
