# Proxy Builder

یک وب‌اپلیکیشن قدرتمند و مستقل با سه ابزار:

<ul dir="rtl" style="direction: rtl; text-align: right;">
  <li><b>🛡️ ECH</b> (تب پیش‌فرض) — ارتقای لینک <b>VLESS</b> یا <b>Trojan</b> با افزودن پارامترهای <code>fp</code> (اثر انگشت TLS، پیش‌فرض <code>chrome</code>) و <code>ech</code> (ECH Config List) به‌همراه قابلیت تغییر سرور (IP/دامنه) — خروجی لینکی آماده برای وارد کردن در کلاینت خودتان.</li>
  <li><b>🧬 Fragment + Fingerprint</b> — ارتقای لینک <b>VLESS</b> یا <b>Trojan</b> با افزودن پارامترهای <code>cs</code> (لیست Cipher Suites)، <code>fm</code> (Fragment Mask) و <code>fp</code> (اثر انگشت TLS) به‌همراه قابلیت تغییر سرور (IP/دامنه) — خروجی لینکی آماده برای وارد کردن در کلاینت خودتان. ساب‌تب <b>📥 Subscription</b> آن لینک اشتراک را می‌گیرد (یا محتوایش را) و همه کانفیگ‌های <b>VLESS</b> و <b>Trojan</b> داخل آن را دسته‌جمعی ارتقا می‌دهد، با خروجی کپی، <code>.txt</code> و <code>base64</code>.</li>
  <li><b>🔗 Chain Builder</b> — ترکیب دو کانفیگ پراکسی به یک کانفیگ واحد <b>Xray</b> یا <b>Sing-box</b> برای افزایش پایداری اتصال و استفاده از آی‌پی ثابت.</li>
</ul>

تمام پردازش‌ها درون مرورگر شما انجام می‌شود. هیچ داده‌ای به سروری ارسال نمی‌گردد. دریافت لینک اشتراک فقط با همان آدرسی که وارد کرده‌اید ارتباط برقرار می‌کند؛ محتوای جای‌گذاری یا رها‌شده هرگز از مرورگر شما خارج نمی‌شود.

## 🚀 ویژگی‌ها

### 🛡️ ECH
<ul dir="rtl" style="direction: rtl; text-align: right;">
  <li><b>جای‌گذاری و ارتقا</b>: لینک تکی یا چندگانه (تک‌به‌تک در هر خط) از <code>vless://</code> یا <code>trojan://</code> را جای‌گذاری کنید و لینک‌های ارتقایافته با پارامترهای <code>fp</code> و <code>ech</code> دریافت کنید. اگر یک اشتراک رمزگذاری‌شده (یک بلوک base64، بلوک چندخطی یا base64 خط‌به‌خط) را اینجا جای‌گذاری کنید، به همه کانفیگ‌های VLESS/Trojan داخل آن باز می‌شود و به‌جای یک لینک ادغام‌شده، همه را ارتقا می‌دهد.</li>
  <li><b>ورودی اشتراک</b>: لینک اشتراک را برای دانلود در مرورگر جای‌گذاری کنید — یا محتوای آن را (متن ساده یا base64) جای‌گذاری کنید — تا همه کانفیگ‌های VLESS و Trojan داخل آن با همان گزینه‌های ECH ارتقا یابند. تغییر سرور در اینجا نادیده گرفته می‌شود (هر کانفیگ آدرس خودش را نگه می‌دارد)؛ با تغییر گزینه‌های ECH، کانفیگ‌های گرفته‌شده بدون دانلود مجدد ارتقا می‌یابند.</li>
  <li><b>تغییر سرور</b>: فیلد سرور (IP/دامنه) فقط برای کانفیگ تکی به‌صورت خودکار از URL استخراج می‌شود و قابل ویرایش است. در حالت چند کانفیگ، این فیلد خالی می‌ماند و فقط اگر مقدار دلخواه وارد کنید روی همه کانفیگ‌ها اعمال می‌شود (پشتیبانی از IPv4، IPv6 و دامنه).</li>
  <li><b>اثر انگشت (Fingerprint)</b>: پیش‌فرض <code>chrome</code> با گزینه‌های <code>unsafe</code>، <code>firefox</code>، <code>safari</code>، <code>random</code> و <code>none</code>.</li>
  <li><b>پریست‌های ECH</b>: سلکتور <code>ECH Server</code> از ابتدا با مقدار پیشنهادی <code>https://8.8.8.8/dns-query</code> پر شده است و ۲۳ پریست ارائه می‌دهد: ۱۸ پریست اصلی cloudflare-ech.com روی ریزالورهای UDP عمومی، به‌همراه <code>iranva.ir+udp://1.1.1.1</code>، <code>crypto.cloudflare.com+udp://1.1.1.1</code> و سه آدرس DoH <code>https://94.140.14.14/dns-query</code>، <code>https://9.9.9.9/dns-query</code> و <code>https://8.8.8.8/dns-query</code> که دست‌نخورده عبور می‌کنند. فیلد همچنان دستی قابل ویرایش است؛ ویرایش دستی سلکتور را به <code>custom — manual value</code> می‌برد و انتخاب هر پریست مقدار فیلد را بازنویسی می‌کند.</li>
  <li><b>دامنه خالی</b>: نوشتن فقط دامنه (مثل <code>cloudflare-ech.com</code>) به‌صورت خودکار <code>+udp://8.8.8.8</code> اضافه می‌کند؛ مقدار base64 دست‌نخورده عبور می‌کند.</li>
  <li><b>آگاه از TLS</b>: پارامتر <code>ech</code> فقط زمانی اضافه می‌شود که کانفیگ از امنیت <code>tls</code> استفاده کند. با خالی کردن فیلد، آن پارامتر حذف می‌شود.</li>
  <li><b>کپی با یک کلیک</b>: کپی مستقیم لینک ارتقایافته در کلیپ‌بورد.</li>
  <li><b>خروجی</b>: دانلود <code>.txt</code> (هر خط یک کانفیگ) یا <code>base64 .txt</code> (فرمت استاندارد بدنه اشتراک).</li>
  <li><b>پشتیبانی از پروتکل‌ها</b>: <b>VLESS</b> و <b>Trojan</b>.</li>
