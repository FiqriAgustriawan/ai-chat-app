# 🌀 Vortex AI - Mobile AI Chat Application

<div align="center">

![Vortex AI](https://img.shields.io/badge/Vortex_AI-FF6B35?style=for-the-badge&logo=artificial-intelligence&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)

**Aplikasi Mobile Chat AI modern dengan tampilan seperti Hugging Face & Gemini AI**

[Features](#-fitur-utama) • [Installation](#-instalasi) • [Project Structure](#-struktur-proyek) • [Tech Stack](#-tech-stack) • [Author](#-author)

</div>

---

## 📱 Deskripsi

**Vortex AI** adalah aplikasi mobile chat dengan AI yang dibangun menggunakan **React Native** dan **Expo**. Aplikasi ini menampilkan UI modern yang terinspirasi dari platform AI populer seperti **Hugging Face** dan **Google Gemini**, dengan fitur-fitur menarik seperti AI model explorer, dark mode, animasi, dan typing indicator.

## ✨ Fitur Utama

### 📍 3 Halaman Utama

| Halaman | Deskripsi |
|---------|-----------|
| **🏠 Explore (Home)** | Menampilkan daftar AI Model dengan kategori, search, dan trending models |
| **💬 Riwayat Chat** | Daftar semua percakapan dengan model AI, pull-to-refresh |
| **👤 Profil** | Pengaturan user, dark mode toggle, dan informasi akun |

### 💬 Fitur Chat Detail

- ✅ **Chat bubbles** - AI di kiri, User di kanan
- ✅ **Timestamp** pada setiap pesan
- ✅ **Input field** dengan tombol Send animasi
- ✅ **Typing indicator** dengan animasi dots
- ✅ **Header** dengan informasi model AI

### 🎁 Bonus Features (+20 Poin)

| Fitur | Poin | Status |
|-------|------|--------|
| 🌙 **Dark Mode Toggle** | +5 | ✅ Implemented |
| 🚀 **Animasi Send Button** | +5 | ✅ Implemented |
| ⌨️ **Typing Indicator Animation** | +5 | ✅ Implemented |
| 🔄 **Pull to Refresh** | +5 | ✅ Implemented |

## 🚀 Instalasi

### Prerequisites

Pastikan sudah terinstall:
- Node.js (v16 atau lebih baru)
- npm atau yarn
- Expo Go app di smartphone (untuk testing di HP)

### Quick Start

```bash
# 1. Clone repository
git clone https://github.com/FiqriAgustriawan/ai-chat-app.git
cd ai-chat-app

# 2. Install dependencies
npm install

# 3. Jalankan aplikasi
npx expo start
```

### 📱 Testing di HP (Recommended)

1. Install **Expo Go** dari [Play Store](https://play.google.com/store/apps/details?id=host.exp.exponent) / [App Store](https://apps.apple.com/app/expo-go/id982107779)
2. Scan QR code yang muncul di terminal
3. Aplikasi akan terbuka di Expo Go

### 💻 Testing di Browser

```bash
# Jalankan di web browser
npx expo start --web
```

Atau tekan `w` setelah `npx expo start`

### 📲 Testing di Emulator

- Tekan `a` untuk Android emulator
- Tekan `i` untuk iOS simulator

## 📁 Struktur Proyek

```
ai-chat-app/
├── 📄 App.tsx                 # Entry point + Navigation setup
├── 📄 app.json                # Konfigurasi Expo
├── 📄 package.json            # Dependencies
├── 📄 tsconfig.json           # TypeScript config
└── 📁 src/
    ├── 📁 components/
    │   ├── ChatBubble.tsx     # Bubble chat dengan icon sparkles
    │   ├── ConversationItem.tsx
    │   ├── ModelCard.tsx      # Card untuk AI model (Hugging Face style)
    │   ├── CategoryCard.tsx   # Card kategori model
    │   ├── ProfileMenuItem.tsx # Menu item dengan toggle
    │   ├── TypingIndicator.tsx # Animasi typing 3 dots
    │   └── VortexLogo.tsx     # Custom logo component
    ├── 📁 screens/
    │   ├── HomeScreen.tsx     # AI Model explorer
    │   ├── ConversationListScreen.tsx # Chat history
    │   ├── ChatDetailScreen.tsx # Detail percakapan
    │   └── ProfileScreen.tsx  # Halaman profil
    ├── 📁 theme/
    │   ├── colors.ts          # Color palette (Light & Dark)
    │   └── ThemeContext.tsx   # Theme state management
    ├── 📁 data/
    │   └── mockData.ts        # Mock data models & conversations
    └── 📁 navigation/
        └── types.ts           # TypeScript navigation types
```

## 🎨 Design System

### Color Scheme (Hugging Face Inspired)

| Color | Light Mode | Dark Mode | Usage |
|-------|------------|-----------|-------|
| **Primary** | `#FF6B35` | `#FF6B35` | Accent, buttons, highlights |
| **Background** | `#FFFFFF` | `#0B0F19` | Main background |
| **Surface** | `#F7F7F8` | `#151B28` | Cards, containers |
| **Text Primary** | `#1A1A2E` | `#FFFFFF` | Main text |

### Typography

- **Font Family**: System default (cross-platform compatible)
- **Font Weights**: 400 (Regular), 500 (Medium), 600 (Semibold), 700 (Bold)

### Icons

- Using **Ionicons** from `@expo/vector-icons`
- Consistent icon style across all screens

## 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| **React Native** | Cross-platform mobile framework |
| **Expo** | Development platform & tooling |
| **TypeScript** | Type-safe development |
| **React Navigation** | Navigation (Stack + Tabs) |
| **React Native Animated** | Animations & transitions |
| **Ionicons** | Icon library |

## 📊 Fitur AI Models

Aplikasi menampilkan berbagai AI model populer:

- 🤖 **GPT-4 Turbo** - OpenAI
- 🧠 **Claude 3 Opus** - Anthropic
- 💻 **CodeLlama 70B** - Meta
- 🎨 **Stable Diffusion XL** - Stability AI
- 🔮 **Gemini Pro** - Google
- 🦙 **Llama 3 70B** - Meta
- ⚡ **Mistral Large** - Mistral AI

Dan masih banyak model lainnya dengan kategori:
- Text Generation
- Image Generation
- Code
- Audio
- Multimodal

## 👤 Author

<div align="center">

**Fiqri Agustriawan**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/FiqriAgustriawan)

</div>

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Made with ❤️ using React Native & Expo**

⭐ Star this repository if you find it helpful!

</div>
