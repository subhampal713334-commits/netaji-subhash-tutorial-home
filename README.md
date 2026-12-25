# Netaji Subhash Tutorial Home - EdTech Platform

A comprehensive EdTech solution designed specifically for the **Netaji Subhash Tutorial Home** coaching institute. This platform facilitates seamless academic management for students following the West Bengal Board of Secondary Education (WBBSE) curriculum (Classes 5 to 10).

## 🚀 Key Features

### 👨‍🎓 Student Experience
- **Live Class Portal**: Direct integration with Google Meet for real-time virtual classrooms.
- **Digital Library**: Access to chapter-wise PDF notes and Google Drive resources.
- **Weekly Routine**: A dedicated dashboard to track subjects and class timings.
- **Bilingual Support**: Full support for both English and Bengali languages.

### 🛡️ Admin Control
- **Student Approval System**: Secure manual approval process for new registrations.
- **Live Broadcast**: Ability to launch and announce live sessions instantly.
- **Resource Management**: Easy upload and categorization of study materials.
- **Schedule Management**: Dynamic updates to the weekly academic routine.

## 🛠️ Technology Stack
- **Frontend**: React 19 + TypeScript
- **Styling**: Tailwind CSS
- **Backend/Database**: Supabase (PostgreSQL)
- **Deployment**: Vercel-ready configuration

## 🔒 Security
The platform utilizes **Supabase Row Level Security (RLS)** to ensure that student data is protected. Access to study materials and live classes is restricted to approved students only.

## Run locally

### Prerequisites

- Node.js and npm
- A Supabase project configured for the application

Install dependencies and start the Vite development server:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To verify a production build:

```bash
npm run build
npm run preview
```

The current Supabase URL and publishable client key are defined in `supabase.ts`, rather than loaded from environment variables. Before running a local copy, verify that the client is configured for a Supabase project you control. Never place a Supabase service-role key in browser-side code. Review and configure database tables and access policies in your own Supabase project before using real student data.

## Repository contents

- `pages/` and `components/`: application routes and UI
- `supabase.ts`: Supabase client initialization
- `schema.sql`: database setup file (review its contents before applying)
- `vercel.json`: single-page application rewrite configuration

The repository does not currently include a lockfile, automated test suite, or screenshots. Feature descriptions above reflect the README and application structure; confirm the database setup and role/access behavior against a configured Supabase instance before deployment.

## 📞 Contact Information
- **Phone**: +91 9832878993 / +91 8101321954
- **WhatsApp**: 9339958434
- **Email**: info@nstutorial.com

---
*© 2024 Netaji Subhash Tutorial Home. All rights reserved.*
