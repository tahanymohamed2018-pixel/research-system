# 🚀 دليل البدء السريع

## ⚡ البدء في 3 خطوات

### 1️⃣ فتح المشروع
```bash
# افتح الملف مباشرة
افتح index.html في المتصفح
```

أو استخدم خادم محلي:
```bash
# Python 3
python -m http.server 8000

# Node.js
npx http-server

# VS Code Live Server
انقر بزر الماوس الأيمن على index.html → Open with Live Server
```

### 2️⃣ التصفح
افتح المتصفح وانتقل إلى:
```
http://localhost:8000
```

### 3️⃣ الاستكشاف
- استكشف الأقسام من شريط التنقل
- انقر على التبويبات في خريطة الموقع
- وسّع الأكورديون لعرض التفاصيل
- جرب التصفح على الجوال

---

## 📱 التجربة على الأجهزة المختلفة

### Desktop (1920px+)
✅ افتح المتصفح بوضع ملء الشاشة

### Tablet (768px - 1023px)
✅ افتح أدوات المطور (F12) → اختر Responsive Design Mode

### Mobile (< 767px)
✅ افتح أدوات المطور → اختر iPhone أو Android

---

## 🎨 التخصيص السريع

### تغيير الألوان
افتح `css/style.css` وعدّل المتغيرات:
```css
:root {
    --primary-blue: #1a237e;    /* غيّر هذا */
    --primary-green: #2e7d32;   /* غيّر هذا */
    --primary-gold: #f9a825;    /* غيّر هذا */
}
```

### تغيير النصوص
افتح `index.html` وعدّل المحتوى مباشرة

### تغيير الخط
في `index.html` غيّر رابط Google Fonts:
```html
<link href="https://fonts.googleapis.com/css2?family=اسم_الخط:wght@300;400;600;700;900&display=swap" rel="stylesheet">
```

ثم في `css/style.css`:
```css
body {
    font-family: 'اسم_الخط', sans-serif;
}
```

---

## 🔧 الأقسام الرئيسية

### 1. شريط التنقل
```html
<nav class="navbar">
  <!-- عدّل الروابط هنا -->
</nav>
```

### 2. القسم البطولي
```html
<section class="hero">
  <!-- عدّل العنوان والشعار -->
</section>
```

### 3. المحتوى الرئيسي
```html
<section id="sitemap" class="sitemap">
  <!-- عدّل خريطة الموقع -->
</section>

<section id="users" class="users">
  <!-- عدّل بطاقات المستخدمين -->
</section>

<!-- ... الأقسام الأخرى -->
```

---

## 📝 إضافة قسم جديد

### 1. أضف HTML
```html
<section id="new-section" class="new-section">
    <div class="container">
        <h2 class="section-title">عنوان القسم الجديد</h2>
        <p class="section-subtitle">الوصف</p>
        <!-- المحتوى -->
    </div>
</section>
```

### 2. أضف CSS
```css
.new-section {
    padding: 100px 0;
    background: var(--light-gray);
}
```

### 3. أضف رابط في شريط التنقل
```html
<li><a href="#new-section">القسم الجديد</a></li>
```

---

## 🎯 المهام الشائعة

### تغيير صورة الخلفية
في `css/style.css`:
```css
.hero {
    background: linear-gradient(...), url('path/to/image.jpg');
    background-size: cover;
    background-position: center;
}
```

### إضافة زر جديد
```html
<a href="#" class="btn btn-primary">
    <i class="fas fa-icon"></i> النص
</a>
```

### إضافة بطاقة جديدة
```html
<div class="card">
    <div class="card-icon">
        <i class="fas fa-icon"></i>
    </div>
    <h3>العنوان</h3>
    <p>الوصف</p>
</div>
```

---

## 🐛 حل المشاكل الشائعة

### المشكلة: الخط لا يظهر بشكل صحيح
**الحل**: تأكد من اتصال الإنترنت (الخط يُحمّل من CDN)

