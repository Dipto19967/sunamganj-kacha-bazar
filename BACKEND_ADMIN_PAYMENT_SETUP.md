# Backend ও Admin চালানোর নির্দেশনা

## সতর্কতা
এটি deployment-ready audited system নয়; এটি development starter। বাস্তব গ্রাহকের ব্যক্তিগত তথ্য নেওয়ার আগে HTTPS, database backup, rate limiting, stricter admin access control, privacy policy, order retention policy এবং security review যোগ করুন।

## API চালু করা
1. Node.js 20+ ইনস্টল করুন।
2. `backend` ফোল্ডারে যান।
3. `npm install`
4. `.env.example` কপি করে `.env` করুন।
5. `JWT_SECRET`-এ ৩২ অক্ষরের বেশি random secret দিন এবং `ADMIN_SETUP_KEY`-এ আলাদা গোপন key দিন।
6. `npm start`

## প্রথম অ্যাডমিন তৈরি
POST `http://localhost:8080/api/admin/setup` JSON:
```json
{
  "username": "shopadmin",
  "password": "একটি-শক্তিশালী-১২-অক্ষরের-পাসওয়ার্ড",
  "setupKey": "আপনার-ADMIN_SETUP_KEY"
}
```
একবার অ্যাডমিন তৈরি হলে setup endpoint বন্ধ হয়ে যায়।

## অ্যাডমিন প্যানেল
`admin/index.html` ব্রাউজারে খুলুন। API URL দিন (লোকাল হলে `http://localhost:8080`) এবং লগইন করুন। ওয়েব সার্ভারে প্রকাশ করলে HTTPS ব্যবহার করুন।

## ব্যবসার সেটিংস
- প্রাথমিক ডেলিভারি জোনটি placeholder: `সুনামগঞ্জ শহর - চার্জ নির্ধারণ বাকি`, ৳৩০।
- অ্যাডমিন প্যানেল থেকে বাস্তব এলাকার নাম ও চার্জ যোগ করুন। placeholder জোনের চার্জ বাস্তবের আগে পরিবর্তন করুন।
- পণ্যের দামগুলো নমুনা; দোকানের প্রকৃত দাম দিয়ে আপডেট করুন।
- ৳৫০০ বা তার বেশি পণ্যমূল্যে delivery fee শূন্য হয়।

## Payment gateway
bKash/Nagad merchant account এবং অনুমোদিত API credentials না থাকায় এই project কোনো বাস্তব টাকা গ্রহণ করে না। API-তে bKash/Nagad অর্ডার pending হিসেবে সংরক্ষিত হয়; এটিকে paid দেখায় না। Merchant onboarding, gateway agreement, server-side payment creation/verification, callback validation, refund এবং reconciliation যোগ না করা পর্যন্ত অনলাইন payment চালু করবেন না। Secret কখনো Android app বা browser admin code-এ রাখবেন না।

## Flutter app
বর্তমান `lib/main.dart` হলো UI prototype; API-এর সঙ্গে এখনো যুক্ত নয়। Flutter SDK দিয়ে `flutter pub get` ও `flutter run` চালিয়ে পরীক্ষা করুন। পরে API client, zone picker, real order submission, login, push notification, privacy/terms এবং error handling সংযুক্ত করতে হবে।

## Build
Flutter SDK ও Android SDK-সহ কম্পিউটারে:
- `flutter build apk --release`
- `flutter build appbundle --release`

এই runtime-এ Flutter SDK ইনস্টল নেই, তাই এখান থেকে APK compile বা Android device test করা যায়নি।
