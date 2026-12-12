SUTHRA PUNJAB - FAZILPUR FIELD MANAGEMENT (ابتدائی پروٹوٹائپ)

فائلیں:
- index.html: مرکزی موبائل ویب ایپ
- fazilpur-map.html: فاضل پور کا نقشہ
- manifest.json اور sw.js: PWA انسٹال/بنیادی cache

GitHub Pages پر اپلوڈ:
1) ان چاروں فائلوں کو ایک ہی repository کے root میں رکھیں۔
2) GitHub Settings > Pages > Deploy from a branch > main > /(root) > Save
3) چند منٹ بعد GitHub Pages کا لنک کھولیں۔
4) Chrome menu > Add to Home screen / Install app۔

استعمال:
- ورکرز ٹیب میں 220 ابتدائی IDs میں نام، سیکٹر اور مستقل تصویر شامل کریں۔
- Attendance میں QR اسکین کریں (اگر براؤزر BarcodeDetector سپورٹ کرے) یا ID دستی درج کریں۔
- GPS چیک کریں، Live Photo لیں، دونوں تصاویر دیکھ کر Admin Match checkbox منتخب کرے، پھر حاضری محفوظ کریں۔
- Before/After ٹیب میں دونوں تصاویر اور ورکر تفصیل محفوظ کریں۔
- Reports سے CSV فائل Excel میں کھولیں۔

اہم حدود:
- یہ APK نہیں؛ GitHub Pages پر چلنے والی PWA/ویب ایپ ہے۔ Chrome سے Home Screen پر شامل کی جا سکتی ہے۔
- ڈیٹا اسی موبائل/اسی براؤزر میں localStorage میں رہتا ہے۔ براؤزر کا data صاف کرنے سے ریکارڈ ضائع ہو سکتا ہے؛ پہلے CSV export/backup کریں۔
- مختلف موبائلز کے درمیان Sync، حقیقی محفوظ Admin/Worker لاگ اِن، مرکزی database اور GPS geofence ابھی شامل نہیں۔ ان کے لیے Firebase/Supabase جیسے backend کی configuration اور حفاظتی قواعد درکار ہیں۔
- QR تصاویر بنانے اور Satellite Map/Leaflet کے لیے انٹرنیٹ درکار ہے۔ GPS/Camera عموماً HTTPS پر اجازت کے ساتھ کام کرتے ہیں۔
- حاضری میں GPS صرف coordinates ریکارڈ کرتا ہے؛ سیکٹر کے اندر ہونے کی خودکار پابندی نہیں لگاتا۔ تصویر کا موازنہ Admin خود کرتا ہے، خودکار face recognition نہیں۔
