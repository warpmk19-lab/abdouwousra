# 🚀 نشر الموقع على Netlify

## الطريقة الأولى: النشر عبر واجهة Netlify (الأسهل)

### 1. تجهيز الملفات:
✅ تأكد من وضع الصور في مجلد `public/images/`:
- `stage1.jpg`
- `stage2.jpg`
- `stage3.jpg`
- `stage4.jpg`
- `birthday.jpg` (اختياري)

### 2. بناء المشروع محلياً:
```bash
npm install
npm run build
```
سيتم إنشاء مجلد `dist` يحتوي على الموقع الجاهز

### 3. رفع الموقع على Netlify:

#### الخيار أ: السحب والإفلات (Drag & Drop)
1. اذهب إلى https://app.netlify.com/drop
2. اسحب مجلد `dist` وأفلته في الصفحة
3. انتظر حتى يكتمل الرفع
4. ستحصل على رابط الموقع!

#### الخيار ب: عبر لوحة التحكم
1. سجل دخول على https://app.netlify.com
2. اضغط "Add new site" → "Deploy manually"
3. اسحب مجلد `dist` وأفلته
4. انتظر حتى يكتمل النشر

---

## الطريقة الثانية: النشر عبر Git (للتحديثات التلقائية)

### 1. رفع المشروع على GitHub:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin YOUR_GITHUB_REPO_URL
git push -u origin main
```

### 2. ربط Netlify بـ GitHub:
1. اذهب إلى https://app.netlify.com
2. اضغط "Add new site" → "Import an existing project"
3. اختر "GitHub"
4. اختر المستودع الخاص بك
5. **إعدادات البناء:**
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
   - **Node version:** 18
6. اضغط "Deploy site"

### 3. الإعدادات التلقائية:
✅ تم إنشاء ملف `netlify.toml` الذي يحتوي على:
- أمر البناء
- مجلد النشر
- إعدادات التوجيه (routing)

---

## 🔧 حل المشاكل الشائعة:

### المشكلة: "Build failed"
**الحل:**
1. تأكد من أن `package.json` يحتوي على script البناء:
   ```json
   "build": "tsc && vite build"
   ```
2. تأكد من أن Node version هو 18 أو أحدث

### المشكلة: "Page not found" عند التنقل
**الحل:** تم إنشاء ملف `public/_redirects` لحل هذه المشكلة

### المشكلة: الصور لا تظهر
**الحل:**
1. تأكد من وضع الصور في `public/images/` قبل البناء
2. أعد بناء المشروع: `npm run build`
3. أعد رفع مجلد `dist`

### المشكلة: "Module not found"
**الحل:**
```bash
rm -rf node_modules package-lock.json
npm install
npm run build
```

---

## 📝 ملاحظات مهمة:

✅ **قبل كل نشر:**
1. ضع الصور في `public/images/`
2. شغّل `npm run build`
3. ارفع مجلد `dist` الناتج

✅ **تخصيص النطاق:**
- يمكنك تغيير اسم الموقع من إعدادات Netlify
- أو ربط نطاق خاص بك

✅ **التحديثات:**
- إذا استخدمت Git: فقط ارفع التغييرات وسيتم النشر تلقائياً
- إذا استخدمت السحب والإفلات: أعد بناء المشروع وارفع `dist` مرة أخرى

---

## 🎉 بعد النشر:

1. ستحصل على رابط مثل: `https://your-site-name.netlify.app`
2. شارك الرابط مع من تحب! 💕
3. الموقع سيكون متاحاً على الإنترنت 24/7

---

## 🆘 هل تحتاج مساعدة؟

إذا واجهت أي مشكلة:
1. تحقق من سجل البناء (Build log) في Netlify
2. تأكد من أن الموقع يعمل محلياً أولاً (`npm run dev`)
3. تأكد من وجود جميع الملفات المطلوبة

🎂 حظاً موفقاً!
