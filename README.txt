================================================================
  Ganjeh 1.0.0  —  Password Manager شخصی، کاملاً آفلاین و محلی
================================================================

محتوای پوشه
------------
PasswordManager/
│
├── index.html              خود برنامه (تمام HTML/CSS/JS داخل همین یک فایل؛ هیچ وابستگی خارجی)
├── vault.enc.json          Vault اصلی، رمزنگاری‌شده با AES-256-GCM   (نسخه DEMO)
├── vault.backup.enc.json   Backup رمزنگاری‌شده (یک revision قدیمی‌تر)  (نسخه DEMO)
├── PasswordManager.xlsx    نسخه Excel برای مقایسه — با رمزنگاری واقعی Excel (Agile/AES-256)
└── README.txt              همین فایل

!!! مهم: فایل‌های DEMO !!!
  vault.enc.json و vault.backup.enc.json فقط داده‌ی ساختگی دارند تا بتوانید برنامه را تست کنید.
    Master Password دمو:   Demo-Vault-Only-2026!
  رمز فایل Excel دمو:      Ganjeh-Excel-Demo-2026!
  چون این رمزها اینجا نوشته شده‌اند، هیچ‌وقت اطلاعات واقعی را در فایل‌های دمو نگذارید.
  برای استفاده واقعی: یک Vault جدید بسازید (پایین‌تر) و فایل‌های دمو را پاک کنید.


1) نحوه اجرا
-------------
  - روی index.html دوبار کلیک کنید. توصیه: Microsoft Edge یا Google Chrome (نسخه جدید).
  - اینترنت لازم نیست. برنامه در Airplane Mode هم کامل کار می‌کند.
  - در Edge/Chrome برنامه می‌تواند مستقیم روی vault.enc.json ذخیره کند (File System Access API).
  - در Firefox این API وجود ندارد؛ برنامه به حالت جایگزین می‌رود: Vault رمزنگاری‌شده در حافظه مرورگر
    نگه داشته می‌شود و فایل‌ها را با دکمه Download دستی ذخیره می‌کنید.

  تست با فایل دمو:
    Open vault.enc.json…  ←  فایل vault.enc.json را انتخاب کنید  ←  Master Password دمو را وارد کنید.


2) ساخت Vault جدید
-------------------
  1. Create new vault را بزنید.
  2. Master Password حداقل ۱۲ کاراکتر و قوی (برنامه رمزهای ضعیف را قبول نمی‌کند).
     بهترین انتخاب: یک جمله‌ی بلند از ۴ تا ۶ کلمه‌ی تصادفی.
  3. تأیید کنید که فراموش‌کردن رمز = از دست رفتن همیشگی اطلاعات. هیچ «بازیابی رمز»ی وجود ندارد.
  4. صفحه «Now give it a home»:
       - vault.enc.json  ← در پوشه PasswordManager ذخیره کنید (فایل دمو را جایگزین کنید).
       - vault.backup.enc.json ← ترجیحاً روی یک درایو دیگر یا فلش.
     از این به بعد بعد از هر تغییر، هر دو فایل خودکار به‌روز می‌شوند (فقط Edge/Chrome).
  5. دفعه بعد که index.html را باز کنید، صفحه Unlock Vault نمایش داده می‌شود.

  نکته مرورگر: یک فایل HTML اجازه ندارد خودش پوشه کنارش را بخواند. برای همین:
  - اولین بار باید vault.enc.json را خودتان انتخاب کنید (Open یا Save).
  - مرورگر «اتصال» به فایل را به خاطر می‌سپارد؛ هنگام Unlock ممکن است یک‌بار اجازه دسترسی بپرسد.
  - اگر فایل را جابه‌جا کنید، از Backup & Recovery دوباره Link کنید.


