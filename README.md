


# 🛡️ Security Module - Password & Authentication System

## 🟣 Overview


This project is a comprehensive security module designed to enhance authentication and password management practices using modern cybersecurity techniques. It is built with FastAPI and provides a set of powerful features including secure password generation, passphrase creation, password breach detection via the Have I Been Pwned API, and Two-Factor Authentication (2FA) using Time-based One-Time Passwords (TOTP).
The system also integrates QR Code generation for seamless setup with authentication applications such as Google Authenticator. All functionalities are exposed through a fully interactive Swagger UI, allowing easy testing and exploration of the API.

## ⭐ Features

- 🔐 Strong password generation  
- 🔑 Secure passphrase creation  
- 🔍 Password breach detection (external API)  
- 📱 Two-Factor Authentication (2FA) with TOTP  
- 🧾 QR Code generation for easy setup  
- ⚡ Interactive API testing with Swagger UI  
- 🚀 Fast and lightweight backend using FastAPI

## 🧰 Technologies Used


### 🧠 Core


- 🐍 **Python** – Main programming language  
- ⚡ **FastAPI** – High-performance web framework  
- 🚀 **Uvicorn** – ASGI server for running the app 

### 📚 Libraries

- 🔐 **pyotp** → Used for Two-Factor Authentication (2FA)  
- 🧾 **qrcode** → Generates QR codes for easy setup  
- 🌐 **requests** → Handles external API calls  
- 🔑 **hashlib** → Secure password hashing  
- 🎲 **secrets**, **string** → Strong password generation  
- ✔️ **re** → Input validation using regular expressions  

<h2>📝 Project Explanation</h2>

<div style="border:1px solid #e1e4e8; padding:20px; border-radius:10px;">

<p>
This project focuses on implementing <b>real-world cybersecurity practices</b> to enhance authentication and password management systems.
</p>

<hr/>

<h3>🔐 Password Security</h3>
<p>
Strong passwords are generated using a mix of characters to ensure
<b>high entropy</b> and resistance against brute-force and dictionary attacks.
</p>

<ul>
  <li>🔤 Uppercase and lowercase letters</li>
  <li>🔢 Numbers</li>
  <li>🔣 Special characters</li>
</ul>

<hr/>

<h3>🔍 Breach Detection</h3>
<p>
Passwords are checked against known data breaches using the
<b>Have I Been Pwned API</b> to prevent the use of compromised credentials.
</p>

<ul>
  <li>🌐 مقارنة مع قواعد بيانات الاختراقات</li>
  <li>🔐 حماية المستخدم من كلمات المرور المسربة</li>
</ul>

<hr/>

<h3>📱 Two-Factor Authentication (2FA)</h3>
<p>
The system implements <b>Time-based One-Time Password (TOTP)</b> for enhanced security:
</p>

<ul>
  <li>🔑 A secret key is generated</li>
  <li>🧾 A QR code is created</li>
  <li>📱 The user scans it using an authenticator app</li>
  <li>🔢 A 6-digit code is generated every 30 seconds</li>
</ul>

<hr/>

<h3>⚡ Swagger Integration</h3>
<p>
All API endpoints are fully testable via <b>Swagger UI</b>, providing an interactive interface for:
</p>

<ul>
  <li>🔍 Exploring endpoints</li>
  <li>⚡ Testing requests in real-time</li>
  <li>📊 Viewing responses بسهولة</li>
</ul>

</div>

---

 
## 🚀 Getting Started

### ▶️ Run the Project

Start the backend server:

