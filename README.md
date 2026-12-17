# 🤖 کلاس پلتفرم ربات سروش (SoroushBot)

کلاس PHP سبک و کامل برای ارتباط با **API بات سروش‌پلاس** (`api.splus.ir`) — طراحی‌شده برای توسعه‌دهندگانی که می‌خواهند ربات‌های سروش‌پلاس بسازند.

> ساخته‌شده با ❤️ توسط **صائب خانزاده** — [skhanzadeh.ir](https://skhanzadeh.ir)

---

## ✨ ویژگی‌ها

- ✅ پشتیبانی کامل از **API بات سروش‌پلاس** (نسخه رسمی)
- ✅ ارسال درخواست با `application/json` و `multipart/form-data`
- ✅ مدیریت کامل خطا در چهار لایه: **ورودی، cURL، JSON، API**
- ✅ پشتیبانی از **Webhook** و **Long Polling** (`getUpdates`)
- ✅ مدیریت خطای **Rate Limit (429)** با استخراج خودکار `retry_after`
- ✅ ذخیره‌سازی `lastError` برای دیباگ دقیق
- ✅ سازگار با **UTF-8** و متن‌های فارسی
- ✅ خواندن امن `php://input` با بررسی خطای JSON
- ✅ سازنده‌های صفحه‌کلید (`ReplyKeyboard` و `InlineKeyboard`)
- ✅ متدهای کمکی برای خواندن امن فیلدهای `Update` (بدون خطای undefined index)

---

## 📦 نصب

### روش ۱: دانلود مستقیم

فایل `SoroushBot.php` را در پروژه خود قرار دهید و آن را require کنید:

```php
require_once 'SoroushBot.php';
```
### نمونه کد ساده دریافت و فرستادن پیام :

```PHP

<?php
/**
 * ربات نمونه سروش‌پلاس — دریافت و ارسال پیام
 * نویسنده: صائب خانزاده — https://skhanzadeh.ir
 * نسخه: ۱
 */
require_once 'SoroushBot.php';

$bot = new SoroushBot('YOUR_BOT_TOKEN'); // ← توکن ربات خود را اینجا قرار دهید

// فقط پیام‌های متنی را پردازش کن
if (!$bot->isMessage() || $bot->messageType() !== 'text') {
    exit;
}

$chatId = $bot->chatId();
$text   = trim($bot->text());
$name   = $bot->firstName() ?? 'کاربر';

// مسیریابی ساده بر اساس دستور
switch (true) {

    // /start
    case $text === '/start':
        $bot->sendMessage([
            'chat_id' => $chatId,
            'text'    => "سلام {$name}! 👋\nبه ربات نمونه خوش آمدید.\n\nدستورات:\n/start - شروع\n/help - راهنما\n/time - ساعت فعلی\n/about - درباره ربات\n\nهر پیام دیگری بفرستید تا echo شود.",
        ]);
        break;

    // /help
    case $text === '/help':
        $bot->sendMessage([
            'chat_id' => $chatId,
            'text'    => "📖 راهنما:\n/start — شروع\n/help — همین پیام\n/time — ساعت فعلی\n/about — درباره ربات",
        ]);
        break;

    // /time
    case $text === '/time':
        $bot->sendMessage([
            'chat_id' => $chatId,
            'text'    => "🕐 ساعت فعلی: " . date('Y-m-d H:i:s'),
        ]);
        break;

    // /about
    case $text === '/about':
        $bot->sendMessage([
            'chat_id' => $chatId,
            'text'    => "🤖 ربات نمونه سروش‌پلاس\nساخته‌شده توسط صائب خانزاده\n🌐 https://skhanzadeh.ir",
            'reply_markup' => $bot->buildInlineKeyBoard([
                [
                    $bot->buildInlineKeyboardButton('🌐 وب‌سایت', url: 'https://skhanzadeh.ir'),
                ],
            ]),
        ]);
        break;

    // هر پیام دیگر → echo
    default:
        $bot->sendMessage([
            'chat_id' => $chatId,
            'text'    => "🔁 شما گفتید:\n{$text}",
        ]);
        break;
}