</ul>

### 🧬 Fragment + Fingerprint
<ul dir="rtl" style="direction: rtl; text-align: right;">
  <li><b>جای‌گذاری و ارتقا</b>: لینک تکی یا چندگانه (تک‌به‌تک در هر خط) از <code>vless://</code> یا <code>trojan://</code> را جای‌گذاری کنید و لینک‌های ارتقایافته با پارامترهای <code>cs</code>، <code>fm</code> و <code>fp</code> دریافت کنید. اگر یک اشتراک رمزگذاری‌شده (یک بلوک base64، بلوک چندخطی یا base64 خط‌به‌خط) را اینجا جای‌گذاری کنید، به همه کانفیگ‌های VLESS/Trojan داخل آن باز می‌شود و به‌جای یک لینک ادغام‌شده، همه را ارتقا می‌دهد.</li>
  <li><b>پشتیبانی از چندین کانفیگ همزمان</b>: امکان جای‌گذاری لیست انبوه کانفیگ‌ها جهت پردازش، اعتبارسنجی و ارتقای دسته‌جمعی بدون تداخل در remark کانفیگ‌ها.</li>
  <li><b>تغییر سرور</b>: فیلد سرور (IP/دامنه) فقط برای کانفیگ تکی به‌صورت خودکار از URL استخراج می‌شود و قابل ویرایش است. در حالت چند کانفیگ، این فیلد خالی می‌ماند و فقط اگر مقدار دلخواه وارد کنید روی همه کانفیگ‌ها اعمال می‌شود (پشتیبانی از IPv4، IPv6 و دامنه).</li>
  <li><b>اثر انگشت (Fingerprint)</b>: پیش‌فرض <code>unsafe</code> با گزینه‌های <code>chrome</code>، <code>firefox</code>، <code>safari</code>، <code>random</code> و <code>none</code>.</li>
  <li><b>نسخه‌های فرگمنت (Fragment)</b>: فیلد <code>fm</code> دارای دو preset است — <code>v1</code> کلاسیک (<code>5,94,1</code> / <code>109,1</code> / split برابر <code>355</code>) و <code>v2</code> جدید (پیش‌فرض: <code>0,104,1</code> / <code>114,1</code> / split برابر <code>11</code>). با سلکتور <code>Fragment Version</code> جابه‌جا شوید؛ فیلد همچنان دستی قابل ویرایش است.</li>
  <li><b>آگاه از TLS</b>: پارامترهای <code>cs</code> و <code>fm</code> فقط زمانی اضافه می‌شوند که کانفیگ از امنیت <code>tls</code> استفاده کند. با خالی کردن هر فیلد، آن پارامتر حذف می‌شود.</li>
  <li><b>ساب‌تب اشتراک</b>: لینک اشتراک را مستقیم در مرورگر دریافت کنید، رمزگشایی (متن ساده، یک بلوک base64، یا base64 خط‌به‌خط) و ارتقای دسته‌جمعی کانفیگ‌های VLESS و Trojan داخل آن — یا محتوایش را جای‌گذاری کنید / فایل <code>.txt</code> ذخیره‌شده را روی کارت بیندازید تا دانلود لازم نباشد. از همان گزینه‌های <code>fp</code> / <code>cs</code> / <code>fm</code> بالا استفاده می‌شود؛ تغییر سرور نادیده گرفته می‌شود (هر کانفیگ آدرس خودش را نگه می‌دارد).</li>
  <li><b>providerهای بسته</b>: اگر provider هدر CORS نفرستد، خطا ۳ قدم راهنمایی به‌همراه دکمه <b>Open link</b> برای باز کردن لینک در تب جدید و کپی نشان می‌دهد.</li>
  <li><b>خروجی</b>: کپی در کلیپ‌بورد، دانلود <code>.txt</code> (هر خط یک کانفیگ) یا <code>base64 .txt</code> (فرمت استاندارد بدنه اشتراک).</li>
  <li><b>بدون ECH</b>: پارامتر <code>ech</code> فقط در تب <b>ECH</b> اعمال می‌شود — به کانفیگ‌های اشتراک اضافه نمی‌گردد.</li>
  <li><b>پشتیبانی از پروتکل‌ها</b>: فقط <b>VLESS</b> و <b>Trojan</b> ارتقا می‌یابند؛ بقیه پروتکل‌های داخل ساب شمرده‌شده و رد می‌شوند.</li>
