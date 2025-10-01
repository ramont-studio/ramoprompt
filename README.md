<div dir="rtl">

# راموپرامپت (RamoPrompt) - دستیار هوشمند مهندسی پرامپت

<p align="center">
یک ابزار جامع و هوشمند برای مهندسی و ساخت پرامپت‌های حرفه‌ای برای مدل‌های تولید تصویر و ویدیو. با راموپرامپت، ایده‌های خود را به سادگی به پرامپت‌های بهینه و ساختاریافته تبدیل کنید.
</p>

<p align="center">
  <a href="https://github.com/ramont-studio/ramoprompt/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
  </a>
  <a href="https://ai.google.dev/">
    <img src="https://img.shields.io/badge/AI-Google_Gemini-4285F4?logo=google" alt="Google Gemini">
  </a>
    <a href="https://cloud.google.com/vertex-ai/docs/generative-ai/image/overview">
    <img src="https://img.shields.io/badge/Preview-Google_Imagen-lightgrey?logo=google" alt="Google Imagen">
  </a>
  <a href="https://github.com/ramont-studio/ramoprompt/releases">
    <img src="https://img.shields.io/badge/Status-Beta-orange.svg" alt="Status">
  </a>
</p>

---

## 🖼️ گالری تصاویر

<table align="center">
  <tr>
    <td align="center" width="50%"><strong>نمای اصلی (حالت روشن)</strong></td>
    <td align="center" width="50%"><strong>نمای اصلی (حالت تاریک)</strong></td>
  </tr>
  <tr>
    <td valign="top"><img src="https://github.com/user-attachments/assets/d3254c64-a68b-4636-af25-f002c5ee4c7a" alt="RamoPrompt Light Mode"></td>
    <td valign="top"><img src="https://github.com/user-attachments/assets/3432c333-61fe-4835-8302-c9874bb26f5d" alt="RamoPrompt Dark Mode"></td>
  </tr>
  <tr>
    <td align="center"><strong>بخش تنظیمات</strong></td>
    <td align="center"><strong>کتابخانه پرامپت هوشمند</strong></td>
  </tr>
  <tr>
    <td valign="top"><img src="https://github.com/user-attachments/assets/6fcf66d6-f08a-4db7-b303-e44ee54a78a9" alt="RamoPrompt Settings"></td>
    <td valign="top"><img src="https://github.com/user-attachments/assets/ebe92d25-0e37-42ba-9c96-65ef34c576f0" alt="Gemini Prompt Library"></td>
  </tr>
</table>

---

## 🎯 مشکل چیست و راموپرامپت چگونه آن را حل می‌کند؟
ساخت یک پرامپت خوب که دقیقاً همان خروجی مورد نظر را از مدل‌های هوش مصنوعی بگیرد، یک چالش است. جزئیات زیادی مثل سوژه، محیط، سبک هنری، نورپردازی و زاویه دوربین باید به درستی و به زبان انگلیسی در کنار هم قرار بگیرند.

**راموپرامپت** این فرآیند پیچیده را به یک تجربه ساده و هوشمند تبدیل می‌کند. شما ایده خود را به زبان فارسی وارد می‌کنید و ابزارهای هوشمند ما آن را به یک پرامپت حرفه‌ای و بهینه تبدیل می‌کنند.

## ✨ ویژگی‌های کلیدی

### ۱. ساختار هوشمند پرامپت
- **فرم هوشمند و دقیق:** یک فرم بخش‌بندی شده (شامل سوژه، محیط، سبک و...) به شما کمک می‌کند تا تمام جزئیات ایده خود را به صورت ساختاریافته وارد کنید.
- **ربات پرامپت‌ساز (PromptBot) 🤖:** کافیست ایده خود را به زبان ساده فارسی بنویسید؛ هوش مصنوعی کل فرم را بر اساس توضیحات شما تکمیل می‌کند.

### ۲. بهینه‌سازی و ترجمه با هوش مصنوعی
- **ترجمه و تکمیل هوشمند:** پس از تکمیل فرم، با یک کلیک، تمام ورودی‌های فارسی توسط **Gemini API** به یک پرامپت حرفه‌ای انگلیسی ترجمه، تکمیل و بهینه‌سازی می‌شود تا بهترین نتیجه را بگیرید.
- **کتابخانه پرامپت 📚:** پرامپت‌های خلاقانه و آماده برای تصویر و ویدیو که توسط هوش مصنوعی پیشنهاد می‌شوند تا از آنها ایده بگیرید.

### ۳. ابزارهای پیشرفته و خلاقانه
- **پیش‌نمایش زنده استایل 🎨:** همزمان با انتخاب سبک هنری، یک پیش‌نمایش بصری از آن سبک توسط مدل **Imagen** ساخته می‌شود تا قبل از ساخت نهایی، دید بهتری از خروجی داشته باشید.
- **مدیریت پیش‌تنظیم‌های استایل:** ترکیب‌های استایل مورد علاقه خود را ذخیره کنید تا در آینده با یک کلیک آن‌ها را روی پرامپت‌های جدید اعمال کنید.

### ۴. مدیریت داده و اتصال‌پذیری
- **ذخیره و بارگذاری (Import/Export):** پرامپت‌های خود را به صورت فایل `JSON` ذخیره کرده و بعداً دوباره بارگذاری کنید یا با دیگران به اشتراک بگذارید.
- **اتصال به ربات تلگرام 💬:** ربات تلگرام خود را متصل کنید و ایده‌هایتان را مستقیم در تلگرام برای ربات بفرستید تا پرامپت بهینه را در قالب `JSON` تحویل بگیرید.

### ۵. رابط کاربری مدرن و کاربرپسند
- **پشتیبانی از حالت تاریک و روشن (Dark/Light Mode).**
- **طراحی کاملاً واکنش‌گرا (Responsive)** برای استفاده راحت در موبایل و دسکتاپ.
- **راهنمای کامل و Tooltip** برای تمام بخش‌ها.
- **ناوبری شناور** برای دسترسی سریع به بخش‌های مختلف فرم.


## 🚀 راهنمای نصب و راه‌اندازی

برای اجرای این پروژه به صورت محلی (روی کامپیوتر خود)، مراحل زیر را دنبال کنید:

### ۱. پیش‌نیازها
- نصب [Node.js](https://nodejs.org/) (نسخه 18 یا بالاتر)
- نصب [pnpm](https://pnpm.io/installation) (با اجرای دستور `npm install -g pnpm`)
- کلید API از [Google AI Studio](https://aistudio.google.com/) برای Gemini و Imagen

### ۲. کلون کردن ریپازیتوری
ابتدا پروژه را از گیت‌هاب کلون کنید:
```bash
git clone https://github.com/ramont-studio/ramoprompt.git
