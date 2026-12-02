نسخة احتياطية كاملة من موقع المراجعات (النسخة الخاصة) — 2 ديسمبر 2026
=====================================================================

المحتوى: الموقع كاملًا كما هو منشور الآن (كل الصفحات والأسئلة والتصميم والفيديوهات).
لا يحتاج أي خادم أو قاعدة بيانات: ملفات ثابتة فقط (HTML/CSS/JS/MP4).

إعادة النشر على استضافة مجانية أخرى خلال دقائق:
1) فك ضغط الملف.
2) اختر واحدة:
   • Cloudflare Pages: dash.cloudflare.com ← Workers & Pages ← Create ← Pages ←
     Upload assets ← اسحب المجلد ← Deploy. (ملف _headers يعمل هنا تلقائيًا)
     أو من سطر الأوامر: npx wrangler pages deploy <المجلد> --project-name=اسم-المشروع
   • Netlify: app.netlify.com/drop ← اسحب المجلد وأفلته، يعطيك رابطًا فورًا.
   • Vercel: vercel.com ← Add New ← Project ← Upload، أو: npx vercel <المجلد>
   • GitHub Pages: ارفع الملفات لمستودع وفعّل Pages من Settings.
3) ملاحظة: ملف _headers خاص بـ Cloudflare؛ باقي الاستضافات تتجاهله
   (حماية إضافية فقط، الموقع يعمل بدونها).
4) كود الدخول للموقع يعمل كما هو من localStorage لكل متصفح.

English: Fully static backup. Unzip and drag the folder onto Cloudflare Pages
(Upload assets), netlify.com/drop, or Vercel to redeploy in minutes. No server
or database needed. The _headers file is Cloudflare-only and safely ignored
elsewhere.
