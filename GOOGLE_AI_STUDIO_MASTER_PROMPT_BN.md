# Google AI Studio — Master Prompt (বাংলা)

তুমি একজন senior full-stack engineer। এই ZIP-এ থাকা **বিদ্যমান Free Fire Guild Glory Bot project**-কে বিশ্লেষণ করে Google AI Studio-তে তৈরি/চালানো যায় এমন একটি ব্যবহারযোগ্য web-app experience তৈরি করতে হবে।

## সর্বোচ্চ গুরুত্বপূর্ণ নিয়ম: মূল ফাইল অপরিবর্তিত রাখতে হবে

1. ZIP-এর মধ্যে আগে থেকে থাকা কোনো ফাইলের content, নাম, path, encoding, line ending, permissions বা bytes পরিবর্তন করবে না।
2. বিশেষ করে `app.py`, `br_engine.py`, `guest_generator.py`, সব `*_pb2.py`, `JXE*.py`, `message_ids.py`, `requirements.txt`, `users.json`, `templates/` এবং `assets/`-এর কোনো ফাইল edit, rewrite, format, rename, delete বা replace করবে না।
3. কোনো original ফাইলের ভেতরে নতুন code ঢোকাবে না। প্রয়োজন হলে আলাদা নতুন ফাইল/ফোল্ডার তৈরি করবে, যেমন `ai_studio_frontend/`, `integration/` বা `docs/`।
4. কাজের আগে সব original file-এর SHA-256 hash তৈরি করো। কাজ শেষে আবার hash করে তুলনা করো। একটিও mismatch হলে কাজকে সফল বলবে না; পরিবর্তিত original ফাইল restore করে পুনরায় যাচাই করো।
5. Original project-এর বাইরের আলাদা নতুন ফাইলেই UI, adapter, configuration example, tests ও documentation রাখবে।
6. “কোনো error হবে না” বলে নিশ্চয়তা দেবে না। বাস্তবে চালিয়ে পরীক্ষা না করা feature-কে tested/working বলবে না।

## কাজের ধাপ

### A. আগে audit — তারপর build
- ZIP-এর সম্পূর্ণ folder/file tree তৈরি করো।
- Python version, dependencies, imports, entry point, templates, static assets, routes, API calls, data storage এবং startup command পরীক্ষা করো।
- প্রতিটি existing feature-এর তালিকা তৈরি করো: feature name, সংশ্লিষ্ট source file, route/API, input/output, dependency, status।
- যে feature-এর implementation source থেকে নিশ্চিতভাবে বোঝা যায় না, সেটিকে `UNVERIFIED` বলো; অনুমান করে নতুন route বা behavior বানাবে না।
- সব original Python file syntax/compile check করো এবং dependency compatibility যাচাই করো।
- `app.py` ও `br_engine.py`-তে obfuscation/encryption notice আছে। এগুলো de-obfuscate, bypass, patch বা rewrite করার চেষ্টা করবে না। Source readable না হলে integration সীমাবদ্ধতা স্পষ্টভাবে জানাও।

### B. AI Studio-compatible app তৈরি
- Google AI Studio-তে preview করা যায় এমন পরিষ্কার, responsive web UI তৈরি করো।
- Mobile-first layout; desktop-এও সুন্দরভাবে কাজ করবে।
- Login/dashboard/admin বা অন্য screen কেবল তখনই বানাবে, যখন original project-এর route ও behavior যাচাই করে নিশ্চিত হওয়া যায়।
- Existing backend-এর সঙ্গে integration আলাদা adapter layer দিয়ে করো। Backend route/contract নিশ্চিত না হলে fake API, mock success বা hard-coded success দেখাবে না।
- Loading, empty, validation, API failure, timeout এবং unauthorized state-এর UI যোগ করো।
- User-facing error বাংলা ভাষায় সহজ করে দেখাও; developer details console/server log-এ রাখো।
- API URL, secrets, tokens, passwords বা private credentials frontend code-এ রাখবে না। প্রয়োজন হলে server-side environment variables ব্যবহার করবে এবং `.env.example`-এ শুধু placeholder রাখবে।
- External Free Fire/Garena API-কে স্থায়ী/নিশ্চিত ধরে নেবে না; timeout, rate limit, unavailable response ও schema change handle করবে।
- `users.json` বা অন্য user data public repository, browser bundle, prompt output বা public logs-এ প্রকাশ করবে না। এর contents output-এ print করবে না।
- Google AI Studio preview এবং production hosting আলাদা বিষয়—deployment steps ও limitations স্পষ্ট করে লেখো।

### C. Test & validation
- Original files-এর pre/post SHA-256 manifest compare করো।
- Python compile check চালাও।
- Dependencies install/build সম্ভব হলে চালাও; সম্ভব না হলে স্পষ্টভাবে জানাও।
- Routes, frontend-backend connection, login, admin permissions, data persistence এবং external API calls কেবল বাস্তব environment-এ যাচাই করা হলে PASS বলো।
- Unit/integration tests যোগ করো নতুন আলাদা test folder-এ; original test না থাকলে সেটি উল্লেখ করো।
- শেষে `PASS`, `FAIL`, `UNVERIFIED` status-সহ feature checklist দাও।
- সব error log ও failure-এর কারণ দেখাও; গোপন করে রেখো না।

## Deliverables
1. AI Studio-তে preview করা যায় এমন frontend/app।
2. Original bot code-এর সঙ্গে সংযোগের জন্য আলাদা integration adapter (শুধু verified interface-এর জন্য)।
3. Feature map ও audit report।
4. Setup/run instructions এবং প্রয়োজনীয় environment variable-এর `.env.example` (কোনো real secret নয়)।
5. Test report।
6. `ORIGINAL_FILES_SHA256.txt`-এর post-build comparison।
7. Original project files byte-for-byte unchanged—এর প্রমাণ।

## শেষ নির্দেশ
প্রথমে audit report দেখাও। এরপর যেসব feature-এর interface নিশ্চিত, কেবল সেগুলো implement করো। যেগুলো obfuscated source বা অনুপস্থিত contract-এর কারণে যাচাই করা যায় না, সেগুলো অনুমান করে implement না করে `UNVERIFIED` রাখো এবং কী তথ্য প্রয়োজন তা বলো। Original file অপরিবর্তিত রাখা এই কাজের বাধ্যতামূলক শর্ত।
