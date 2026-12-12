# رادارکد (RadarCode)

سایت خبری فارسی و راست‌چین برای اخبار فناوری، هوش مصنوعی و برنامه‌نویسی.
این پروژه یک تمرین برای بازسازی یک طرح واقعی با **HTML + Tailwind CSS v4** است (بدون جاوااسکریپت).

## ویژگی‌ها

- طرح راست‌چین (`dir="rtl"`) با فونت Vazirmatn
- ریسپانسیو: موبایل، تبلت و لپ‌تاپ
  - موبایل و تبلت: نوار ناوبری پایین با دکمه جستجوی شناور
  - لپ‌تاپ (`lg` به بالا): ناوبری در هدر، بنر دو ستونه، بخش خبرنامه دو ستونه
- هدر چسبان (sticky) که بعد از اسکرول خبر فوری بالای صفحه می‌ماند
- آیکون‌ها از [Remix Icon](https://remixicon.com)
- لینک‌دهی داخلی با anchor (`#top`، `#search`، `#latest-news`، `#newsletter`)

## ساختار پروژه

```
.
├── index.html        # صفحه اصلی
├── input.css         # ورودی Tailwind (توکن‌های رنگ و CSS دستی)
├── output.css        # خروجی ساخته‌شده (نباید دستی ویرایش شود)
├── package.json
└── assets/
    ├── font/         # Vazirmatn
    ├── icons/        # favicon.svg
    └── images/       # عکس‌های خبرها
```

## اجرای پروژه

پیش‌نیاز: Node.js نسخه ۲۰ یا بالاتر.

```bash
npm install
npm run dev      # ساخت output.css و دنبال‌کردن تغییرات
```

سپس `index.html` را در مرورگر باز کن (یا با Live Server).

برای خروجی نهایی (فشرده):

```bash
npm run build
```

> اسکریپت‌های پیشنهادی در `package.json`:
>
> ```json
> "scripts": {
>   "dev": "tailwindcss -i ./input.css -o ./output.css --watch",
>   "build": "tailwindcss -i ./input.css -o ./output.css --minify"
> }
> ```

## توکن‌های طراحی

در `input.css` داخل `@theme` تعریف شده‌اند:

| توکن | مقدار | کاربرد |
|---|---|---|
| `brand-900` | `#082b58` | پس‌زمینه تیره (خبر فوری، بنر، خبرنامه) |
| `brand-700` | `#0b4d91` | لینک‌ها و دسته‌بندی‌ها |
| `accent` | `#f97316` | دکمه‌ها و نشان‌ها |
| `accent-600` | `#ea580c` | hover و حرف «کد» در لوگو |
| `ink` | `#111827` | متن اصلی |
| `paper` | `#f8fafc` | پس‌زمینه صفحه |
| `gray` | `#e5e7eb` | خطوط و border |

## نقاط شکست (breakpoints)

| پیشوند | عرض |
|---|---|
| (بدون پیشوند) | موبایل |
| `sm:` | ۶۴۰ پیکسل |
| `md:` | ۷۶۸ پیکسل (تبلت) |
| `lg:` | ۱۰۲۴ پیکسل (لپ‌تاپ) |

## کارهای باقی‌مانده

- [ ] ساخت صفحه‌های «مقالات»، «ذخیره‌ها» و صفحه جزئیات خبر (لینک‌ها فعلاً `#` هستند)
- [ ] گرفتن نسخه variable فونت Vazirmatn برای وزن‌های واقعی
- [ ] بهینه‌سازی عکس‌ها (WebP و عرض کمتر)
- [ ] عکس جداگانه برای هر خبر

## منابع و مجوزها

- فونت [Vazirmatn](https://github.com/rastikerdar/vazirmatn) — مجوز OFL
- آیکون‌ها [Remix Icon](https://github.com/Remix-Design/remixicon) — مجوز Apache 2.0
- [Tailwind CSS](https://tailwindcss.com) — مجوز MIT
