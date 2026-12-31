# 🎮 Tic Tac Toe (Android & Windows PC)

<p align="center">
  <img src="assets/logo.png" alt="Tic Tac Toe Logo" width="140" />
</p>

**Tic Tac Toe** হলো একটি ক্ল্যাসিক, হালকা ও আধুনিক গেম যা **Android (APK)** এবং **Windows PC (EXE)**—দুই প্ল্যাটফর্মেই খেলা যায়। এই প্রজেক্টে **GitHub Actions (`.yml`)** এবং **Bash Script** যুক্ত করা আছে, যা স্বয়ংক্রিয়ভাবে `.apk`, `.exe` এবং `.rar` ফাইল তৈরি করে ট্যাগ, টাইটেল ও রিলিজ নোটসহ সরাসরি **GitHub Release**-এ পাবলিশ করে।

---

## 📱 অ্যাপের তথ্য (App Details)

| তথ্য | বিবরণ |
| --- | --- |
| **অ্যাপের নাম** | `Tic Tac Toe` |
| **Package Name** | `com.hdtttttik.play.bd` |
| **লোগো** | ক্ল্যাসিক `X` ও `O` গ্রিড লোগো (`assets/logo.png` এবং অ্যাপের ভেতরে) |
| **প্ল্যাটফর্ম** | Android (`.apk`), Windows PC (`.exe`), এবং কম্বাইন্ড আর্কাইভ (`.rar`) |
| **অটো বিল্ড সিস্টেম** | GitHub Actions (`build-release.yml`) + Bash Script |

### ✨ প্রধান ফিচারসমূহ
- **২ প্লেয়ার মোড (2 Players):** একই ফোনে বা পিসিতে বন্ধুর সাথে খেলুন।
- **স্মার্ট AI মোড:** `AI Easy` এবং `AI Hard` (Minimax অ্যালগরিদমভিত্তিক)।
- **স্কোরবোর্ড:** Player X, Player O এবং Draw-এর স্কোর স্বয়ংক্রিয়ভাবে হিসাব হয়।
- **ক্ল্যাসিক লোগো ও সাউন্ড ইফেক্ট:** অ্যাপের ভেতরে ক্ল্যাসিক লোগো, উইনিং লাইন অ্যানিমেশন এবং হালকা সাউন্ড ইফেক্ট রয়েছে।
- **অফলাইন সাপোর্ট:** কোনো ইন্টারনেট ছাড়াই খেলা যায়।

---

## ⚙️ GitHub Actions YAML সেটআপ গাইড

এই রিপোজিটরিতে `.github/workflows/build-release.yml` ফাইলটি আগে থেকেই সেটআপ করা আছে। ব্যবহার করতে নিচের ধাপগুলো অনুসরণ করুন:

### ১. GitHub-এ প্রজেক্ট আপলোড করুন
সব ফাইল আপনার নতুন GitHub Repository-তে (`main` ব্রাঞ্চে) আপলোড বা `git push` করুন।

### ২. Workflow Permissions চালু করুন (খুব গুরুত্বপূর্ণ)
GitHub Release-এ অটোমেটিক ফাইল আপলোডের জন্য এই পারমিশনটি চালু করতে হবে:
1. আপনার রিপোজিটরিতে **Settings** → **Actions** → **General** এ যান।
2. নিচে **Workflow permissions** সেকশনে গিয়ে **Read and write permissions** সিলেক্ট করুন।
3. **Save** বাটনে ক্লিক করুন।

### ৩. বিল্ড ও রিলিজ চালু করুন
নিচের যেকোনো একটি উপায়ে বিল্ড শুরু করতে পারেন:
- **স্বয়ংক্রিয় উপায় (`push`):** `main` ব্রাঞ্চে কোড পুশ করলেই বিল্ড চালু হবে এবং `package.json`-এর ভার্সন অনুযায়ী (যেমন `v1.0.0`) রিলিজ তৈরি হবে।
- **নতুন ট্যাগ দিয়ে:** `v1.1.0` এর মতো ট্যাগ পুশ করলে সেই ট্যাগে নতুন রিলিজ তৈরি হবে।
- **ম্যানুয়াল উপায় (`Run workflow`):** রিপোজিটরির **Actions** ট্যাবে গিয়ে **Build & Release Tic Tac Toe** সিলেক্ট করুন → **Run workflow** এ ক্লিক করে নিজের পছন্দমতো `version` এবং `release_note` দিন।

### ৪. রিলিজ থেকে কী কী পাবেন?
বিল্ড শেষ হলে আপনার রিপোজিটরির **Releases** পেজে স্বয়ংক্রিয়ভাবে নিচের ফাইলগুলো চলে আসবে:
- `TicTacToe-v<version>.apk` (Android ফোনের জন্য)
- `TicTacToe-v<version>.exe` (Windows PC-র জন্য পোর্টেবল অ্যাপ)
- `TicTacToe-v<version>.rar` (APK, EXE, লোগো ও README সহ সম্পূর্ণ আর্কাইভ)

### ৫. (ঐচ্ছিক) Signed Release APK-এর জন্য Secrets
কোনো Secrets ছাড়াই বিল্ড কাজ করবে (ইনস্টলযোগ্য Debug APK তৈরি হবে)। তবে আপনি যদি **Signed Release APK** চান, তাহলে **Settings → Secrets and variables → Actions** এ নিচের ৪টি Secret যোগ করুন:
- `KEYSTORE_BASE64` (আপনার `.jks` ফাইলের Base64 টেক্সট)
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`

---

## 📁 প্রজেক্ট স্ট্রাকচার

```text
.
├── .github/workflows/build-release.yml   # GitHub Actions YAML + Bash script
├── assets/logo.png                       # ক্ল্যাসিক Tic Tac Toe লোগো (1024x1024)
├── www/
│   ├── index.html                        # মূল গেম UI ও লজিক
│   └── logo.png                          # অ্যাপের ভেতরের লোগো
├── electron/
│   ├── main.js                           # Windows PC (.exe) এন্ট্রি পয়েন্ট
│   └── package.json                      # Electron Builder কনফিগারেশন
├── capacitor.config.json                 # Android প্যাকেজ কনফিগারেশন (com.hdtttttik.play.bd)
├── package.json                          # Capacitor ডিপেন্ডেন্সি
└── README.md                             # বাংলা ডকুমেন্টেশন
```

---

## 👨‍💻 ডেভেলপার যোগাযোগ (Developer Contact)

যেকোনো প্রশ্ন, মতামত বা আপডেটের জন্য যোগাযোগ করুন:
- **Instagram:** [@__its_talha__](https://instagram.com/__its_talha__)
- **Telegram Channel:** [https://t.me/Blast_of_Boom](https://t.me/Blast_of_Boom)
