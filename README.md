# diefco-frames — أرشيف فريمات نداء الحرب

أرشيف الفريمات الخام للعبة **نداء الحرب** (النسخة الأصلية 2012 على فيسبوك): **١٠٬٢٦١ فريم**، **٣٬٨٧٩ ميجا**.

## الأرشيف كامل في الريلز

جذر الريبو ده مفيهوش ملفات الأرشيف عن قصد — الأرشيف كله مرفوع كأصول ريلز عشان الملفات الكبيرة:

https://github.com/mayasser72/diefco-frames/releases/tag/frames-v1

| الأصل | إيه ده |
|---|---|
| `frames-part-001.zip` … `frames-part-044.zip` | ٤٤ جزء، كل جزء حوالي ٨٩ ميجا (الأخير ٣١) |
| `MANIFEST-sha256.tsv` | بصمة SHA-256 لكل ملف جوه الأرشيف |
| `parts.json` | وصف الأجزاء وأحجامها |
| `README.md` | نفس الكلام ده |

## إزاي تجمّع الأرشيف

```bash
cat frames-part-*.zip > frames.zip
unzip frames.zip -d frames
sha256sum -c MANIFEST-sha256.tsv
```

## التحليل

الفهرس والأرقام وناتج التحليل على ريبو منفصل:

https://github.com/mayasser72/diefco-analysis

## حقوق

الفريمات مرجع بصري وتحليل فقط. حقوق اللعبة وأصولها لـ Babil Games / Stillfront.
