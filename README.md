# 🧘‍♂️ ZenHabit: Your Life, Levelled Up

**ZenHabit** is a beautiful, gamified habit tracker that transforms your daily routines into an epic RPG adventure. Built with a focus on mindfulness and "Rogue-lite" progression, ZenHabit helps you stay consistent by turning habit completion into energy for your digital companions and damage against the "demons" of procrastination.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0.0-green.svg)
![React](https://img.shields.io/badge/React-18.2-blue?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.2-blue?logo=typescript)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4-38B2AC?logo=tailwind-css)

---

## ✨ Core Features

### ⚔️ Gamified Habit Tracking
- **Multi-type Habits:** Track simple "Check-off" tasks or numeric goals (e.g., "Drink 2L Water").
- **Dynamic Rewards:** Earn **EP (Energy Points)** and **Gold** for every habit completed.
- **Boss Arena:** Face off against bosses like the *Procrastination Demon* or *Sloth Slime*. Completing habits deals damage to active bosses!

### 🐾 Pet & Sanctuary System
- **Hatchery:** Link habits to eggs in the hatchery. Consistent progress hatches new rare companions.
- **Pet Evolution:** Raise your pet from an Egg to a Baby and finally an Adult.
- **Interactions:** Feed, play, and train your pet to boost unique traits like *Compassion*, *Intelligence*, and *Strength*.
- **Wardrobe & Decor:** Customize your pet with costumes and your sanctuary with decor that provides functional gameplay stat boosts (EP/Gold multipliers).

### 🗺️ Adventure & Progression
- **Auto-Adventures:** Accumulate enough daily EP to trigger automatic expeditions for rare loot.
- **Streaks & Achievements:** Maintain your "Zen Streak" and unlock milestones in your Profile.
- **Daily Reset:** Smart daily resets ensure your habits are ready for a new day of growth.

### 📱 Modern PWA Experience
- **Installable:** Add ZenHabit to your home screen for a native-app feel.
- **Offline Ready:** Built with PWA capabilities to ensure your habits are always accessible.
- **Cloud Sync:** Real-time synchronization with Firebase ensures your data is safe across all devices.

---

## 🛠️ Tech Stack

- **Frontend:** [React](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- **Build Tool:** [Vite](https://vitejs.dev/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **Animations:** [Framer Motion](https://www.framer.com/motion/)
- **Icons:** [Lucide React](https://lucide.dev/)
- **State Management:** [Zustand](https://docs.pmnd.rs/zustand/getting-started/introduction)
- **Backend/Database:** [Firebase](https://firebase.google.com/) (Auth, Firestore)
- **Functions:** [Cloudflare Workers](https://workers.cloudflare.com/) (via Wrangler)

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- A Firebase project (for Authentication and Firestore)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/zen-habit.git
   cd zen-habit
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Environment Setup:**
   Create a `.env` file in the root and add your Firebase configuration:
   ```env
   VITE_FIREBASE_API_KEY=your_key
   VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
   VITE_FIREBASE_PROJECT_ID=your_project
   VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_id
   VITE_FIREBASE_APP_ID=your_app_id
   ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```

5. **Build for production:**
   ```bash
   npm run build
   ```

---

## 📂 Project Structure

```text
├── firestore/          # Database rules and security configuration
├── functions/          # Backend serverless functions (Cloudflare Workers)
├── public/             # Static assets and PWA icons
└── src/
    ├── components/     # UI Components (PetDisplay, HabitList, BossArena, etc.)
    ├── config/         # Game constants, shop items, and companion templates
    ├── hooks/          # Custom React hooks (Auth, Daily Reset)
    ├── services/       # Firebase, SoundManager, and API integration
    ├── store/          # Zustand state management with Firestore sync
    ├── types/          # TypeScript interfaces
    └── utils/          # Helper functions (Time formatting, etc.)
```

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

**Stay Zen. Stay Productive.** 🧘‍♂️✨