### المشكلة: الأيقونات لا تظهر
**الحل**: تأكد من تحميل Font Awesome من CDN

### المشكلة: JavaScript لا يعمل
**الحل**: افتح Console (F12) وتحقق من الأخطاء

### المشكلة: التصميم لا يستجيب للجوال
**الحل**: تأكد من وجود meta viewport في head:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

## 📚 الموارد المفيدة

### التوثيق
- [README.md](README.md) - التوثيق الكامل
- [STRUCTURE.md](STRUCTURE.md) - بنية المشروع
- هذا الملف - دليل البدء السريع

### المراجع الخارجية
- [Font Awesome Icons](https://fontawesome.com/icons)
- [Google Fonts](https://fonts.google.com)
- [CSS Tricks](https://css-tricks.com)
- [MDN Web Docs](https://developer.mozilla.org)

---

## ✅ قائمة التحقق

قبل النشر، تأكد من:
- [ ] جميع الروابط تعمل
- [ ] الصور تُحمّل بشكل صحيح
- [ ] النصوص مكتوبة بشكل صحيح
- [ ] الألوان متسقة
- [ ] التصميم مستجيب للجوال
- [ ] JavaScript يعمل بدون أخطاء
- [ ] الأداء محسّن (سرعة التحميل)
- [ ] إمكانية الوصول (Accessibility)
- [ ] متوافق مع المتصفحات الرئيسية

---

## 🎓 نصائح للمبتدئين

### 1. ابدأ بالتصفح
افتح الموقع واستكشف جميع الأقسام

### 2. افحص الكود
استخدم أدوات المطور (F12) لفحص العناصر

### 3. جرّب التعديلات
عدّل النصوص والألوان وشاهد النتيجة

### 4. استخدم Git
احفظ نسخة من المشروع قبل التعديلات

### 5. اسأل
ابحث عن الحلول على Stack Overflow و MDN

---

## 🚀 الخطوات التالية

بعد البدء، يمكنك:

1. **تخصيص المحتوى**
   - غيّر النصوص لتناسب منظومتك
   - أضف صور وشعارات خاصة
   - عدّل الألوان حسب الهوية البصرية

2. **إضافة صفحات جديدة**
   - صفحات تفصيلية للمسارات
   - صفحة تسجيل الدخول
   - صفحة التسجيل
   - صفحة الملف الشخصي

3. **ربط قاعدة بيانات**
   - استخدم RESTful Table API
   - أنشئ نماذج للبيانات
   - اربط مع Backend

4. **تحسين الأداء**
   - ضغط الملفات
   - تحسين الصور
   - استخدام CDN
   - تفعيل Caching

5. **النشر**
   - اختر خدمة استضافة
   - ارفع الملفات
   - اربط نطاق (Domain)
   - اختبر الموقع المنشور

---

## 💡 أفكار للتطوير

- [ ] إضافة وضع Dark Mode
- [ ] دعم لغات متعددة
- [ ] نظام بحث متقدم
- [ ] منتدى للنقاش
- [ ] نظام إشعارات
- [ ] تطبيق جوال (PWA)
- [ ] Dashboard تفاعلية
- [ ] نظام الرسائل
- [ ] Video Tutorials
- [ ] Gamification

---

## 📞 الدعم

إذا واجهت مشكلة:
1. راجع [README.md](README.md)
2. راجع [STRUCTURE.md](STRUCTURE.md)
3. افتح Console (F12) للتحقق من الأخطاء
4. ابحث عن الحل في Stack Overflow
5. اطلب المساعدة من المجتمع

---

## 🎉 مبروك!

أنت الآن جاهز لبدء العمل على المنظومة الوطنية للبحث العلمي!

**تذكر**: الممارسة تصنع الإتقان. جرّب، عدّل، وتعلّم!

---

**© 2024 المنظومة الوطنية للبحث العلمي قبل الجامعي**

**آخر تحديث**: 2024-03-04