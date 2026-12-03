# روان ستور PRO كتطبيق مستقل

التطبيق كله في هذا المجلد. تحتاج حساب جوجل (للسحابة) وحساب GitHub (للاستضافة المجانية). الخطوات كلها تتم من الجوال.
راجع حدود الخطة المجانية في https://firebase.google.com/pricing قبل البدء.

## 1) إنشاء مشروع Firebase (من متصفح الجوال)
1. افتح https://console.firebase.google.com وسجل بحساب جيميل ثم Add project وسمّه مثلاً `rawan-store` (عطّل Analytics).
2. Build ثم Authentication ثم Get started ثم Sign-in method ثم Google ثم Enable ثم اختر بريدك ثم Save.
3. Build ثم Firestore Database ثم Create database. اختر موقعاً قريباً ووضع Production.
4. تبويب Rules: امسح المحتوى والصق محتوى `firestore.rules` بعد تغيير `OWNER@gmail.com` و`CASHIER@gmail.com` إلى الإيميلات الحقيقية ثم Publish. كل من ليس في القائمة لا يقرأ ولا يكتب.
5. Project settings (الترس) ثم Your apps ثم أيقونة الويب `</>` وسمّ التطبيق، وانسخ قيم `firebaseConfig`.
6. ملف `firebase-config.js` جاهز بمفاتيح مشروعك (rawan-store-ce238)، لا يحتاج تعديل.

## 2) الاستضافة المجانية على GitHub Pages (بدون كمبيوتر)
1. من مدير الملفات في الجوال فكّ ضغط الملف الزيب.
2. افتح https://github.com وأنشئ حساباً ثم New repository باسم `rawan-store` (Public).
3. في المتصفح فعّل «موقع سطح المكتب» إن لزم، ثم Add file ثم Upload files، واختر كل ملفات المجلد (index.html، sw.js، manifest.webmanifest، firebase-config.js، الأيقونات الثلاث) ثم Commit changes. ملفات README وfirestore.rules وfirebase.json لا تلزم هنا.
4. Settings ثم Pages ثم Branch: main ثم Save. بعد دقيقة يظهر رابط مثل `https://اسمك.github.io/rawan-store/`.
5. ارجع إلى Firebase: Authentication ثم Settings ثم Authorized domains ثم Add domain وأضف `اسمك.github.io`.

بديل من الكمبيوتر (Firebase Hosting): `npm install -g firebase-tools` ثم `firebase login` ثم `firebase use --add` ثم `firebase deploy --only hosting,firestore`.

## 3) التثبيت على الجهاز
- أندرويد (كروم): افتح الرابط وسجّل الدخول ثم القائمة ⋮ ثم «تثبيت التطبيق» أو «إضافة إلى الشاشة الرئيسية».
- آيفون (سفاري): زر المشاركة ثم «إضافة إلى الشاشة الرئيسية».
بعد التثبيت يفتح بشاشة كاملة وبأيقونة روان ستور.

## 4) نقل بياناتك من نسخة Claude (اختياري)
في نسخة Claude: الإعدادات ثم «تنزيل نسخة احتياطية». ملاحظة: استرجاع هذا الملف داخل النسخة المستقلة غير مبرمج بعد، فجرّب أولاً ببيانات تجريبية وأخبرني إن أردت إضافته.

## بعد أي تعديل لاحق على الملفات
غيّر رقم `VERSION` في `sw.js` (مثلاً rawan-pro-v2) ثم أعد الرفع.

## نقاط مهمة
- الحماية الفعلية: تسجيل الدخول بجيميل وقواعد Firestore. أي بريد في القائمة يستطيع تقنياً قراءة كل البيانات.
- الرموز السرية وصلاحيات المدير والكاشير داخل التطبيق قفل للواجهة فقط وليست حماية حقيقية للبيانات.
- الكود عام على GitHub لكنه لا يحوي بيانات. المفاتيح في `firebase-config.js` ليست سرية.
- العمل بدون إنترنت: العمليات تحفظ على الجهاز وتتزامن عند عودة الاتصال. لا تمسح بيانات المتصفح قبل المزامنة.
- نزّل نسخة احتياطية أسبوعياً على الأقل، وجرّب ببيانات تجريبية وقارن الأرقام بحسابك.
- الخط العربي يحتاج اتصالاً بالإنترنت أول مرة.