</ul>

### 🔗 Chain Builder
<ul dir="rtl" style="direction: rtl; text-align: right;">
  <li><b>ترکیب دوگانه کانفیگ</b>: به‌راحتی یک پراکسی اولیه (مانند Worker/CDN) را با یک پراکسی زنجیره‌ای (Chain Proxy) ترکیب کنید.</li>
  <li><b>انتخاب فرمت هسته Xray</b>: گزینه‌ی <b>New Xray 26.12+ (flat settings)</b> (پیش‌فرض) یا <b>Old Xray ≤ 26.11 (vnext/servers)</b>؛ هسته‌ی Xray 26.12 فرمت آرایه‌ای قدیمی outboundها را حذف کرده، پس فرمت متناسب با هسته‌ی کلاینت خود را انتخاب کنید.</li>
  <li><b>پشتیبانی از پروتکل‌ها</b>: پشتیبانی از <b>VLESS</b>، <b>VMess</b>، <b>Trojan</b>، <b>Shadowsocks</b>، <b>SOCKS</b>، <b>HTTP</b> و <b>SSH</b>.</li>
  <li><b>خروجی دوگانه</b>: تولید کانفیگ JSON برای هر دو کلاینت <b>Xray</b> و <b>Sing-box</b>.</li>
  <li><b>پشتیبانی از ECH</b>: استخراج و افزودن خودکار تنظیمات ECH برای اتصالی امن‌تر.</li>
</ul>

## 📦 فرمت‌های خروجی

<table dir="rtl" width="100%" style="direction: rtl; text-align: right;">
  <thead>
    <tr>
      <th align="right">خروجی</th>
      <th align="right">کلاینت</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Xray JSON</b></td>
      <td>قابل استفاده در تمام کلاینت‌های سازگار با Xray&rlm; (مانند v2rayN&rlm;، v2rayNG&rlm;، Nekoray&rlm; و غیره).</td>
    </tr>
    <tr>
      <td><b>Sing-box JSON</b></td>
      <td>دارای زیر-تب‌های تخصصی برای کلاینت‌های مختلف (بخش پایین را ببینید).</td>
    </tr>
  </tbody>
</table>

### 📦 فرمت‌های تخصصی Sing-box
<ul dir="rtl" style="direction: rtl; text-align: right;">
  <li><b>Standard</b>: کانفیگ استاندارد هسته Sing-box.</li>
  <li><b>Nekoray</b>: بهینه‌سازی شده برای حداکثر سازگاری با <b>Nekoray</b>.</li>
  <li><b>Nekobox (Android)</b>: مخصوص اندروید؛ دارای <b>رابط مجازی TUN</b> برای شناسایی صحیح VPN در سیستم‌عامل (نمایش آیکون کلید) و پایداری بیشتر در شبکه موبایل.</li>
</ul>

