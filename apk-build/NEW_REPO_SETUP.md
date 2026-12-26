# MISKAT WIRE Version 4.1 (V4.1) — নতুন GitHub Repository ও APK Build গাইড

## ১. AI Studio-তে অ্যাপ Publish করুন (সবচেয়ে জরুরি)
1. AI Studio-র উপরের ডানদিকের **Publish** বাটনে ক্লিক করে নতুন V4.1 ভার্সনটি লাইভ করুন।
2. লাইভ সার্ভার URL: `https://mishkat-bd-8900.ai.studio`
3. Publish না করলে নতুন APK-ও পুরোনো সার্ভারের Last Seen লজিক ব্যবহার করবে।

## ২. (ঐচ্ছিক কিন্তু সুপারিশকৃত) Free TURN Server সেটআপ
বাংলাদেশের 4G/5G নেটওয়ার্কের মধ্যে নির্ভরযোগ্য Voice/Video কলের জন্য AI Studio Secrets-এ সেট করতে পারেন:
- `METERED_TURN_DOMAIN` ও `METERED_TURN_API_KEY`
অথবা:
- `TURN_URLS`, `TURN_USERNAME`, `TURN_CREDENTIAL`

## ৩. নতুন GitHub Repository তৈরি ও কোড পুশ
1. GitHub-এ সম্পূর্ণ নতুন একটি Repository খুলুন (যেমন: `miskat-wire-v4-1`)।
2. AI Studio থেকে এই প্রজেক্টের সব ফাইল নতুন Repository-তে Sync/Push করুন।
3. **গুরুত্বপূর্ণ:** AI Studio sync অনেক সময় `.github/workflows/` ফোল্ডার বাদ দেয়। তাই GitHub-এ ম্যানুয়ালি:
   - নতুন ফাইল তৈরি করুন: `.github/workflows/build-apk.yml`
   - `apk-build/build-android-apk.yml` ফাইলের সম্পূর্ণ কনটেন্ট কপি করে পেস্ট করুন এবং **Commit** করুন।

## ৪. (ঐচ্ছিক) Background Push Notification (FCM)
GitHub Repo → **Settings → Secrets and variables → Actions → New repository secret**:
- Name: `GOOGLE_SERVICES_JSON`
- Value: `com.miskatwire.chat`-এর `google-services.json` ফাইলের সম্পূর্ণ JSON।

## ৫. MISKAT WIRE v4.1 APK Build ও Download
1. GitHub Repo → **Actions** ট্যাব → **Build MISKAT WIRE APK v4.1** নির্বাচন করুন।
2. **Run workflow** ক্লিক করুন (URL: `https://mishkat-bd-8900.ai.studio`)।
3. Build সফল হলে **Artifacts** থেকে **`MISKAT-WIRE-v4.1-APK`** ডাউনলোড করে unzip করুন।
4. ভেতরে পাবেন: **`MISKAT-WIRE-v4.1.apk`** (`versionName: 4.1`, `versionCode: 411+`)।

## ৬. ২টি ফোনে V4.1 Last Seen ও মূল ফিচার টেস্ট চেকলিস্ট
1. **ফোন B** অ্যাপ থেকে বের হয়ে অফলাইন হোক (তাঁর আসল Offline সময় নোট করুন)।
2. কিছুক্ষণ পর **ফোন A** অ্যাপে প্রবেশ করুন, রিফ্রেশ করুন, ফোন B-এর প্রোফাইল ও চ্যাট ওপেন করুন → ফোন B-এর Last Seen **একদম পরিবর্তন হবে না**; আগের আসল সময়ই দেখাবে।
3. ফোন B আবার অ্যাপে প্রবেশ করলে → **Online** দেখাবে; বের হওয়ার ঠিক পরেই **নতুন আসল সময়** Last Seen দেখাবে।
4. চ্যাট, রিয়্যাকশন, ভয়েস/ভিডিও কল, নোটিফিকেশন **End Call** এবং ব্যাক বাটন আগের মতোই কাজ করছে কিনা যাচাই করুন।