```bash
uvicorn security_module:app --reload
🚀 Server running at: http://127.0.0.1:8000
<p align="center">
  <img src="./image/server-running.png" width="800"/>
  <br/>
  <em>FastAPI server running successfully using Uvicorn</em>
</p>

<h3>🔹6.1 Check Password Breach  </h3>

<div style="border:1px solid #e1e4e8; padding:15px; border-radius:10px;">

<pre><code>POST /check-breach</code></pre>

<p>
📤 يقوم هذا الـ endpoint بالتحقق مما إذا كانت كلمة المرور قد تم تسريبها سابقاً في قواعد بيانات الاختراقات.
</p>

<p>
🔍 يعتمد على خدمة:
<b>Have I Been Pwned API</b>
للتحقق من كلمات المرور المسربة بشكل آمن.
</p>

<h4>📥 Request</h4>
<pre><code>{
  "password": "your_password_here"
}</code></pre>

<h4>📤 Example Response</h4>

<pre><code>{
  "breached": true,
  "score": 3,
  "strength": "Medium",
  "percentage": "60%",
  "checks": ["length", "lowercase", "numbers"]
}</code></pre>

<ul>
  <li>🚨 <b>breached</b> → هل كلمة المرور تم تسريبها أم لا</li>
  <li>📊 <b>score</b> → تقييم قوة كلمة المرور</li>
  <li>🛡️ <b>strength</b> → مستوى الأمان (Weak / Medium / Strong)</li>
  <li>📈 <b>percentage</b> → نسبة قوة كلمة المرور</li>
  <li>🔎 <b>checks</b> → المعايير التي تم التحقق منها</li>
</ul>

<h4>🔸 طريقة العمل:</h4>

<ul>
  <li>🔑 يتم أخذ كلمة المرور من المستخدم</li>
  <li>🔐 يتم تشفيرها (SHA-1) قبل الإرسال</li>
  <li>🌐 يتم إرسال جزء من الـ hash إلى API (لحماية الخصوصية)</li>
  <li>📊 يتم مقارنة النتائج مع قاعدة بيانات الاختراقات</li>
  <li>✔️ يتم إرجاع النتيجة مع تقييم الأمان</li>
</ul>

<p align="center">
  <img src="./image/check-password-endpoint.png" width="800" style="border:1px solid #ddd; border-radius:12px;" />
  <br/>
  <em>اختبار endpoint عبر Swagger UI</em>
</p>

</div>




<h3>🔹 6.2  Generate Password  </h3>

<div style="border:1px solid #e1e4e8; padding:15px; border-radius:10px;">

<pre><code>GET /generate-password?length=12</code></pre>

<p>
📤 يقوم هذا الـ endpoint بتوليد كلمة مرور قوية وآمنة بناءً على الطول المحدد.
</p>

<p>
⚙️ يتم إنشاء كلمة المرور باستخدام خوارزمية عشوائية تضمن تنوع الأحرف لتعزيز الأمان.
</p>

<ul>
  <li>🔤 <b>حروف كبيرة وصغيرة</b> (A-Z, a-z)</li>
  <li>🔢 <b>أرقام</b> (0-9)</li>
  <li>🔣 <b>رموز خاصة</b> (!@#$%^&*)</li>
</ul>

<h4>📥 Example Request</h4>
<pre><code>/generate-password?length=12</code></pre>

<h4>📤 Example Response</h4>
<pre><code>{
  "password": "A9#kL2@pQ1$x"
}</code></pre>

<h4>🔸 ملاحظات:</h4>
<ul>
  <li>📏 يمكن التحكم في طول كلمة المرور عبر <b>length</b></li>
  <li>🛡️ كلما زاد الطول زادت قوة الحماية</li>
  <li>⚡ يتم التوليد بشكل عشوائي في كل طلب</li>
</ul>

<p align="center">
  <img src="./image/generate-password.png" width="800" style="border:1px solid #ddd; border-radius:12px;" />
  <br/>
  <em>توليد كلمة مرور باستخدام Swagger UI</em>
</p>

</div>
<h3>🔹 6.3 Generate Passphrase  </h3>

<div style="border:1px solid #e1e4e8; padding:15px; border-radius:10px;">

<pre><code>GET /generate-passphrase</code></pre>

<p>
📤 يقوم هذا الـ endpoint بتوليد Passphrase آمنة وسهلة التذكر باستخدام قائمة كلمات.
</p>

<p>
⚙️ يعتمد على ملف:
<b>wordlist.txt</b> لاختيار كلمات عشوائية وتكوين عبارة قوية.
</p>

<ul>
  <li>🧠 <b>كلمات مفهومة وسهلة الحفظ</b></li>
  <li>🔐 <b>مستوى أمان عالي</b></li>
  <li>📚 <b>مبنية على قائمة كلمات (wordlist)</b></li>
</ul>

<h4>📤 Example Response</h4>

<pre><code>{
  "passphrase": "click shield voice iron network process safe"
}</code></pre>

<h4>🔸 ملاحظات:</h4>
<ul>
  <li>📖 يتم اختيار الكلمات بشكل عشوائي من <b>wordlist.txt</b></li>
  <li>🛡️ طول العبارة يزيد من مستوى الأمان</li>
  <li>💡 أسهل في التذكر مقارنة بكلمات المرور التقليدية</li>
</ul>

<p align="center">
 <img src="./images/generate-passphrase.png" width="800" style="border:1px solid #ddd; border-radius:12px;" />
  <br/>
  
  <em>توليد Passphrase باستخدام Swagger UI</em>
</p>

</div>


<h3>🔹6.4 check-breach-password </h3>

<div style="border:1px solid #e1e4e8; padding:15px; border-radius:10px;">

<pre><code>POST /check-breach</code></pre>

<p>
📤 يقوم هذا الـ endpoint بالتحقق مما إذا كانت كلمة المرور قد تم تسريبها سابقاً ضمن قواعد بيانات الاختراقات.
</p>

<p>
🔍 يعتمد على خدمة:
<b>Have I Been Pwned</b> API لفحص كلمات المرور المسربة بشكل آمن.
</p>

<h4>📥 Example Request</h4>
<pre><code>{
  "password": "your_password_here"
}</code></pre>

<h4>📤 Example Response</h4>
<pre><code>{
  "breached": true,
  "message": "This password has appeared in data breaches"
}</code></pre>

<h4>🔸 ملاحظات:</h4>
<ul>
  <li>🔐 يتم تشفير كلمة المرور قبل الإرسال لضمان الخصوصية</li>
  <li>🌐 يتم مقارنة البيانات مع قواعد بيانات الاختراقات العالمية</li>
  <li>⚠️ في حال تم العثور عليها، يُنصح بتغيير كلمة المرور فوراً</li>
</ul>

<p align="center">
  <img src="./image/check-breach-password-endpoint.png" width="800" style="border:1px solid #ddd; border-radius:12px;" />
  <br/>
  <em>التحقق من تسريب كلمة المرور عبر Swagger UI</em>
</p>

</div>
<h3>🔹  6.5   Generate 2FA    + QR Code</h3>


<div style="border:1px solid #e1e4e8; padding:15px; border-radius:10px;">

<pre><code>GET /generate-2fa</code></pre>

<p>
📤 يقوم هذا الـ endpoint بإنشاء بيانات المصادقة الثنائية (2FA) للمستخدم.
</p>

<p>
⚙️ تم التطبيق باستخدام تقنية:
<b>Time-based One-Time Password (TOTP)</b>
وهي آلية تعتمد على الزمن لتوليد أكواد تحقق مؤقتة تتغير كل 30 ثانية.
</p>

<ul>
  <li>🔐 <b>secret</b> → المفتاح السري</li>
  <li>⏱️ <b>current_code</b> → كود مؤقت (TOTP)</li>
  <li>🧾 <b>QR Code (Base64)</b> → صورة QR للإعداد السريع</li>
  <li>🔗 <b>URI</b> → رابط التهيئة للتطبيقات (Google Authenticator, etc)</li>
</ul>

<h4>📤 Example Response</h4>

<pre><code>{
  "secret": "BASE32SECRET",
  "current_code": "123456",
  "qr_code": "data:image/png;base64,...",
  "uri": "otpauth://totp/..."
}</code></pre>

<p align="center">
  <img src="./image/generate-2fa.png" width="800" style="border:1px solid #ddd; border-radius:12px;" />
  <br/>
  <em>توليد 2FA و QR Code عبر Swagger UI</em>
</p>

</div>
<h3>🔹  6.6   Get QR Code Image </h3>

<div style="border:1px solid #e1e4e8; padding:15px; border-radius:10px;">

<pre><code>GET /qr-image</code></pre>

<p>
✔️ يعرض QR Code كصورة مباشرة.
</p>

<h4>🔸 طريقة العمل:</h4>

<ul>
  <li>🔐 يتم إنشاء <b>secret</b></li>
  <li>🧾 يتم توليد QR Code</li>
  <li>📱 يقوم المستخدم بمسح QR باستخدام تطبيق مثل:</li>
  <ul>
   <li>📱 Google Authenticator</li>
  </ul>
  <li>🔢 يظهر كود مكون من 6 أرقام</li>
  <li>⏱️ الكود يتغير كل 30 ثانية</li>
</ul>

<p align="center">
  <img src="./image/qr-code.png" width="400" style="border:1px solid #ddd; border-radius:12px;" />
  <br/>
  <em>عرض QR Code عبر Swagger UI</em>
</p>

</div>
## 🧪 Testing via Swagger

You can test all API endpoints using Swagger UI:

http://127.0.0.1:8000/docs

### خطوات الاختبار:
1. اختر الـ endpoint المطلوب  
2. اضغط على **Try it out**  
3. أدخل البيانات المطلوبة  
4. اضغط على **Execute**  

✔️ ستظهر النتيجة مباشرة
<h2>🧱 Architecture</h2>

<div style="border:1px solid #e1e4e8; padding:20px; border-radius:10px; text-align:center;">

<pre style="font-size:14px; line-height:1.6;">
User
  ↓
Swagger UI
  ↓
FastAPI Backend
  ↓
External API (Have I Been Pwned)
  ↓
2FA System (pyotp)
  ↓
QR Code
</pre>

<p>
يمثل هذا المخطط تدفق البيانات داخل النظام، بدءًا من المستخدم وصولاً إلى خدمات الأمان مثل
<b>2FA</b> والتحقق من التسريبات.
</p>

</div>
<h2>🔒 Security Notes</h2>

<div style="border:1px solid #e1e4e8; padding:20px; border-radius:10px;">

<ul>
  <li>🔐 <b>Passwords are not stored in plain text</b><br/>
  يتم التعامل مع كلمات المرور بشكل آمن دون تخزينها كنص عادي.</li>

  <li>🧬 <b>SHA-1 hashing is used for secure API queries</b><br/>
  يتم استخدام خوارزمية SHA-1 عند التواصل مع API الخارجي لضمان الخصوصية.</li>

  <li>📱 <b>Two-Factor Authentication (2FA)</b><br/>
  يضيف طبقة حماية إضافية عبر استخدام رموز مؤقتة (TOTP).</li>

  <li>🌐 <b>External API validation</b><br/>
  يتم التحقق من كلمات المرور باستخدام قواعد بيانات حقيقية للتسريبات عبر
  <b>Have I Been Pwned</b>.</li>
</ul>

<p>
✔️ هذه الممارسات تساعد في بناء نظام آمن يحاكي التطبيقات الواقعية.
</p>

</div>
<h2>📁 Project Structure</h2>

<div style="border:1px solid #e1e4e8; padding:20px; border-radius:10px;">

<pre style="font-size:14px; line-height:1.6;">
project/
│
├── README.md
├── security_module.py
├── wordlist.txt
│
└── image/
    ├── check- breach-password-endpoint
    ├── check-password-endpoint.png
    ├── generate-2fa.png
    ├── generate-passphrase.png
    ├── generate-password.png
    ├── qr-code.png
    └──  server-running.png
</pre>

<h3>📌 Description</h3>

<ul>
  <li>📄 <b>README.md</b> → يحتوي على شرح المشروع وطريقة الاستخدام</li>
  <li>⚙️ <b>security_module.py</b> → الكود الرئيسي للـ API باستخدام FastAPI</li>
  <li>📚 <b>wordlist.txt</b> → قائمة كلمات تُستخدم لتوليد Passphrase</li>
  <li>🖼️ <b>images/</b> → يحتوي على صور توضيحية لواجهات Swagger ونتائج الاختبار</li>
</ul>

</div>

<h2>🏁 Conclusion</h2>

<div style="border:1px solid #e1e4e8; padding:20px; border-radius:10px;">

<p>
This project demonstrates the practical implementation of <b>modern cybersecurity techniques</b>,
including password protection, breach detection, and multi-factor authentication.
</p>

<p>
It provides a <b>solid foundation</b> for building secure systems and helps in understanding
real-world security practices used in modern applications.
</p>

<ul>
  <li>🔐 تعزيز أمان كلمات المرور</li>
  <li>🔍 الكشف عن كلمات المرور المسربة</li>
  <li>📱 تطبيق المصادقة الثنائية (2FA)</li>
  <li>⚡ تجربة تفاعلية باستخدام Swagger UI</li>
</ul>

<p>
🚀 يمكن تطوير هذا المشروع مستقبلاً بإضافة ميزات متقدمة مثل إدارة المستخدمين
أو أنظمة تسجيل الدخول الكاملة.
</p>

</div>
<h2>👨‍💻 Authors</h2>

<div style="border:1px solid #e1e4e8; padding:20px; border-radius:10px;">

<ul>
  <li>
    👩‍💻 <b>صدوقة كنزة</b><br/>
    🔗 <a href="https://github.com/kjlj0685-debug">GitHub Profile</a><br/>
    🎓 طالبة - مطورة المشروع
  </li>

  <li>
    👩‍💻 <b>سعدية عوادي</b><br/>
    🎓 طالبة - مساهمة في تطوير المشروع
  </li>
</ul>

<p>
📁 <b>Project Repository:</b><br/>
<a href="https://github.com/kjlj0685-debug/tpsecur.git">
https://github.com/kjlj0685-debug/tpsecur.git
</a>
</p>

<p>
🤝 تم تطوير هذا المشروع ضمن عمل جماعي لتطبيق مفاهيم الأمن السيبراني بشكل عملي.
</p>

</div>