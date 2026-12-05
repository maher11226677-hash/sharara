# نطاق مخصص لموقع شرارة

الموقع الحالي: https://maher11226677-hash.github.io/sharara/

**النطاق المختار: `shararagame.com`** (لم يُحجز بعد).

## 1) احجز النطاق
من أي مسجّل (Cloudflare Registrar أو Namecheap أو Porkbun). لا تحتاج استضافة — النطاق وحده يكفي.

مرشّحون متاحون وقت الفحص: `sharara.game`، `sharara.games`، `shararagame.com`، `playsharara.com`.
(`sharara.app` محجوز.)

## 2) سجلات DNS
### إن كان النطاق رئيسياً (مثل sharara.game)
| Type | Name | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | maher11226677-hash.github.io. |

### إن كان النطاق فرعياً (مثل play.sharara.game)
| Type | Name | Value |
|------|------|-------|
| CNAME | play | maher11226677-hash.github.io. |

## 3) في GitHub
1. أضف ملفاً باسم `CNAME` في جذر الفرع `main` يحوي النطاق وحده في سطر واحد.
2. Settings → Pages → Custom domain → اكتب النطاق → Save.
3. بعد صدور الشهادة (دقائق إلى ساعة) فعّل **Enforce HTTPS**.

## 4) ما أتولاه بعد الشراء
- إضافة `CNAME` ودفع التعديل.
- ضبط النطاق وتفعيل HTTPS عبر API.
- تحديث `og:image` والروابط المطلقة إلى النطاق الجديد.
- التحقق من الصفحة واللعبة على النطاق الجديد.
