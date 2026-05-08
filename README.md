# Pavan-IoT-Bridge
> A real-time hardware-to-web integration project.

---

## 🚀 Overview
This project bridges the gap between physical hardware and the web. It utilizes an **ESP32-S3** to capture real-time environmental data and pushes it to a **Supabase** backend, which is then visualized on a **Next.js** dashboard.

## 🛠️ Tech Stack
- **Hardware:** ESP32-S3 (MicroPython)
- **Backend:** Supabase (PostgreSQL + Realtime Replication)
- **Frontend:** Next.js, Tailwind CSS
- **Deployment:** Vercel / GitHub

## 📂 Project Structure
```text
├── hardware/           # MicroPython code for ESP32-S3
│   ├── main.py         # Primary logic loop
│   └── boot.py         # Network initialization
├── web/                # Next.js Frontend
│   ├── components/     # UI Components
│   └── lib/            # Supabase client config
└── README.md
