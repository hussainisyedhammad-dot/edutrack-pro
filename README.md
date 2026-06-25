# 🎓 EduTrack Pro — Teacher Management System

Pakistan ke teachers ke liye complete software jisme:

| Feature | Details |
|---------|---------|
| 👨‍🎓 Student Management | Add, delete, search, filter by class |
| 📋 Attendance System | Daily attendance, history, bulk mark |
| 📖 Lesson Planning | Manual + AI se automatic plan generation |
| 📊 Reports | Class-wise attendance, CSV export |
| 🔐 Login System | Email/password secure login |
| ☁️ Cloud Backup | Supabase mein permanent save |
| 🔄 Cross-device Sync | Kisi bhi computer/phone se access |
| 🤖 AI Integration | Claude AI se lesson plans |

---

## 🚀 30 Minute Mein Live Karo

---

### STEP 1 — Supabase Setup (FREE)

1. Jao → **https://supabase.com**
2. GitHub se sign up karo
3. **"New Project"** click karo
4. Fill karo:
   - Name: `edutrack-pro`
   - Password: koi bhi strong password
   - Region: **Southeast Asia (Singapore)**
5. **"Create project"** → 2 minute wait

---

### STEP 2 — Database Tables Banao

1. Supabase left sidebar → **"SQL Editor"**
2. `supabase-schema.sql` file kholo
3. Poora content **copy** karo
4. SQL Editor mein **paste** karo
5. **"RUN"** button dabao ✅

---

### STEP 3 — Keys Copy Karo

Supabase → **Project Settings** → **API**:

```
Project URL      →  NEXT_PUBLIC_SUPABASE_URL
anon public      →  NEXT_PUBLIC_SUPABASE_ANON_KEY
service_role     →  SUPABASE_SERVICE_KEY
```

---

### STEP 4 — Anthropic Key Lo (AI ke liye)

1. **https://console.anthropic.com**
2. API Keys → Create Key
3. Copy karo (`sk-ant-...`)

---

### STEP 5 — .env.local Banao

```bash
cp .env.example .env.local
```

`.env.local` mein apni keys paste karo.

---

### STEP 6 — Local Test Karo

```bash
npm install
npm run dev
```

Browser mein kholo: **http://localhost:3000**

Account banao → login karo → students add karo ✅

---

### STEP 7 — Vercel Par Deploy Karo

1. GitHub par push karo:
```bash
git init
git add .
git commit -m "EduTrack Pro"
git remote add origin https://github.com/USERNAME/edutrack-pro.git
git push -u origin main
```

2. **https://vercel.com** → GitHub se login → Import repo

3. **Environment Variables** add karo (4 variables):
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_KEY`
   - `ANTHROPIC_API_KEY`

4. **Deploy** dabao → Live URL mil jayega! 🎉

---

### STEP 8 — Authentication Enable Karo

Supabase → **Authentication** → **Providers** → **Email** → **Enable** ✅

---

## 📁 Project Structure

```
edutrack/
├── pages/
│   ├── index.js           ← Poora app (Dashboard, Students, Attendance, Lessons, Reports)
│   ├── _app.js
│   └── api/
│       ├── students.js    ← Students CRUD API
│       ├── attendance.js  ← Attendance API
│       ├── lessons.js     ← Lesson Plans API
│       └── ai-lesson.js   ← AI Lesson Generator
├── lib/
│   └── supabase.js        ← Database client
├── styles/
│   └── globals.css        ← Design theme
├── supabase-schema.sql    ← Database setup (Step 2 mein use karo)
├── .env.example           ← Keys template
└── vercel.json
```

---

## 💰 Total Kharcha

| Service | Cost |
|---------|------|
| Vercel Hosting | **FREE** |
| Supabase Database | **FREE** (500MB) |
| Anthropic AI | **~Rs 300/month** |
| **Total** | **~Rs 300/month** |

---

## 🆘 Problems?

| Masla | Solution |
|-------|----------|
| Login nahi ho raha | Supabase → Auth → Email ON karo |
| Data save nahi ho raha | SQL schema dobara run karo |
| AI kaam nahi karta | ANTHROPIC_API_KEY check karo |
| Vercel deploy fail | 4 env variables sahi hain? |

---

## 📞 Features Summary

### 👨‍🎓 Students
- Naam, Roll No, Class, Parent Phone
- Search aur class filter
- Bulk import ready

### 📋 Attendance
- Daily class-wise attendance
- Present / Absent / Leave
- History aur progress bars
- Sab present / sab absent one click

### 📖 Lesson Plans
- Manual ya AI se generate
- Subject, Class, Date, Objectives, Activities, Resources, Homework
- Draft → Active → Completed workflow

### 📊 Reports
- Student-wise attendance percentage
- Low attendance warning (below 75%)
- CSV export
- Lesson plans summary
