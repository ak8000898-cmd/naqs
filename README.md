# تطبيق طلبيات النواقص (مكارم · الكورنيش · المخزن)

## 1) إنشاء قاعدة البيانات (Firebase مجاني، بدون كارت)
1. ادخل console.firebase.google.com وأنشئ مشروع جديد (اوقف Google Analytics).
2. Build ← **Authentication** ← Get started ← Sign-in method ← فعّل **Email/Password** (ولا تفعّل Anonymous). ثم تبويب Users ← Add user وأنشئ 3 حسابات بالضبط:
   - makarem@naqs.app (مكارم)
   - corniche@naqs.app (الكورنيش)
   - store@naqs.app (المخزن)
   وضع لكل واحد كلمة مرور قوية مختلفة، وسلّمها لمدير المكان.
3. Build ← **Firestore Database** ← Create database ← اختر أقرب منطقة ← Production mode.
4. من تبويب **Rules** الصق محتوى ملف firestore.rules واضغط Publish.
5. من Project settings ← Your apps ← أيقونة الويب (</>) ← سجّل التطبيق وانسخ القيم (apiKey, authDomain, projectId, appId).
6. الصقها في ملف firebase-config.js.

## 2) النشر على GitHub Pages
1. أنشئ Repository جديد وارفع كل ملفات المجلد.
2. Settings ← Pages ← Source: Deploy from a branch ← main / root ← Save.
3. بعد دقيقة هيظهر الرابط: https://USERNAME.github.io/REPO/

## 3) التثبيت على الموبايل
افتح الرابط في Chrome ← القائمة ⋮ ← **إضافة إلى الشاشة الرئيسية** (iPhone: Safari ← مشاركة ← Add to Home Screen).
أول مرة: اختر مكانك (مكارم/الكورنيش/المخزن) واسمح بالإشعارات.

## ملاحظات
- الإشعارات تظهر لما التطبيق مفتوح أو في الخلفية القريبة. الإشعار وهو مقفول تمامًا يحتاج Cloud Functions أو خدمة push إضافية.
- الريبو على GitHub Pages المجاني لازم يكون Public، لكن البيانات محمية بالحسابات الثلاثة وقواعد Firestore، فالريبو مفيهوش أسرار. لا تضع كلمات المرور في أي ملف.
- كل مكان يدخل بكلمة مروره، فلا أحد يقدر يتصرف باسم مكان آخر من التطبيق.

## الأصناف
القائمة فيها الأصناف المعروفة، وأي صنف جديد يكتبه أي مستخدم في طلبية يتحفظ تلقائيًا ويظهر عند كل الفروع مع وحدته.

## لوحة المتابعة
تبويب "لوحة المتابعة": عدد الطلبيات، نسبة وزمن الرد، أكثر الأصناف نقصًا، الأصناف غير المتوفرة، أداء مكارم والكورنيش والمخزن، الطلبيات المتأخرة، وتصدير CSV يفتح في Excel.
