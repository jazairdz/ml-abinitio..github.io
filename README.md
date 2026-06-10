# 🧪 مختبر التطبيقات التفاعلية
**Interactive Apps Lab — A. Boudali**

موقع شخصي لاستضافة التطبيقات التعليمية التفاعلية — مجاني ودائم على GitHub Pages.

---

## 🚀 النشر على GitHub Pages (مرة واحدة فقط)

### الخطوة 1 — إنشاء المستودع
1. اذهب إلى [github.com](https://github.com) وسجّل دخولك
2. اضغط **New repository**
3. اسم المستودع: `username.github.io` (ضع اسم حسابك بالضبط)
4. اختر **Public**
5. اضغط **Create repository**

### الخطوة 2 — رفع الملفات
```bash
git clone https://github.com/username/username.github.io
cd username.github.io

# انسخ محتوى هذا المجلد كاملاً هنا
cp -r /path/to/portfolio/* .

git add .
git commit -m "Initial: Neural Network app"
git push
```

### الخطوة 3 — تفعيل GitHub Pages
1. في المستودع اضغط **Settings**
2. من القائمة الجانبية اختر **Pages**
3. تحت Source اختر **Deploy from a branch**
4. اختر **main** ثم **/ (root)**
5. اضغط **Save**

✅ بعد دقيقتين موقعك يعمل على:
`https://username.github.io`

---

## ➕ إضافة تطبيق جديد

### 1. أنشئ مجلد التطبيق
```
apps/
  neural-network/     ← موجود
  my-new-app/         ← جديد
    index.html
```

### 2. أضف بطاقته في index.html
افتح `index.html` وابحث عن:
```javascript
// ── أضف تطبيقاتك هنا ──
```
وأضف:
```javascript
{
  id: "my-new-app",
  icon: "⚛️",
  title: "اسم التطبيق",
  subtitle: "App Name / Topic",
  desc: "وصف مختصر للتطبيق وما يفعله.",
  tags: [
    { text: "Physics", cls: "tag-blue"   },
    { text: "تفاعلي",  cls: "tag-green"  },
  ],
  path: "apps/my-new-app/index.html",
},
```

### 3. ارفع التغيير
```bash
git add .
git commit -m "Add: اسم التطبيق الجديد"
git push
```
✅ الموقع يتحدث تلقائياً خلال ثوانٍ.

---

## 📁 هيكل المشروع
```
username.github.io/
│
├── index.html                    ← الموقع الرئيسي (لا تغيّره إلا لإضافة بطاقة)
│
└── apps/
    ├── neural-network/
    │   └── index.html            ← التطبيق 1: شبكات عصبية
    │
    ├── dft-simulation/           ← (مثال مستقبلي)
    │   └── index.html
    │
    └── electrostatics/           ← (مثال مستقبلي)
        └── index.html
```

---

## ⚙️ قالب تطبيق جديد

انسخ هذا القالب لكل تطبيق React جديد:

```html
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>اسم التطبيق</title>
<script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
<style>
  * { margin:0; padding:0; box-sizing:border-box; }
  body { background:#0a0e1a; }
</style>
</head>
<body>
<div id="root"></div>
<script type="text/babel">
const { useState, useEffect, useRef } = React;

function App() {
  return (
    <div style={{ color: "#e2e8f0", padding: 20 }}>
      <h1>مرحباً من التطبيق الجديد!</h1>
    </div>
  );
}

ReactDOM.createRoot(document.getElementById('root')).render(<App/>);
</script>
</body>
</html>
```

---

## 🎨 ألوان النمط الموحّد
| المتغير     | القيمة    | الاستخدام             |
|------------|-----------|----------------------|
| `--bg`     | `#0a0e1a` | الخلفية الرئيسية      |
| `--accent` | `#00d4ff` | اللون الأساسي (أزرق)  |
| `--accent2`| `#ff6b35` | ثانوي (برتقالي)       |
| `--accent3`| `#7c3aed` | ثالث (بنفسجي)         |
| `--green`  | `#10b981` | نجاح / إيجابي         |
| `--text`   | `#e2e8f0` | النص الأساسي          |
| `--muted`  | `#64748b` | النص الثانوي          |
