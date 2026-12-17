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
