# Google AI Studio handoff package

এই প্যাকেজে মূল ZIP-এর সব ফাইল byte-for-byte অপরিবর্তিত রাখা হয়েছে। শুধু তিনটি সহায়ক ডকুমেন্ট যোগ করা হয়েছে:
- `GOOGLE_AI_STUDIO_MASTER_PROMPT_BN.md` — Google AI Studio-তে ZIP দেওয়ার পর এই prompt-টি paste করুন।
- `AI_STUDIO_README_BN.md` — ব্যবহার নির্দেশিকা।
- `ORIGINAL_FILES_SHA256.txt` — মূল ফাইলগুলোর SHA-256 checksum।

## ব্যবহার
1. Google AI Studio খুলে Build/আপনার উপযোগী app creation workflow নির্বাচন করুন।
2. এই ZIP upload/attach করুন (যদি আপনার বর্তমান AI Studio interface ZIP attachment সমর্থন করে)।
3. `GOOGLE_AI_STUDIO_MASTER_PROMPT_BN.md`-এর সম্পূর্ণ prompt paste করুন।
4. AI-কে আগে audit report দিতে বলুন; তারপর আলাদা নতুন ফাইল/ফোল্ডারে app বানাতে বলুন।
5. Build শেষে checksum মিলিয়ে নিন।

## গুরুত্বপূর্ণ সীমাবদ্ধতা ও নিরাপত্তা
- এই ZIP-এর `app.py` ও `br_engine.py`-তে obfuscation/encryption notice রয়েছে। শুধু prompt দিয়ে সেগুলোর প্রকৃত runtime behavior নিশ্চিত করা যায় না।
- `users.json`-এ account-related data/password hashes থাকতে পারে। ZIP-টি public GitHub repository-তে দেবেন না। AI Studio-তে upload করার আগে নিশ্চিত হোন যে আপনি ওই data তৃতীয়-পক্ষের service-এ পাঠাতে অনুমোদিত। সম্ভব হলে আলাদা sanitized copy ব্যবহার করুন; তবে তাতে original archive বদলাবে।
- Google AI Studio generated code-এর correctness guarantee করে না। Build, backend connection, credentials, external API, database persistence এবং hosting আলাদাভাবে test করতে হবে।
- এই package কোনো existing bot feature repair বা live deployment test করে না; এটি AI Studio-কে নিরাপদে কাজ দেওয়ার handoff package।
