<div align="center">

<img src="screenshots/logo.png" width="110" alt="DWAS logo">

# DWAS: Digital Work Appointment System

**گاؤں سے شہر تک: From village to city**

**A voice-first Android app in Urdu and English that connects people with trusted skilled workers (electricians, plumbers, AC and tubewell mechanics and more) in cities, towns and villages of Pakistan.**

<p>
<picture><img alt="Hackathon" src="https://img.shields.io/badge/Capital%20Youth%20Expo%202026-Hackathon-155E75?style=flat-square" height="28"></picture>
<picture><img alt="Track 5" src="https://img.shields.io/badge/Track%205-Urdu%20%26%20Regional%20Tech-D97706?style=flat-square" height="28"></picture>
</p>

<p>
<picture><img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white"></picture>
<picture><img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"></picture>
<picture><img alt="Gemini" src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"></picture>
<picture><img alt="Firebase" src="https://img.shields.io/badge/Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black"></picture>
<picture><img alt="OpenStreetMap" src="https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white"></picture>
</p>

[🌐 Website](https://dwas-project.vercel.app)

![DWAS](screenshots/banner.png)

</div>

---

## 📌 The problem

In Pakistan, finding a good *mistri* still runs on word of mouth.

- Home-service apps work only in a few big cities. Towns and villages are left out.
- Most apps expect people to read English, which shuts out many customers and workers.
- There is no easy way to know who is good, and good workers can't prove their skill beyond their own street.

## 💡 Our solution

You **speak your problem** in Urdu, Roman Urdu or English. The AI understands it, nearby workers send **their own prices**, and you choose.

1. **Speak:** press the big mic and describe the problem. Typing works too.
2. **AI understands:** it finds the trade, the likely fault and the urgency, and gives a safety tip.
3. **Prices arrive:** like inDrive, nearby technicians each send their own price. The app never suggests one.
4. **Chat, finish, rate:** private chat with text, voice notes and photos. Phone numbers are never shown. The job ends with a code and a rating.

---

## 📱 Screenshots

| Choose language and role | Home | Home (Urdu) |
|:---:|:---:|:---:|
| <img src="screenshots/00-choose-role.png" width="230"> | <img src="screenshots/01-home.png" width="230"> | <img src="screenshots/02-home-urdu.png" width="230"> |

| AI result and best match | Prices from technicians | Private chat |
|:---:|:---:|:---:|
| <img src="screenshots/03-ai-result.png" width="230"> | <img src="screenshots/05-prices.png" width="230"> | <img src="screenshots/06-chat.png" width="230"> |

| Technician: new job | Technician: earnings and jobs | Technician profile (dark mode) |
|:---:|:---:|:---:|
| <img src="screenshots/07-technician-new-job.png" width="230"> | <img src="screenshots/08-technician-earnings.png" width="230"> | <img src="screenshots/09-technician-profile-dark.png" width="230"> |

> Screenshots use demo technicians and customers with made-up names and numbers.

---

## ✨ Features

**For customers**
- Voice input in Urdu and English, with answers that can be read aloud
- Full Urdu and English screens; the language is chosen on the first screen and can be changed anytime
- GPS location, address search and a map of nearby technicians
- Search radius that grows automatically (5 → 10 → 20 km in cities, 10 → 20 → 35 km in villages), or a range the customer picks
- Matching that puts **distance first**: distance 40%, skill 30%, reviews 20%, experience 10%, with the top one marked "Best for you"
- Send the job to one technician or to everyone nearby, then compare the prices
- Private chat with text, voice notes and photos
- Guest mode, dark mode and a profile photo

**For technicians**
- Every new job has two big buttons: **Decline** or **Send my price**
- Main skills, part-time skills and their own skills
- Describe their work by voice; the AI fills in the trade, skills and experience
- Earnings, jobs to do, finished jobs, ratings and reviews
- Optional CNIC and a certificate as a photo or PDF

**Accounts and safety**
- One account per phone number per role, protected by a password
- Passwords stored as salted SHA-256 hashes
- Without internet, the app still works with keyword search and technicians saved on the phone

---

## 🏗️ How it works

```
 Android app (Flutter)
   │  voice → text (Android speech recognition)
   │
   ├──► DWAS server on Vercel (Next.js)  /api/diagnose ──► Google Gemini API
   │        └ falls back to a built-in Urdu/English keyword engine
   │
   ├──► Firebase Cloud Firestore (REST): technicians, customers, jobs, offers, chat
   │
   └──► OpenStreetMap tiles + Nominatim address search, phone GPS
```

## 🧰 Tech stack

| Part | Technology |
|---|---|
| Mobile app | Flutter, Dart, Provider, flutter_map, geolocator, flutter_tts, Kotlin (voice recording, PDF preview) |
| AI server and website | Next.js, React, TypeScript, Tailwind CSS, Google Gemini API, zod |
| Database | Firebase Cloud Firestore (REST API) |
| Maps | OpenStreetMap tiles, Nominatim |
| Hosting and CI | Vercel, GitHub Actions (tests on every push) |

## 💰 Business model

- **Customers:** always free
- **Technicians:** first 10 jobs free, then 5% on completed jobs, and only 3% in villages
- **Pro plan:** Rs 999 per month, 0% fee and a Pro badge

We earn only when a technician earns.

---

## 👥 Team

- **Jamshaid Khan Niazi**, team lead: [@jamshaidkhanniazi5965-ship-it](https://github.com/jamshaidkhanniazi5965-ship-it)
- **Ali Husnain**
- **Wasif Ali Khan**

<sub>Built for the Capital Youth Expo 2026 Hackathon, Track 5: Urdu & Regional Tech. The source code is kept private; this repository shows the project.</sub>
