# 🌊 AquaGlow iOS

<div align="center">

![Platform](https://img.shields.io/badge/Platform-iOS%2016.0+-blue.svg)
![Swift](https://img.shields.io/badge/Swift-5.9-orange.svg)
![SwiftUI](https://img.shields.io/badge/SwiftUI-✓-green.svg)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

### Your Comprehensive Wellness Companion for iOS

*Track habits, mood, hydration, steps, play wellness games, and achieve your health goals with a beautiful Apple-inspired glassy UI design.*

[Features](#-features) • [Screenshots](#-screenshots) • [Installation](#-installation) • [Architecture](#-architecture) • [Tech Stack](#-tech-stack)

</div>

---

## ✨ Features

### 📊 **Dashboard**
- **Personalized wellness summary** with daily greeting
- **Real-time wellness score** calculation (0-100)
- **Current streak tracking** for motivation
- **Quick overview cards** for habits, mood, hydration, and steps
- **Daily motivation quotes** to keep you inspired
- **Floating action button** for instant access to wellness games

### 📝 **Comprehensive Tracking**

#### 🎯 **Habit Tracking**
- ✅ Create, edit, and delete daily habits
- 📁 Category-based organization (Health, Fitness, Mindfulness, Learning, Social, Other)
- 🚦 Priority levels (High, Medium, Low)
- 🔥 Streak tracking (current & longest)
- 📈 Completion history and progress visualization
- 📊 Beautiful progress cards with percentages

#### 😊 **Mood Journal**
- 😢 😐 😊 😄 🤩 Five emoji-based mood levels
- 📝 Add optional notes to your mood entries
- 📅 View complete mood history
- 📊 Mood trend analysis
- ⏰ Timestamp tracking

#### 💧 **Hydration Tracker**
- 🎯 Track daily water intake (ml)
- ⚡ Quick add buttons (Small, Medium, Large cups)
- ✏️ Custom amount entry
- ⚙️ Customizable cup sizes
- 🎯 Customizable daily goals
- 📊 Circular progress visualization
- 📜 Today's intake history
- 🔄 Reset functionality

### 📈 **Insights & Analytics**
- 📊 Comprehensive wellness overview statistics
- 📉 Habits analytics with completion tracking
- 😊 Mood trends with average calculations
- 💧 Hydration statistics and progress
- 📅 Time-range selection (Week, Month, Year)
- 📈 Visual progress indicators

### 🚶 **Steps & Activity**
- 👟 Step counter with circular progress indicator
- 🎯 Daily step goal tracking
- 📊 Weekly progress bar visualization
- 📈 Quick stats (Goal, Calories, Distance)
- 💡 Activity tips for healthier lifestyle
- 📊 Weekly average calculation

### 🎮 **Wellness Games**
Play 8 interactive wellness games:
- 🧠 **Memory Game** - Memory and concentration training
- ⚡ **Reflex Game** - Reaction time testing
- 🌬️ **Breathing Exercise** - Guided breathing for relaxation
- 🧘 **Meditation** - Mindfulness meditation sessions
- 🧩 **Puzzle Game** - Brain-teasing challenges
- 💪 **Fitness Challenge** - Quick fitness exercises
- ✨ **Mindfulness** - Awareness activities
- 👁️ **Blink Exercise** - Eye relaxation exercises

### 📚 **Wellness Quizzes**
Test your knowledge with 6 quizzes:
- 🥗 Nutrition Knowledge (10 questions)
- 🧠 Mental Health Awareness (12 questions)
- 💪 Fitness Fundamentals (15 questions)
- 😴 Sleep Hygiene (10 questions)
- 😌 Stress Management (10 questions)
- 💧 Hydration Habits (8 questions)

### 🎯 **Goals Management**
- 📝 Create and track wellness goals
- 📅 Set target dates
- 📊 Track progress (0-100%)
- 📁 Category-based organization
- ✅ Mark goals as completed
- 📊 Visual progress bars

### 💪 **Health Metrics**
Track various health measurements:
- ⚖️ Weight (kg)
- ❤️ Blood Pressure (mmHg)
- 🌡️ Temperature (°C)
- 🩸 Blood Sugar (mg/dL)
- 💓 Heart Rate (bpm)
- ➕ Custom metrics

### 👤 **Profile & Settings**
- 👤 User profile management
- 📊 Personal wellness statistics
- ⚙️ Customizable daily goals
- 🔔 Notification preferences
- 🌓 Dark mode toggle
- 📱 Reminder settings
- 🗑️ Data management

---

## 📱 Screenshots

> *Add your app screenshots here*

<div align="center">

| Dashboard | Habit Tracking | Mood Journal |
|-----------|---------------|--------------|
| ![Dashboard](screenshots/dashboard.png) | ![Habits](screenshots/habits.png) | ![Mood](screenshots/mood.png) |

| Hydration | Steps | Games |
|-----------|-------|-------|
| ![Hydration](screenshots/hydration.png) | ![Steps](screenshots/steps.png) | ![Games](screenshots/games.png) |

</div>

---

## 🎨 Design Philosophy

### Apple-Inspired Premium Design
- 🎨 **Clean & Modern**: Minimalist Apple-inspired interface
- ✨ **Glass-morphic Effects**: Premium ultra-thin material blur cards
- 🌊 **Smooth Animations**: Delightful transitions and breathing effects
- 📱 **iOS-Native**: Native iOS patterns and gestures
- ♿ **Accessibility**: High contrast, readable fonts, proper spacing

### Premium Color Palette
- **Primary**: Deep Space Blue (#1A1A2E), Ocean Depth (#0F3460)
- **Secondary**: Premium Aqua (#00D4AA), Bright Aqua (#00E5C8)
- **Accent**: Warm Gold (#FFD700), Rich Gold (#FFC107)
- **Status Colors**: Success, Warning, Error, Info

---

## 🚀 Installation

### Requirements
- 💻 macOS 13.0+ with Xcode 15.0+
- 📱 iOS 16.0+ for deployment
- 🦅 Swift 5.9+

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/subasthican/AquaGlow-IOS.git
   cd AquaGlow-IOS
   ```

2. **Open in Xcode**
   ```bash
   open AquaGlow_IOS_App/AquaGlow_IOS_App.xcodeproj
   ```

3. **Select your target device**
   - Choose iPhone simulator or physical device

4. **Build and Run**
   - Press `Cmd + R` or click the Play button
   - Wait for the build to complete

5. **First Launch**
   - Complete the onboarding flow
   - Enter your name and email (optional)
   - Start your wellness journey!

---

## 🏗️ Architecture

### Clean Architecture Pattern
```
┌─────────────────────────────────────┐
│          Views (SwiftUI)            │
│  • DashboardView                    │
│  • TrackView (Habits/Mood/Hydration)│
│  • InsightsView, StepsView, etc.   │
└────────────────┬────────────────────┘
                 │
┌────────────────▼────────────────────┐
│       Data Manager (Singleton)      │
│  • CRUD operations                  │
│  • Data persistence                 │
│  • State management                 │
└────────────────┬────────────────────┘
                 │
┌────────────────▼────────────────────┐
│      UserDefaults Storage           │
│  • Habits, Mood, Water, Goals       │
│  • Health Metrics, Quizzes, etc.    │
└─────────────────────────────────────┘
```

### Project Structure
```
AquaGlow_IOS_App/
├── 📱 App Entry
│   └── AquaGlow_IOS_AppApp.swift
├── 🎨 Design System
│   └── Theme.swift
├── 📦 Data Layer
│   ├── Models.swift
│   └── DataManager.swift
├── 🏠 Main Navigation
│   ├── SplashView.swift
│   ├── OnboardingView.swift
│   └── MainTabView.swift
├── 📊 Dashboard
│   └── DashboardView.swift
├── 📝 Tracking
│   ├── TrackView.swift
│   ├── HabitsView.swift
│   ├── AddHabitView.swift
│   ├── MoodView.swift
│   └── HydrationView.swift
├── 📈 Analytics
│   ├── InsightsView.swift
│   └── StepsView.swift
├── 👤 Profile
│   ├── ProfileView.swift
│   └── SettingsView.swift
└── 🎮 Features
    ├── GamesView.swift
    ├── GoalsView.swift
    ├── QuizzesView.swift
    ├── HealthMetricsView.swift
    └── AboutView.swift
```

---

## 🛠️ Tech Stack

### Core Technologies
- 🦅 **Swift 5.9** - Modern, safe, and fast programming language
- 📱 **SwiftUI** - Declarative UI framework
- 🔄 **Combine** - Reactive programming framework
- 💾 **UserDefaults** - Local data persistence
- 🎨 **Material Design** - Glass-morphic UI components

### Key Features Implementation
- ✨ **ObservableObject** - Reactive state management
- 🔄 **@Published** - Auto-updating UI bindings
- 📊 **Charts** - Data visualization (ready for integration)
- 🎭 **Custom ViewModifiers** - Reusable styling
- 🌈 **Gradient & Effects** - Premium visual design

### Design Patterns
- 🏗️ **Singleton Pattern** - DataManager
- 🎯 **MVVM** - Model-View-ViewModel architecture
- 🔄 **Repository Pattern** - Data management
- 🎨 **Factory Pattern** - View creation

---

## 📊 Statistics

- **21 Swift Files** - Complete, production-ready code
- **4,500+ Lines** - Well-structured, documented code
- **20+ Views** - Comprehensive feature set
- **8 Games** - Interactive wellness activities
- **6 Quizzes** - Educational content
- **0 External Dependencies** - Pure Swift & SwiftUI

---

## 🎯 Key Highlights

✨ **Complete Feature Parity** - All Android features ported to iOS  
🎨 **Premium Design** - Apple-inspired glass-morphic UI  
📱 **iOS Native** - Built with SwiftUI for optimal performance  
💾 **Offline First** - Works without internet connection  
🔒 **Privacy Focused** - All data stored locally  
🚀 **Production Ready** - Clean, tested, documented code  

---

## 🗺️ Roadmap

### Planned Features
- [ ] HealthKit integration for step tracking
- [ ] CloudKit sync across devices
- [ ] Widget extensions for home screen
- [ ] Apple Watch companion app
- [ ] Siri shortcuts integration
- [ ] Background notifications
- [ ] Social features with friends
- [ ] Advanced analytics with Charts framework
- [ ] Export data (CSV/JSON)
- [ ] Backup & restore functionality

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Subasthican**
- GitHub: [@subasthican](https://github.com/subasthican)

---

## 🙏 Acknowledgments

- Inspired by modern wellness apps
- Apple Human Interface Guidelines
- SwiftUI community
- Material Design principles

---

## 📮 Contact & Support

If you have any questions or need support:
- 🐛 Open an issue on GitHub
- ⭐ Star this repo if you find it helpful
- 🔄 Share with others who might benefit

---

<div align="center">

### Made with ❤️ for Wellness

**AquaGlow iOS** - Your journey to better health starts here! 🌊✨

[⬆ Back to Top](#-aquaglow-ios)

</div>