3) ساخت Backup
---------------
  در منوی Backup & Recovery:
  - Create backup      ← یک کپی رمزنگاری‌شده با تاریخ: vault.backup-YYYY-MM-DD_HHMM.enc.json
                          (برای نگهداری چند نسخه Backup؛ هر بار یک فایل جدید)
  - Link file (backup) ← فایل vault.backup.enc.json را به‌عنوان آینه خودکار تنظیم می‌کند.
  - Export encrypted vault ← کپی قابل‌حمل برای کامپیوتر دیگر.
  - Version history    ← تا ۱۰ نسخه قبلی رمزنگاری‌شده داخل مرورگر (حداکثر هر ۱۰ دقیقه یک نسخه
                          و همیشه قبل از هر Restore). با پاک کردن داده‌های مرورگر از بین می‌روند.

  همه فایل‌های Backup رمزنگاری‌شده‌اند. هیچ پسوردی به‌صورت Plain Text داخلشان نیست
  (این در تست‌ها بررسی شد).


4) Restore و بررسی Backup
--------------------------
  - Validate backup: فایل را بررسی می‌کند و دقیقاً می‌گوید کدام مرحله خراب است:
      خوانا بودن فایل ← JSON معتبر ← فرمت Ganjeh ← نسخه سازگار ← سالم بودن Header ← رمزگشایی و Integrity
  - Restore backup: فایل را انتخاب کنید ← در صورت نیاز رمز همان فایل را بدهید ← تأیید کنید.
    وضعیت فعلی قبل از جایگزینی در Version history ذخیره می‌شود.
  - اگر Backup با رمز قدیمی ساخته شده باشد، بعد از Restore همان رمز قدیمی Vault را باز می‌کند.

  پیام‌های خطا:
    "Wrong master password"                    ← رمز اشتباه است (فایل سالم است).
    "...failed its integrity check"            ← رمز درست است ولی فایل خراب/دستکاری شده ← از Backup بازیابی کنید.
    "not valid JSON"                           ← فایل ناقص یا خراب است (مثلاً کپی نیمه‌کاره).
    "newer index.html"                         ← فایل با نسخه جدیدتر برنامه ساخته شده.
  هنگام Unlock، اگر فایل اصلی خراب باشد برنامه خودش به ترتیب کپی مرورگر و فایل Backup متصل را امتحان می‌کند
  و جدیدترین نسخه سالم (بیشترین revision) را باز می‌کند.


5) Safe Save — جلوگیری از خراب شدن فایل هنگام ذخیره
-----------------------------------------------------
  هر ذخیره این مراحل را طی می‌کند:
    1. رمزنگاری با IV تصادفی جدید
    2. خود-آزمایی: همان متنی که قرار است نوشته شود parse و رمزگشایی می‌شود. اگر شکست بخورد، چیزی نوشته نمی‌شود.
    3. نوشتن در حافظه مرورگر (IndexedDB، یک transaction اتمی)
    4. نوشتن در vault.enc.json با createWritable: مرورگر در فایل موقت می‌نویسد و فقط در پایان جایگزین می‌کند
       (atomic). بعد فایل دوباره خوانده و با متن اصلی مقایسه می‌شود.
    5. فقط بعد از موفقیت فایل اصلی، آینه vault.backup.enc.json نوشته می‌شود.
  محدودیت صادقانه: «اتمی بودن» به پیاده‌سازی مرورگر و سیستم فایل بستگی دارد. در Firefox (دانلود دستی)
  این تضمین وجود ندارد؛ مسئولیت جایگزینی فایل با شماست.


