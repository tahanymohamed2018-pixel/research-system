# 🎨 دليل التخصيص الشامل

## 📋 جدول المحتويات

1. [تخصيص الألوان](#تخصيص-الألوان)
2. [تخصيص الخطوط](#تخصيص-الخطوط)
3. [تخصيص المحتوى](#تخصيص-المحتوى)
4. [تخصيص الصور](#تخصيص-الصور)
5. [تخصيص الأيقونات](#تخصيص-الأيقونات)
6. [تخصيص الأقسام](#تخصيص-الأقسام)
7. [تخصيص التفاعلية](#تخصيص-التفاعلية)
8. [تخصيص الاستجابة](#تخصيص-الاستجابة)

---

## 🎨 تخصيص الألوان

### 1. الألوان الأساسية
افتح `css/style.css` وعدّل المتغيرات في `:root`:

```css
:root {
    /* الألوان الأساسية */
    --primary-blue: #1a237e;      /* غيّر هذا للون الأزرق الرئيسي */
    --primary-green: #2e7d32;     /* غيّر هذا للون الأخضر الرئيسي */
    --primary-gold: #f9a825;      /* غيّر هذا للون الذهبي */
    --white: #ffffff;             /* الأبيض */
    --light-gray: #f5f5f5;        /* رمادي فاتح للخلفيات */
    --medium-gray: #e0e0e0;       /* رمادي متوسط */
    --dark-gray: #424242;         /* رمادي داكن */
    --text-dark: #212121;         /* لون النص الداكن */
}
```

### 2. ألوان المستويات
```css
/* مستويات الألوان */
--level-national: #1976d2;    /* المستوى الوطني */
--level-education: #388e3c;   /* المستوى التعليمي */
--level-product: #f57c00;     /* المنتج الرقمي */
```

### 3. ألوان المستخدمين
```css
/* ألوان المستخدمين */
--student-color: #2196f3;     /* لون الطالب */
--teacher-color: #4caf50;     /* لون المعلم */
--supervisor-color: #ff9800;  /* لون المشرف */
--admin-color: #9c27b0;       /* لون الإدارة */
```

### 4. ألوان المسارات
```css
/* ألوان المسارات */
--path-research: #3f51b5;     /* البحث العلمي */
--path-engineering: #00bcd4;  /* التصميم الهندسي */
--path-ai: #9c27b0;           /* الذكاء الاصطناعي */
--path-media: #ff5722;        /* الإعلام العلمي */
```

### 5. أمثلة عملية

#### مثال 1: تغيير اللون الأساسي للأزرق السماوي
```css
--primary-blue: #2196f3;
```

#### مثال 2: تغيير اللون الأساسي للأزرق الداكن
```css
--primary-blue: #0d47a1;
```

#### مثال 3: لوحة ألوان دافئة
```css
--primary-blue: #d84315;      /* برتقالي محمر */
--primary-green: #f57c00;     /* برتقالي */
--primary-gold: #ffc107;      /* عنبر */
```

#### مثال 4: لوحة ألوان باردة
```css
--primary-blue: #0277bd;      /* أزرق فاتح */
--primary-green: #00838f;     /* سماوي */
--primary-gold: #0097a7;      /* فيروزي */
```

---

## 🔤 تخصيص الخطوط

### 1. تغيير خط Cairo إلى خط آخر

#### الخطوة 1: اختر خطاً من Google Fonts
زر [Google Fonts](https://fonts.google.com/?subset=arabic) واختر خطاً عربياً

#### الخطوة 2: استبدل رابط الخط في `index.html`
```html
<!-- استبدل هذا السطر -->
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&display=swap" rel="stylesheet">

<!-- بهذا (مثال: خط Tajawal) -->
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;900&display=swap" rel="stylesheet">
```

#### الخطوة 3: عدّل CSS في `css/style.css`
```css
body {
    font-family: 'Tajawal', sans-serif;  /* غيّر اسم الخط */
}
```

### 2. خطوط عربية مقترحة
- **Cairo** (الحالي): حديث وأنيق
- **Tajawal**: بسيط وواضح
- **Almarai**: احترافي وعصري
- **Amiri**: تقليدي وكلاسيكي
- **Harmattan**: أنيق وخفيف
- **Changa**: عصري وجريء
- **El Messiri**: رسمي وأنيق

### 3. أحجام الخطوط
في `css/style.css`:
```css
/* العناوين */
.hero-title { font-size: 3.5rem; }        /* غيّر الحجم */
.section-title { font-size: 2.8rem; }
h3 { font-size: 1.8rem; }

/* النصوص */
body { font-size: 16px; }                 /* حجم النص الأساسي */
.hero-subtitle { font-size: 1.5rem; }
p { line-height: 1.8; }                   /* ارتفاع السطر */
```

---

## 📝 تخصيص المحتوى

### 1. تغيير العنوان الرئيسي
في `index.html`:
```html
<h1 class="hero-title">المنظومة الوطنية للبحث العلمي قبل الجامعي</h1>
<!-- غيّره إلى -->
<h1 class="hero-title">عنوانك الجديد هنا</h1>
```

### 2. تغيير الشعار
```html
<p class="hero-subtitle">نبني جيلاً من الباحثين والمبدعين</p>
<!-- غيّره إلى -->
<p class="hero-subtitle">شعارك الجديد هنا</p>
```

### 3. تغيير الرؤية
```html
<div class="hero-vision">
    <i class="fas fa-quote-right"></i>
    <p>نسعى لنشر ثقافة البحث العلمي...</p>
    <!-- غيّر النص هنا -->
</div>
```

### 4. تغيير أسماء المسارات
ابحث عن:
```html
<h3>البحث العلمي</h3>
<!-- غيّره إلى -->
<h3>اسم المسار الجديد</h3>
```

### 5. تعديل بطاقات المستخدمين
```html
<div class="user-card student">
    <h3>الطالب</h3>
    <p class="user-role">الباحث والمبدع</p>
    <!-- عدّل النصوص هنا -->
</div>
```

---

## 🖼️ تخصيص الصور

### 1. إضافة شعار (Logo)
```html
<!-- في شريط التنقل -->
<div class="nav-logo">
    <img src="images/logo.png" alt="الشعار" style="height: 40px;">
    <span>اسم المنظومة</span>
</div>
```

### 2. إضافة صورة خلفية للقسم البطولي
في `css/style.css`:
```css
.hero {
    background: linear-gradient(rgba(26, 35, 126, 0.8), rgba(46, 125, 50, 0.8)),
                url('../images/background.jpg');
    background-size: cover;
    background-position: center;
}
```

### 3. إضافة صور للمسارات
```html
<div class="path-card">
    <img src="images/research.jpg" alt="البحث العلمي" style="width: 100%; border-radius: 10px; margin-bottom: 20px;">
    <h3>البحث العلمي</h3>
</div>
```

### 4. إنشاء مجلد للصور
```bash
mkdir images
```

### 5. تحسين الصور
- استخدم صيغة WebP للأداء الأفضل
- ضغط الصور (TinyPNG, ImageOptim)
- حجم مناسب (max 1920px width)

---

## 🎯 تخصيص الأيقونات

### 1. تغيير أيقونة Font Awesome
```html
<!-- الأيقونة الحالية -->
<i class="fas fa-microscope"></i>

<!-- غيّرها إلى -->
<i class="fas fa-flask"></i>
```

### 2. البحث عن أيقونات جديدة
زر [Font Awesome Icons](https://fontawesome.com/icons) واختر أيقونة

### 3. أمثلة أيقونات شائعة
```html
<!-- تعليم -->
<i class="fas fa-graduation-cap"></i>
<i class="fas fa-book"></i>
<i class="fas fa-university"></i>

<!-- علوم -->
<i class="fas fa-atom"></i>
<i class="fas fa-dna"></i>
<i class="fas fa-flask"></i>

<!-- تقنية -->
<i class="fas fa-laptop-code"></i>
<i class="fas fa-robot"></i>
<i class="fas fa-microchip"></i>

<!-- عامة -->
<i class="fas fa-check"></i>
<i class="fas fa-star"></i>
<i class="fas fa-heart"></i>
```

### 4. تغيير حجم الأيقونة
```css
.icon-large {
    font-size: 3rem;
}

.icon-medium {
    font-size: 1.5rem;
}

.icon-small {
    font-size: 1rem;
}
```

---

## 📐 تخصيص الأقسام

### 1. إخفاء قسم
```css
#section-name {
    display: none;
}
```

### 2. تغيير ترتيب الأقسام
انقل كتلة HTML بالكامل إلى موقع جديد

### 3. إضافة قسم جديد
```html
<section id="new-section" class="new-section">
    <div class="container">
        <h2 class="section-title">عنوان القسم</h2>
        <p class="section-subtitle">وصف القسم</p>
        
        <div class="section-content">
            <!-- المحتوى هنا -->
        </div>
    </div>
</section>
```

```css
.new-section {
    padding: 100px 0;
    background: var(--light-gray);
}
```

### 4. تغيير خلفية قسم
```css
#sitemap {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

---

## ⚡ تخصيص التفاعلية

### 1. تعطيل الأكورديون التلقائي
في `js/script.js`:
```javascript
// احذف هذا الكود لفتح عدة أقسام معاً
accordionItems.forEach(otherItem => {
    if (otherItem !== item) {
        otherItem.classList.remove('active');
    }
});
```

### 2. تغيير سرعة الرسوم المتحركة
في `css/style.css`:
```css
:root {
    --transition: all 0.5s ease;  /* غيّر 0.3s إلى 0.5s */
}
```

### 3. تعطيل الجسيمات المتحركة
في `js/script.js`، احذف أو علّق:
```javascript
// createParticles();  // علّق هذا السطر
```

### 4. تغيير سلوك التمرير
```javascript
// من سلس إلى فوري
window.scrollTo({
    top: targetPosition,
    behavior: 'auto'  // بدلاً من 'smooth'
});
```

---

## 📱 تخصيص الاستجابة

### 1. تغيير نقاط التوقف (Breakpoints)
```css
/* Desktop */
@media (max-width: 1200px) { /* غيّر من 1024px */ }

/* Tablet */
@media (max-width: 900px) { /* غيّر من 768px */ }

/* Mobile */
@media (max-width: 600px) { /* غيّر من 480px */ }
```

### 2. تخصيص عرض القائمة للجوال
```css
@media (max-width: 768px) {
    .nav-menu {
        width: 90%;  /* غيّر من 80% */
    }
}
```

### 3. تخصيص حجم الخطوط للجوال
```css
@media (max-width: 768px) {
    .hero-title {
        font-size: 2rem;  /* غيّر حسب الحاجة */
    }
}
```

---

## 🎭 تخصيصات متقدمة

### 1. إضافة Dark Mode
```css
/* في css/style.css */
body.dark-mode {
    --white: #1e1e1e;
    --light-gray: #2d2d2d;
    --text-dark: #ffffff;
}
```

```javascript
// في js/script.js
const darkModeBtn = document.createElement('button');
darkModeBtn.textContent = '🌙';
darkModeBtn.onclick = () => {
    document.body.classList.toggle('dark-mode');
};
document.body.appendChild(darkModeBtn);
```

### 2. إضافة لغات متعددة
```html
<select id="language-selector">
    <option value="ar">العربية</option>
    <option value="en">English</option>
</select>
```

```javascript
const translations = {
    ar: { title: 'المنظومة الوطنية' },
    en: { title: 'National System' }
};
```

### 3. إضافة محرك بحث
```html
<input type="search" id="search" placeholder="ابحث...">
```

```javascript
document.getElementById('search').addEventListener('input', (e) => {
    const query = e.target.value.toLowerCase();
    // منطق البحث هنا
});
```

---

## 📋 قائمة التحقق من التخصيص

قبل النشر، تأكد من:
- [ ] تغيير الألوان حسب الهوية البصرية
- [ ] تعديل جميع النصوص
- [ ] إضافة الشعار والصور
- [ ] تخصيص أسماء المسارات
- [ ] تحديث معلومات التواصل
- [ ] اختبار على الأجهزة المختلفة
- [ ] التحقق من الأداء
- [ ] التأكد من إمكانية الوصول

---

## 💡 نصائح التخصيص

1. **احفظ نسخة احتياطية** قبل أي تعديل كبير
2. **اختبر التعديلات** على متصفحات مختلفة
3. **استخدم أدوات المطور** (F12) للتجريب
4. **ابدأ بتغييرات صغيرة** ثم تدريجياً
5. **حافظ على الاتساق** في الألوان والخطوط
6. **اتبع مبادئ التصميم** (Contrast, Spacing, Hierarchy)
7. **اسأل عن الرأي** من المستخدمين

---

## 🎨 أمثلة تخصيص كاملة

### مثال 1: نظام ألوان حكومي
```css
:root {
    --primary-blue: #0d47a1;      /* أزرق ملكي */
    --primary-green: #1b5e20;     /* أخضر داكن */
    --primary-gold: #f9a825;      /* ذهبي */
}
```

### مثال 2: نظام ألوان تعليمي
```css
:root {
    --primary-blue: #2196f3;      /* أزرق سماوي */
    --primary-green: #4caf50;     /* أخضر فاتح */
    --primary-gold: #ffc107;      /* عنبر */
}
```

### مثال 3: نظام ألوان تقني
```css
:root {
    --primary-blue: #1565c0;      /* أزرق تقني */
    --primary-green: #00897b;     /* فيروزي */
    --primary-gold: #ff6f00;      /* برتقالي */
}
```

---

**© 2024 المنظومة الوطنية للبحث العلمي قبل الجامعي**