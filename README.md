# صفحة ثابتة صغيرة — مرحبا علي

تم إنشاء صفحة HTML بسيطة تعرض النص "مرحبا علي".

الملفات:
- `index.html` — الصفحة الرئيسية.
- `styles.css` — أنماط الصفحة.

كيفية التشغيل:

1) افتح `index.html` مباشرة بالنقر المزدوج أو عبر PowerShell:

```powershell
Start-Process .\index.html
```

2) تشغيل سيرفر محلي (إذا كان Python مثبتًا) ثم فتح المتصفح تلقائيًا:

```powershell
python -m http.server 8000; Start-Process "http://localhost:8000"
```

أخبرني إن أردت أضيف صفحة إضافية أو أُدرج هذه الصفحة في مشروع أكبر (React/Vue/Express، إلخ).