6) استفاده از Excel (PasswordManager.xlsx)
-------------------------------------------
  - فایل با رمزنگاری استاندارد Excel (ECMA-376 Agile Encryption: AES-256-CBC، SHA-512، 100,000 تکرار،
    HMAC برای Integrity) رمزنگاری شده است. بدون رمز، محتوای آن قابل خواندن نیست.
  - رمز دمو را فوراً عوض کنید: File > Info > Protect Workbook > Encrypt with Password.
  - Sheetها: Instructions، Passwords (Table + Filter + Freeze Panes + Category Dropdown)، Categories، Settings.
    پسورد کوتاه‌تر از ۱۲ کاراکتر قرمز و پسورد تکراری زرد می‌شود.
  - انتقال به Ganjeh: File > Save As > CSV UTF-8  ←  در Ganjeh: Backup & Recovery > Import CSV  ←  CSV را پاک کنید.

  شفافیت درباره نحوه ساخت: ابزارهای این محیط (LibreOffice 7.4) هنگام ذخیره XLSX رمز را بی‌صدا نادیده
  می‌گرفتند و فایل باز و خوانا تولید می‌کردند. برای همین رمزنگاری Excel مستقیم طبق مشخصات MS-OFFCRYPTO
  پیاده‌سازی شد و با دو روش مستقل تأیید شد: LibreOffice فایل را با رمز درست باز کرد، و یک رمزگشای جداگانه
  رمز اشتباه را رد کرد، HMAC را تأیید کرد و فایل را بایت‌به‌بایت به نسخه اصلی برگرداند.
  در خود Microsoft Excel تست نشده است. اگر Excel آن را باز نکرد، با رمز در LibreOffice باز کنید و
  از Excel دوباره Encrypt with Password بزنید.

  هشدارهای Excel:
  - Protect Sheet / Protect Workbook Structure / مخفی کردن ستون = رمزنگاری نیست؛ در چند ثانیه برداشته می‌شود.
  - فایل .xlsx بدون Encrypt with Password یعنی پسوردها به‌صورت Plain Text.
  - وقتی فایل باز است، همه پسوردها روی صفحه دیده می‌شوند؛ AutoRecover و فایل‌های موقت ممکن است نسخه
    رمزنگاری‌نشده نگه دارند؛ AutoSave/OneDrive ممکن است فایل را به Cloud بفرستد.
  جمع‌بندی: برای پسوردهای واقعی از Ganjeh استفاده کنید؛ Excel فقط برای مقایسه.


7) مشخصات امنیتی
-----------------
  رمزنگاری Vault:   AES-256-GCM (Web Crypto API)، IV تصادفی ۹۶ بیتی برای هر ذخیره
  مشتق‌سازی کلید:    PBKDF2-HMAC-SHA256، 600,000 تکرار، Salt تصادفی ۱۲۸ بیتی برای هر Vault
  یکپارچگی Header:  تمام فیلدهای header (kdf، cipher، vaultId، revision، تاریخ‌ها) به‌عنوان AAD به ciphertext
                    گره خورده‌اند؛ دستکاری حتی revision رمزگشایی را رد می‌کند (تست شد).
  تشخیص رمز اشتباه: PBKDF2 ۵۱۲ بیت تولید می‌کند: ۲۵۶ بیت کلید AES و ۲۵۶ بیت که SHA-256 آن به اسم
                    "check" ذخیره می‌شود. حدس زدن رمز از این راه همان هزینه PBKDF2 را دارد.
  کلید در حافظه:     CryptoKey غیرقابل‌استخراج (non-extractable). Master Password هیچ‌جا ذخیره نمی‌شود.
  CSP:               default-src 'none'؛ فقط اسکریپت و استایل داخلی با hash مجازند؛ connect-src 'none'
                    (هیچ درخواست شبکه‌ای ممکن نیست)؛ Trusted Types (هر innerHTML تصادفی خطا می‌دهد).
  XSS:               تمام متن کاربر فقط با textContent نمایش داده می‌شود. eval / innerHTML / Function استفاده نشده.
  لینک‌ها:            فقط http/https؛ javascript: و موارد مشابه رد می‌شوند.
  Console:           برنامه هیچ چیزی در Console چاپ نمی‌کند (تست شد: صفر پیام).
  Auto Lock:         بعد از عدم فعالیت (پیش‌فرض ۵ دقیقه)، وقتی پنجره مخفی است (پیش‌فرض ۶۰ ثانیه)،
                    دستی (دکمه Lock vault یا Ctrl+Shift+L).
  Clipboard:         بعد از ۲۰ ثانیه (قابل تنظیم) پاک می‌شود.
  نمایش پسورد:        پیش‌فرض مخفی؛ Show فقط ۱۵ ثانیه و با خروج از پنجره دوباره مخفی می‌شود.
  تلاش‌های اشتباه:    بعد از ۳ بار، تأخیر افزایشی (فقط محافظت UI؛ مهاجمی که فایل را دارد آن را دور می‌زند.
                    محافظت واقعی، PBKDF2 و قوی بودن Master Password است).

  ساختار فایل vault.enc.json (برای سازگاری با نسخه‌های آینده):
    format: "ganjeh-vault", version: 1
    kdf:    { name, hash, iterations, salt, check }
    cipher: { name: "AES-GCM", keyBits: 256, tagBits: 128, iv }
    encryptedData: base64(ciphertext || tag)
    metadata: { app, appVersion, kind, vaultId, revision, schemaVersion, createdAt, updatedAt }
  برنامه‌ی آینده می‌تواند version و schemaVersion را ببیند و مرحله‌به‌مرحله migrate کند. اگر تعداد تکرار
  KDF پایین‌تر از استاندارد فعلی باشد، Vault هنگام Unlock خودکار با پارامترهای جدید دوباره رمزنگاری می‌شود.

  بازیابی مستقل از برنامه (اگر روزی index.html در دسترس نبود) — Python 3 + کتابخانه cryptography:
  ---------------------------------------------------------------------------------------------
  import json, base64, hashlib, getpass
  from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
  from cryptography.hazmat.primitives import hashes
  from cryptography.hazmat.primitives.ciphers.aead import AESGCM
  e = json.load(open('vault.enc.json')); k = e['kdf']; m = e['metadata']; b = base64.b64decode
  bits = PBKDF2HMAC(algorithm=hashes.SHA256(), length=64, salt=b(k['salt']),
                    iterations=k['iterations']).derive(getpass.getpass().encode())
  assert base64.b64encode(hashlib.sha256(bits[32:]).digest()).decode() == k['check'], 'wrong password'
  aad = json.dumps({'format': e['format'], 'version': e['version'], 'kdf': k,
        'cipher': {'name': e['cipher']['name'], 'keyBits': e['cipher']['keyBits'], 'tagBits': e['cipher']['tagBits']},
        'metadata': {x: m[x] for x in ('vaultId','revision','schemaVersion','createdAt','updatedAt')}},
        sort_keys=True, separators=(',', ':')).encode()
  data = json.loads(AESGCM(bits[:32]).decrypt(b(e['cipher']['iv']), b(e['encryptedData']), aad))
  for x in data['entries']: print(x['service'], x['username'], x['password'])
  ---------------------------------------------------------------------------------------------


