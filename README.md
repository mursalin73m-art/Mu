# বাংলা কিবোর্ড (শব্দ Keyboard — Android 6+)

## GitHub থেকে সরাসরি ইনস্টলযোগ্য APK বানানো (ফোন দিয়েই)
1. জিপ ফাইলটি আনজিপ করুন।
2. GitHub-এ একটি নতুন **public** (বা private) repository বানান (`main` ব্রাঞ্চ)।
3. `BanglaKeyboard` ফোল্ডারের **ভেতরের সব ফাইল ও ফোল্ডার** repository-র root-এ আপলোড করুন:
   - `.github/workflows/build.yml` *(খুব জরুরি — লুকানো `.github` ফোল্ডারটি অবশ্যই থাকতে হবে)*
   - `app/`
   - `build.gradle`
   - `settings.gradle`
   - `gradle.properties`
   - `.gitignore`
   - `README.md`
4. আপলোড করার সাথে সাথেই (অথবা **Actions** → **Build APK** → **Run workflow**) বিল্ড শুরু হবে।
5. সবুজ `✓` এলে **Releases** পেজ থেকে সরাসরি **`BanglaKeyboard.apk`** ডাউনলোড করে ইনস্টল করুন (আনজিপ লাগবে না)।
   - বিকল্প: **Actions** রান পেজের নিচে **`bangla-keyboard-apk`** থেকেও ডাউনলোড করা যাবে।

## কম্পিউটারে APK বানানো
Android Studio দিয়ে `BanglaKeyboard` ফোল্ডার Open করুন → **Build → Build Bundle(s) / APK(s) → Build APK(s)**।

## ইনস্টলের পর
অ্যাপ খুলে **সেটআপ ও স্ট্যাটাস** কার্ডের:
1. **Enable keyboard**
2. **Choose default keyboard**
3. **Microphone permission** *(বাংলা / English / Banglish ভয়েস টাইপিংয়ের জন্য)*
একে একে চালু করুন।
