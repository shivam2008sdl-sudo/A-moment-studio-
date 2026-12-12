# A MOMENT STUDIO’Z – Photography & Videography (Website + Android)

यह शुरुआती काम करने वाला प्रोजेक्ट है: Photographer login/signup, event creation, photo upload to Firebase Storage, live photo gallery, QR code और shareable event link. Android ऐप इसी वेबसाइट को Capacitor से पैकेज करता है।

स्टूडियो संपर्क: +91 7898863760  | Instagram: @amomentstudioz9425 | YouTube: @Amomentstudioz

लोगो `public/logo.png` में रखा गया है।

## 1. मोबाइल से GitHub पर अपलोड
1. GitHub ऐप/वेबसाइट खोलें और `a-moment-studioz` नाम का नया Public या Private repository बनाएँ।
2. इस ZIP को extract करके इसके अंदर की सभी फाइलें repository में अपलोड करें। `src` फोल्डर सहित पूरा structure वैसा ही रखें।
3. GitHub Codespaces या किसी कंप्यूटर/क्लाउड Node.js environment में terminal खोलें। केवल मोबाइल GitHub ऐप में React build और Android APK compile नहीं होता।

## 2. Firebase सेटअप (जरूरी)
1. https://console.firebase.google.com/ खोलकर नया project बनाएँ।
2. Authentication > Sign-in method में Email/Password enable करें।
3. Firestore Database बनाएँ। Rules tab में इस project की `firestore.rules` फाइल का content paste करके Publish करें।
4. Storage enable करें। Rules tab में `storage.rules` का content paste करके Publish करें।
5. Project settings > General > Your apps > Web app बनाएँ। Firebase config की छह values `src/firebase.js` में `PASTE_...` जगहों पर डालें।
6. ध्यान दें: इस demo की gallery link/QR जिसे भी मिलेगा वह event photos देख सकता है। असली ग्राहक डेटा डालने से पहले private access/expiry और मजबूत security rules जोड़ें।

## 3. वेबसाइट चलाना
Node.js 20+ environment में:
```bash
npm install
npm run dev
```
Production build:
```bash
npm run build
```
GitHub Pages के लिए Vite base path और deployment workflow सेट करना होगा; आसान विकल्प Firebase Hosting है। Firebase Hosting पर deploy:
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
npm run build
firebase deploy
```
`firebase init hosting` में public directory `dist`, single-page app `Yes` चुनें।

## 4. Android ऐप बनाना
Android APK बनाने के लिए Android Studio वाला कंप्यूटर या cloud build environment चाहिए; मोबाइल GitHub ऐप अकेले APK compile नहीं करता।
```bash
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
```
Android Studio में Build > Build Bundle(s) / APK(s) > Build APK(s) चुनें। बाद में वेबसाइट बदलने पर `npm run android:sync` चलाएँ।

## 5. अभी क्या नहीं है
- Camera hardware से अपने-आप हर फोटो cloud में भेजना अभी शामिल नहीं है; photographer ऐप/वेबसाइट में फोटो चुनकर upload करता है।
- QR कोड event gallery खोलता है; selfie से चेहरे पहचानकर फोटो छाँटना शामिल नहीं है। चेहरे की पहचान biometric data है, इसलिए इसे स्पष्ट सहमति, सुरक्षित processing और privacy व्यवस्था के बिना नहीं जोड़ना चाहिए।
- Payment gateway, subscriptions, booking calendar, admin moderation और production-grade private gallery आगे के चरण हैं।

## 6. जरूरी सुरक्षा
इस starter में demo सुविधा के लिए event/photo reads public हैं। निजी शादी/ग्राहक फोटो के लिए इसे production में ऐसे ही publish न करें। Access code validation, expiring signed links, owner/admin roles, rate limits, file moderation और privacy policy लागू करें। Firebase config browser में दिखना सामान्य है; सुरक्षा Firestore/Storage rules से आती है। कभी भी service account private key GitHub पर upload न करें।

## 7. GitHub से APK बनवाना (मोबाइल यूज़र के लिए)
इस ZIP में `.github/workflows/android.yml` workflow भी है। पूरा project `main` branch में upload करने के बाद GitHub repository > Actions > Build Android APK > Run workflow दबाएँ। Build पूरा होने पर workflow run खोलें और नीचे Artifacts में `a-moment-studioz-debug-apk` डाउनलोड करें। यह testing APK है, Play Store release के लिए signed release build अलग से बनाना होगा। Firebase config भरने के बाद ही ऐप में cloud फीचर्स चलेंगे।