8) محدودیت‌های امنیتی (صادقانه)
--------------------------------
  - مرورگر یک Password Manager بومی (Native) نیست. اگر کامپیوتر شما Malware یا Keylogger داشته باشد،
    هیچ برنامه‌ای (از جمله این) نمی‌تواند Master Password یا پسوردهای باز را محافظت کند.
  - پاک‌سازی حافظه: JavaScript اجازه پاک کردن قطعی رشته‌ها (string) را نمی‌دهد. برنامه هنگام Lock همه
    ارجاع‌ها، کلید، DOM و cache را دور می‌اندازد و بافرهای باینری را صفر می‌کند، اما تا Garbage Collector
    کار نکند، کپی‌هایی ممکن است در RAM بمانند. بستن کامل مرورگر امن‌تر است.
  - Clipboard: برنامه Clipboard را پاک می‌کند، ولی Windows Clipboard History (Win+V) و Cloud Clipboard
    ممکن است کپی را نگه دارند. پیشنهاد: Settings > System > Clipboard > Clipboard history = Off.
    پاک‌سازی Clipboard هر چیزی را که در آن لحظه در Clipboard است پاک می‌کند (امنیت بر راحتی ترجیح داده شد).
    اگر پنجره در لحظه پاک‌سازی در فوکوس نباشد، مرورگر اجازه نمی‌دهد و پاک‌سازی هنگام برگشت انجام می‌شود.
  - Auto Lock: مرورگرها تایمر تب‌های پس‌زمینه را کند می‌کنند؛ برنامه هنگام برگشت به تب، زمان سپری‌شده را
    بررسی می‌کند و در صورت لزوم فوراً قفل می‌کند.
  - حافظه مرورگر روی file://: در Chrome/Edge همه فایل‌های محلی HTML یک فضای ذخیره مشترک دارند. کپی
    داخل مرورگر رمزنگاری‌شده است، پس قابل خواندن نیست، ولی یک فایل HTML مخرب محلی می‌تواند آن را پاک کند.
    به همین دلیل vault.enc.json روی دیسک منبع اصلی است. HTML ناشناس را روی این کامپیوتر باز نکنید.
  - مرورگر ممکن است پیشنهاد «ذخیره رمز» برای Master Password بدهد: رد کنید (Never).
  - Export CSV عمداً رمزنگاری‌نشده است (برای انتقال به برنامه‌های دیگر). نیاز به Master Password دارد.
    بعد از استفاده حذف کنید و Recycle Bin را خالی کنید. خانه‌های متنی که با = + - @ شروع می‌شوند
    یک ' در ابتدا می‌گیرند تا Excel آنها را فرمول اجرا نکند (ستون Password دست‌نخورده می‌ماند).
  - دکمه Open website تنها کاری است که شبکه را لمس می‌کند: فقط با کلیک شما، در تب جدید، بدون Referrer.
  - Brute-force: اگر کسی فایل Vault را بدزدد، فقط قدرت Master Password از شما محافظت می‌کند.
    600,000 تکرار PBKDF2 حدس زدن را کند می‌کند، اما رمز ضعیف همچنان قابل شکستن است.
  - این برنامه توسط یک شرکت امنیتی مستقل Audit نشده است.


