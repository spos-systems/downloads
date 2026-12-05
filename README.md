# تنزيلات منظومة صولة السحابية SPOS Solah Cloud

مستودع التوزيع الرسمي — حزم الويندوز واللينكس والمصدر. توزيع أندرويد
**حصراً عبر متجر Google Play** (قرار المالك: لا أندرويد في المستودعات
العامة أبداً).

## ما الجديد في آخر إصدار (v1.17.124) ببساطة

أصلحنا نافذة إضافة وتعديل المنتج: على الهاتف كانت بطاقة الوحدات الوسطى
تخرج من حدود الشاشة ويعطّل ذلك التمرير، وعلى الشاشات الكبيرة كانت النافذة
تتقافز حجماً مع كل تبويب — الآن كل شيء داخل حدوده وحجم النافذة ثابت.
وأصلحنا أمراً يضيع المال: تفعيل اشتراك جديد كان يستهلك الاشتراك القديم
المستمر في الخفاء — الآن متبقي القديم يُجمَّد ويعود كاملاً بعد انتهاء الجديد.
وفي دخول نسخة الكمبيوتر صار زر «تعرف على المنظومة» يفتح صفحة التعريف
الرسمية في متصفحكم.

## التثبيت بمنتهى البساطة

| المنصة | كيف تبدأ |
| --- | --- |
| **ويندوز** | حمّل `SPOS-Solah-Cloud-Setup.exe` وشغّله — المثبّت الجميل ينزّل أحدث إصدار ويثبّته بنفسه |
| **لينكس** | حمّل `SPOS-Solah-Cloud-Setup-linux-x64.run` و`chmod +x` ثم شغّله — ينزّل أحدث إصدار وقت التثبيت |
| **أندرويد** | من متجر Google Play حصراً: [منظومة صولة السحابية](https://play.google.com/store/apps/details?id=ly.spos.salesystemcloud) — التحديث تلقائي من المتجر |
| المتصفح | مباشرة من الخادم بلا تثبيت |

المثبّتان الخفيفان أعلاه **دائماً على أحدث إصدار** تلقائياً — لا حاجة
للعودة إلى هذه الصفحة بعدها.

## حزمة الإصدار الكاملة (v1.17.124) — للتنزيل اليدوي

| المنصة | الملف |
| --- | --- |
| ويندوز — مثبّت كامل | [SPOS-Solah-Cloud-Windows-Setup-x64-v1.17.124.exe](https://github.com/spos-systems/downloads/releases/download/v1.17.124/SPOS-Solah-Cloud-Windows-Setup-x64-v1.17.124.exe) |
| ويندوز — حزمة x64 | [SPOS-Solah-Cloud-Windows-x64-v1.17.124.zip](https://github.com/spos-systems/downloads/releases/download/v1.17.124/SPOS-Solah-Cloud-Windows-x64-v1.17.124.zip) |
| لينكس — AppImage (أي توزيعة) | [SPOS-Solah-Cloud-Linux-x64-v1.17.124.AppImage](https://github.com/spos-systems/downloads/releases/download/v1.17.124/SPOS-Solah-Cloud-Linux-x64-v1.17.124.AppImage) |
| لينكس — .deb (أوبونتو/ديبيان/منت) | [SPOS-Solah-Cloud-Linux-x64-v1.17.124.deb](https://github.com/spos-systems/downloads/releases/download/v1.17.124/SPOS-Solah-Cloud-Linux-x64-v1.17.124.deb) |
| لينكس — مثبّت رسومي دون اتصال (USB) | [SPOS-Solah-Cloud-Setup-Offline-linux-x64-v1.17.124.run](https://github.com/spos-systems/downloads/releases/download/v1.17.124/SPOS-Solah-Cloud-Setup-Offline-linux-x64-v1.17.124.run) |
| لينكس — حزمة x64 | [SPOS-Solah-Cloud-Linux-x64-v1.17.124.zip](https://github.com/spos-systems/downloads/releases/download/v1.17.124/SPOS-Solah-Cloud-Linux-x64-v1.17.124.zip) |
| المصدر الكامل | [SPOS-Cloud-source-v1.17.124.zip](https://github.com/spos-systems/downloads/releases/download/v1.17.124/SPOS-Cloud-source-v1.17.124.zip) |

**البصمات:** [SHA256SUMS.txt](https://github.com/spos-systems/downloads/releases/download/v1.17.124/SHA256SUMS.txt) · [SHA256SUMS-Linux.txt](https://github.com/spos-systems/downloads/releases/download/v1.17.124/SHA256SUMS-Linux.txt)

## قواعد هذا المستودع (ميثاق النشر الدائم)

قرار المالك — ملزمة لكل موجة نشر قادمة:

1. **لا أندرويد هنا أبداً** — توزيع أندرويد وتحديثه من متجر Google Play
   حصراً (قنوات التحديث الداخلية تعتمد متجر جوجل أصلاً).
2. **لا تكرار للأصول** — كل حزمة تُرفع مرة واحدة باسمها المرقّم
   (`-v1.17.124`)؛ لا نسخ ثانية بأسماء ثابتة (كانت تضاعف حجم كل ريليز).
   الاستثناء الوحيد: مثبّتا التشغيل الخفيفان أعلاه (يخاطبهما الرابط
   الدائم `releases/latest/download/…`).
3. **وصف ودود لكل تحديث** — أول كل ريليز فقرة «ما الجديد ببساطة»
   بلسان غير تقني قبل أي تفصيل.

## سجل الإصدارات

<details>
<summary>الإصدارات السابقة</summary>

- **v1.17.123** — إصلاح بناء صورة الإنتاج على الخادم (رحيل حزمة
  postgresql16-client عن ألباين الجديدة) — إصدار مصدري صرف لا يمس حزم
  العملاء.
- **v1.17.122** — نظام الوحدات المتعددة الكامل: قطعة وكيس وكرتونة، وشراء
  الكرتونة المغلقة وبيعها بالقطع — على المنصات الثلاث.
- **v1.17.121** — عطل حفظ الفاتورة أُصلح (استهلاك الرصيد الدائن) + موجة
  كاملة.
- الأقدم راجع صفحة [Releases](https://github.com/spos-systems/downloads/releases).

</details>

## الدعم

0935535606 · واتساب: [218935535606](https://wa.me/218935535606) ·
تيليغرام: [@spos_0](https://t.me/spos_0) ·
[تعرف على المنظومة — الميزات والأسعار وطريقة العمل](https://salesystem-cloud-server.spos.ly/about)
