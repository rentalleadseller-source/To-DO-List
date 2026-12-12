# আমার আত্মশুদ্ধি — Android PWA

## চালু করার সহজ উপায়
1. ZIP ফাইলটি Extract করুন।
2. `index.html`, `manifest.json`, `sw.js` একই ফোল্ডারে রাখুন।
3. GitHub-এ একটি public repository তৈরি করে এই তিনটি ফাইল upload করুন।
4. Repository Settings → Pages → Deploy from branch → `main` / root নির্বাচন করুন।
5. তৈরি হওয়া HTTPS ওয়েব ঠিকানাটি Android Chrome-এ খুলুন।
6. Chrome menu → **Install app** বা **Add to Home screen** নির্বাচন করুন।

Cloudflare Pages-এও এই ফোল্ডার deploy করা যাবে।

## ফিচার
- বাংলা/ইংরেজি, Light/Dark theme
- ১০০ নম্বরের দৈনিক আত্মউন্নয়ন ট্র্যাকার
- পাঁচ ওয়াক্ত নামাজের আলাদা ট্র্যাকিং
- Quran/Hadith learning reminders (সংক্ষিপ্ত শিক্ষামূলক নোট)
- ব্যক্তিগত ডায়েরি
- আয়-ব্যয়ের হিসাব
- ৩০ দিনের রিপোর্ট
- JSON backup/restore
- Offline app shell (প্রথমবার অনলাইনে লোডের পর)

## গুরুত্বপূর্ণ সীমাবদ্ধতা
- ডেটা browser localStorage-এ থাকে; browser data clear করলে হারাতে পারে। নিয়মিত JSON backup নিন।
- এই প্রাথমিক সংস্করণের notification reminder অ্যাপ খোলা থাকলে কাজ করে। Android-এ অ্যাপ বন্ধ থাকলেও নির্ভরযোগ্য সময়মতো notification পাঠানোর জন্য পরবর্তী সংস্করণে native Android scheduling বা push infrastructure প্রয়োজন।
- নামাজের সময়সূচি স্বয়ংক্রিয়ভাবে গণনা করা হয় না; এই সংস্করণে ওয়াক্তভিত্তিক সম্পন্ন/অসম্পন্ন ট্র্যাকিং আছে।
- কোরআন/হাদিসের অংশগুলো সংক্ষিপ্ত শিক্ষামূলক স্মরণিকা; বিস্তারিত ব্যাখ্যার জন্য নির্ভরযোগ্য তাফসির ও হাদিসগ্রন্থ অনুসরণ করুন।