9) هشدارهای Backup
-------------------
  دو فایل در یک پوشه یا یک هارد = Backup واقعی نیست.
  خرابی هارد، سرقت لپ‌تاپ، Ransomware یا پاک شدن تصادفی پوشه، هر دو را با هم از بین می‌برد.
  قانون 3-2-1:
    3 نسخه از اطلاعات
    2 نوع حافظه متفاوت (مثلاً SSD لپ‌تاپ + فلش USB)
    1 نسخه در مکان دیگر (فلش در کشو در خانه دیگر، هارد اکسترنال نزد خانواده)
  هر چند ماه یک‌بار یک Backup را با Validate backup تست کنید. Backup تست‌نشده فقط یک امید است.


10) روش صحیح نگهداری فایل‌ها
-----------------------------
  - index.html را همراه Backupها نگه دارید (بدون آن هم با اسکریپت بخش ۷ قابل بازیابی است).
  - Master Password را روی کاغذ بنویسید و در جای امن فیزیکی نگه دارید، نه در فایل کنار Vault.
  - Vault را داخل پوشه‌ای که با Cloud همگام می‌شود نگذارید، مگر آگاهانه (رمزنگاری‌شده است، ولی
    هدف شما «کاملاً آفلاین» بود).
  - بعد از تغییر Master Password یک Backup جدید بسازید؛ Backupهای قدیمی با رمز قدیمی باز می‌شوند.
  - Windows را به‌روز نگه دارید و از BitLocker برای رمزنگاری کل دیسک استفاده کنید.


11) آزمایش‌هایی که قبل از تحویل انجام شد
----------------------------------------
  در Chromium (headless) روی file:// با تمام CSP فعال:
   ✓ هیچ درخواست شبکه‌ای (صفر)          ✓ هیچ پیام Console (صفر)         ✓ هیچ خطای JavaScript (صفر)
   ✓ رمز اشتباه تشخیص داده شد            ✓ باز کردن vault.enc.json دمو     ✓ Search (bank → 2، github → 1)
   ✓ افزودن/ویرایش/حذف/Duplicate/Favorite ✓ متن XSS به‌صورت متن ساده نمایش داده شد   ✓ آدرس javascript: رد شد
   ✓ IndexedDB و فایل Backup هیچ پسورد Plain Text ندارند
   ✓ Validate: فایل سالم / ciphertext دستکاری‌شده / metadata دستکاری‌شده / JSON خراب / نسخه آینده
   ✓ Restore از vault.backup.enc.json      ✓ Lock و Unlock دوباره           ✓ قفل خودکار هنگام مخفی شدن پنجره
   ✓ Save اتمی و آینه Backup با File System Access (شبیه‌سازی‌شده)   ✓ Export CSV با رمز
  تست نشده روی سخت‌افزار واقعی ویندوز: لطفاً یک‌بار کل چرخه Create → Backup → Restore را خودتان امتحان کنید.

Shortcuts:  /  یا Ctrl+K = جستجو   ·   N = آیتم جدید   ·   Ctrl+Shift+L = قفل