## 🔗 شیوه کار Chain Builder

این ابزار کانفیگی تولید می‌کند که ترافیک شما را به این ترتیب مسیریابی می‌کند:

<p dir="rtl" align="center" style="direction: rtl;">
  <code>شما ⬅️ کانفیگ ۱ (پراکسی اولیه) ⬅️ کانفیگ ۲ (Chain) ⬅️ اینترنت</code>
</p>

این ساختار تضمین می‌کند که آی‌پی خروجی و نهایی شما همان آی‌پی <b>کانفیگ ۲ (Chain Proxy&rlm;)</b> باشد، که هویتی ثابت و پایدار برای وب‌سایت‌هایی که از آنها بازدید می‌کنید، فراهم می‌آورد.

## 🛠️ نحوه استفاده

برای پشتیبانی کامل از کلیپ‌بورد، این پوشه را به‌صورت محلی سرو کنید — مثلاً `python3 -m http.server` یا `npx serve` — سپس از طریق `http://localhost:PORT` (یا HTTPS) باز کنید؛ باز کردن مستقیم فایل (`file://`) به کپی دستی برمی‌گردد.

### 🛡️ ECH
<ol dir="rtl" style="direction: rtl; text-align: right;">
  <li>برنامه را باز کنید — تب <b>ECH</b> به‌صورت پیش‌فرض فعال است.</li>
  <li>لینک <b>VLESS</b> یا <b>Trojan</b> خود را جای‌گذاری کنید.</li>
  <li>در صورت نیاز گزینه‌ها را تنظیم کنید: تغییر سرور (به‌صورت خودکار از URL پر می‌شود)، اثر انگشت (پیش‌فرض <code>chrome</code>)، پریست سرور ECH یا مقدار دستی (دامنه خالی به‌صورت خودکار <code>+udp://8.8.8.8</code> اضافه می‌کند).</li>
  <li>روی <b>«Enhance URL»</b> کلیک کنید و لینک حاصل را کپی کرده و در کلاینت خود وارد کنید (هسته Xray، سینگ‌باکس ۱.۱۳ به بعد یا Clash نسخه ۱.۱۹.۲۰ به بعد).</li>
  <li>برای کانفیگ‌های انبوه، از کارت <b>ورودی اشتراک</b> استفاده کنید: لینک را جای‌گذاری کرده و <b>«Fetch & Enhance Sub»</b> را بزنید — یا محتوای اشتراک را مستقیم جای‌گذاری کنید.</li>
</ol>

### 🧬 Fragment + Fingerprint
<ol dir="rtl" style="direction: rtl; text-align: right;">
  <li>به تب <b>Fragment + Fingerprint</b> بروید.</li>
  <li>لینک <b>VLESS</b> یا <b>Trojan</b> خود را جای‌گذاری کنید.</li>
  <li>در صورت نیاز گزینه‌ها را تنظیم کنید: تغییر سرور (به‌صورت خودکار از URL پر می‌شود)، اثر انگشت، لیست Cipher Suites و Final Mask.</li>
  <li>روی <b>«Enhance URL»</b> کلیک کنید و لینک حاصل را کپی کرده و در کلاینت خود وارد کنید.</li>
  <li>برای کانفیگ‌های انبوه، به ساب‌تب <b>📥 Subscription</b> بروید: لینک اشتراک را جای‌گذاری کنید و <b>«Fetch & Enhance»</b> را بزنید — یا محتوای آن را جای‌گذاری کنید (یا فایل <code>.txt</code> را روی کارت بیندازید) تا دانلود لازم نباشد. اگر دانلود بسته بود، ۳ قدم نمایش‌داده‌شده را دنبال کنید (باز کردن لینک با <b>Open link</b>، کپی، جای‌گذاری و Fetch مجدد). کانفیگ‌های ارتقایافته را کپی یا دانلود کنید (<code>.txt</code> یا <code>base64 .txt</code>).</li>
</ol>

#### ✅ الزامات کلاینت
<ul dir="rtl" style="direction: rtl; text-align: right;">
  <li><b>ویندوز</b>: حتماً از نرم‌افزار <a href="https://github.com/patterniha/PattN">PattN</a> استفاده کنید.</li>
  <li><b>اندروید</b>: حتماً از نرم‌افزار <a href="https://github.com/patterniha/PattNG">PattNG</a> استفاده کنید.</li>
</ul>

### 🔗 Chain Builder
<ol dir="rtl" style="direction: rtl; text-align: right;">
  <li><b>کانفیگ ۱</b>: لینک پراکسی اول خود را جای‌گذاری کنید (این کانفیگ می‌تواند یک Cloudflare Worker&rlm;، CDN&rlm; یا هر پراکسی مشابهی باشد).</li>
  <li><b>کانفیگ ۲</b>: لینک پراکسی دوم که می‌خواهید ترافیک از آن عبور کند، جای‌گذاری نمایید.
    <ul>
      <li>برای <b>SSH</b>، روی دکمه 🔑 SSH کلیک کنید و مشخصات سرور، پورت، نام کاربری و رمز عبور را وارد نمایید.</li>
    </ul>
  </li>
  <li><b>تنظیمات</b>: در صورت نیاز، سرور DNS&rlm;، پورت SOCKS&rlm; یا گزینه‌ی <b>Xray Core Format</b> (<code>flat</code> برای Xray 26.12+ و <code>legacy</code> برای Xray ≤ 26.11) را تغییر دهید. routing در Xray ترافیک TCP و UDP (از جمله QUIC) را از chain عبور می‌دهد و DNS را با <code>dns-out</code> مدیریت می‌کند؛ sniffing ورودی هم HTTP/TLS/QUIC را با <code>routeOnly</code> پوشش می‌دهد.</li>
  <li><b>تولید خروجی</b>: روی "Generate Chained Config" (تولید کانفیگ زنجیره‌ای) کلیک کنید تا JSON&rlm; شما آماده شود.</li>
  <li><b>استفاده در کلاینت</b>: کد JSON&rlm; را کپی کرده یا به‌صورت فایل دانلود کنید و در کلاینت دلخواه خود استفاده نمایید.</li>
</ol>

## 📋 پروتکل‌های پشتیبانی‌شده

<table dir="rtl" width="100%" style="direction: rtl; text-align: right;">
  <thead>
    <tr>
      <th align="right">پروتکل</th>
      <th align="right">فرمت لینک</th>
      <th align="right">توضیحات</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>VLESS</b></td>
      <td dir="ltr" align="left"><code>vless://uuid@server:port?params</code></td>
      <td>پشتیبانی در هر سه ابزار</td>
    </tr>
    <tr>
      <td><b>VMess</b></td>
      <td dir="ltr" align="left"><code>vmess://base64-json</code></td>
      <td>فقط Chain Builder</td>
    </tr>
    <tr>
      <td><b>Trojan</b></td>
      <td dir="ltr" align="left"><code>trojan://password@server:port?params</code></td>
      <td>پشتیبانی در هر سه ابزار</td>
    </tr>
    <tr>
      <td><b>Shadowsocks</b></td>
      <td dir="ltr" align="left"><code>ss://base64(method:pass)@server:port</code></td>
      <td>فقط Chain Builder — عدم پشتیبانی از transport&rlm; (مانند ws&rlm;، grpc&rlm; و غیره) و همچنین فاقد پشتیبانی از TLS&rlm;.</td>
    </tr>
    <tr>
      <td><b>SOCKS</b></td>
      <td dir="ltr" align="left"><code>socks://user:pass@server:port</code></td>
      <td>فقط Chain Builder — باید شامل نام کاربری و رمز عبور باشد.</td>
    </tr>
    <tr>
      <td><b>HTTP</b></td>
      <td dir="ltr" align="left"><code>http://user:pass@server:port</code></td>
      <td>فقط Chain Builder — باید شامل نام کاربری و رمز عبور باشد.</td>
    </tr>
    <tr>
      <td><b>SSH</b></td>
      <td>دارای ۴ فیلد (سرور، پورت، نام کاربری، رمز عبور)</td>
      <td>فقط Chain Builder — <b>فقط برای Sing-box&rlm;</b> — توسط Xray&rlm; پشتیبانی نمی‌شود.</td>
    </tr>
  </tbody>
</table>

## ⚠️ نکات مهم

<ul dir="rtl" style="direction: rtl; text-align: right;">
  <li>ابزار <b>Fragment + Fingerprint</b> فقط از لینک‌های <b>VLESS</b> و <b>Trojan</b> پشتیبانی می‌کند.</li>
  <li><b>TLS الزامی است</b>: ابزار <b>Fragment + Fingerprint</b> فقط با کانفیگ‌هایی کار می‌کند که <b>TLS</b> فعال داشته باشند (امنیت <code>tls</code> یا <code>reality</code>). کانفیگ‌های غیر TLS پشتیبانی نمی‌شوند و کار نخواهند کرد.</li>
  <li>پارامترهای <b>cs</b> (Cipher Suites) و <b>fm</b> (Final Mask) فقط زمانی اضافه می‌شوند که کانفیگ از امنیت <b>tls</b> استفاده کند.</li>
  <li>کانفیگ‌های <b>SOCKS</b> و <b>HTTP</b> باید حتماً دارای <b>نام کاربری و رمز عبور</b> باشند.</li>
  <li>هسته <b>Xray</b> از کانفیگ‌های <b>raw</b> (بدون هدر TCP&rlm;) پشتیبانی نمی‌کند؛ به‌جای آن باید از TCP&rlm; با هدر http&rlm; استفاده کرد.</li>
  <li>کانفیگ‌های <b>Shadowsocks</b> نمی‌توانند هیچ نوع transport&rlm; (مانند WebSocket&rlm;، gRPC&rlm;، HTTPUpgrade&rlm; و غیره) داشته باشند و فاقد قابلیت TLS&rlm; هستند.</li>
  <li>پروتکل <b>SSH</b> تنها توسط <b>Sing-box</b> پشتیبانی می‌شود. زمانی که از SSH&rlm; استفاده می‌کنید، تب مربوط به Xray&rlm; به‌صورت خودکار غیرفعال خواهد شد. برای استفاده از آن، لطفاً کلاینت <a href="https://sing-box.sagernet.org/">sing-box&rlm;</a> را به کار ببرید.</li>
</ul>

## 🔧 انتقال‌های (Transports) پشتیبانی‌شده

TCP، TCP (http header)، WebSocket، gRPC، HTTPUpgrade

## 🔒 پروتکل‌های رمزنگاری (TLS) پشتیبانی‌شده

TLS، Reality، None

## 📦 تکنولوژی‌های استفاده‌شده

<ul dir="rtl" style="direction: rtl; text-align: right;">
  <li><b>HTML5</b>: ساختار معنایی.</li>
  <li><b>CSS3</b>: متغیرهای سفارشی، افکت‌های شیشه‌ای (Glassmorphism) و انیمیشن‌ها.</li>
  <li><b>JavaScript</b>: منطق اصلی برای پارس لینک، ارتقای کانفیگ و تولید JSON.</li>
  <li><b>فونت‌ها</b>: فونت‌های Inter و JetBrains Mono به‌صورت محلی (پوشه <code>fonts/</code> با فرمت woff2) میزبانی می‌شوند — هیچ درخواستی به CDN فونت ارسال نمی‌گردد.</li>
</ul>

## 🛡️ کردیت‌ها (Credits)

<ul dir="rtl" style="direction: rtl; text-align: right;">
  <li>منطق ارتقای <b>Fragment + Fingerprint</b> (افزودن پارامترهای <code>cs</code> / <code>fm</code> / <code>fp</code> و فرمت خروجی لینک) بر اساس رفتار «Export to Clipboard» پروژه‌ی <a href="https://github.com/patterniha/PattNG">PattNG</a> طراحی شده است.</li>
  <li>ابزار <b>Chain Builder</b> از منطق و ساختار پروژه متن‌باز <a href="https://github.com/bia-pain-bache/BPB-Worker-Panel">BPB-Worker-Panel</a> و این <a href="https://gist.github.com/alireza-delavari/62e56af0d59c92b5b1798f1442f90f61">تنظیمات Sing-box</a> ایده گرفته است.</li>
</ul>

## 📚 لاگ تصمیم‌ها

تصمیم‌های قطعی در `plans/README.md` ثبت می‌شود (ملاک همان است — اگر این خلاصه قدیمی شد، لاگ معتبر است؛ اگر لاگ بزرگ‌تر شد، فقط به اشاره بسنده می‌کنیم):
- رفتار بالک VMess رفتار مستند است، نه کمبود.
- پریست‌های ECH قابل‌ویرایش رد شد — فیلد دستی مقادیر سفارشی را پوشش می‌دهد.
- تفکیک گادفایل به تعویق افتاد تا پوشش pure کامل شود (011/016/017 در بازبینی انجام شد).
- پاس‌ترو `domain+resolver` برای ech در Xray طبق مستندات Xray درست است (C-11 رد شد).
- موارد سبز کم‌اهمیت (packet_encoding، نگاشت لاگ، قانون remote-dns، link rel، ماسک اعتبار) خارج از scope اپراتور است، نه رد بر اساس شایستگی.

---
توسعه‌یافته با ❤️ برای حریم خصوصی شما.