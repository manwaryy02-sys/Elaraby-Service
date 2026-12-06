تشغيل نسخة PWA — العربي
1) أنشئ مشروع Firebase مجاني (console.firebase.google.com) ثم Build > Firestore Database > Create (Production mode).
2) Project settings > Your apps > Web (</>) وانسخ الإعدادات داخل ملف config.js.
3) Firestore > Rules: ألصق القواعد التالية ثم Publish:
   rules_version = '2';
   service cloud.firestore { match /databases/{d}/documents {
     match /{col}/{doc} { allow read, write: if col in ['orders','users','photos']; } } }
   (القواعد مفتوحة للتجربة؛ للحماية الكاملة أضف Firebase Authentication لاحقًا.)
4) ارفع كل ملفات المجلد على استضافة HTTPS (Firebase Hosting أو Netlify أو GitHub Pages).
5) افتح الرابط على الموبايل: Chrome > "تثبيت التطبيق"، أو Safari > مشاركة > "إضافة إلى الشاشة الرئيسية".
أول مرة: أنشئ حساب مدير خدمة العملاء (رقم مصري +20)، ثم أضف المشرفين والفنيين.
