# LSS Updater & Downloads

الموقع الرسمي وخادم التحديثات التلقائية لمنظومة **LSS (نظام الإشراف على التعلّم)**:

- **الموقع الحي:** https://oma2040.github.io/lss-updater/
- **صفحة الإصدارات:** https://github.com/OMA2040/lss-updater/releases
- **الإصدار الموحّد الحالي:** `v1.0.28` لجميع التطبيقات:
  - `LSS Tutor` (المعلّم — Windows x64)
  - `LSS Student` (التلميذ — Windows x64)
  - `LSS Updater` (فاحص التحديثات — Windows x64)
  - `LSS Teacher` (المعلّم — Android APK)

## بنية الملفات

```
├── index.html            ← صفحة التنزيلات الرسمية
├── guide/                ← دليل النظام المتكامل
├── admin/                ← لوحة إحصاءات التنزيلات
├── tutor/latest.json     ← نقطة التحقق من تحديثات LSS Tutor (موقّعة بـ Tauri minisign)
└── student/latest.json   ← نقطة التحقق من تحديثات LSS Student (موقّعة بـ Tauri minisign)
```

ملفات التثبيت الفعلية تُستضاف في [GitHub Releases](https://github.com/OMA2040/lss-updater/releases)، وتشير إليها ملفات `latest.json` وأزرار التنزيل في `index.html`.
