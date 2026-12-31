# Code Store

واجهة متجر Code Store ولوحة الإدارة.

## الملفات
- `index.html`: واجهة المتجر كاملة.

## النشر عبر GitHub Pages
1. افتح Settings ثم Pages.
2. اختر Deploy from a branch.
3. اختر الفرع main والمجلد /(root)، ثم Save.
4. انتظر ظهور رابط النشر في صفحة Pages.

## ربط Supabase
المتجر معدّ لاستخدام مشروع Supabase الحالي مع schema مستقل اسمه `codestore`. يجب إبقاء هذا المخطط ضمن Exposed schemas في إعدادات Data API. استخدم publishable key في الواجهة فقط، ولا تضع service_role key في ملفات الموقع.

## تنبيه
وجود الملفات على GitHub لا يثبت أن الموقع أو تسجيل الدخول أو الطلبات تعمل. اختبر هذه الوظائف قبل استقبال طلبات حقيقية.
