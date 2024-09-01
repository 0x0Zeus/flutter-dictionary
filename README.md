# 📚 Flutter Dictionary

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-1.1.1-blue?style=for-the-badge)](https://github.com/danger-ahead/flutter_dictionary)

A modern, feature-rich dictionary application built with Flutter that supports multiple languages, pronunciation audio, and offline functionality. Perfect for language learners, students, and anyone who loves exploring words.

## ✨ Features

### 🔍 **Multi-Language Support**
- **11 Languages**: English (US/UK), Spanish, French, Russian, German, Italian, Hindi, Japanese, Arabic, and Korean
- **Smart Language Detection**: Automatic language selection based on input
- **Comprehensive Definitions**: Detailed word meanings, synonyms, antonyms, and examples

### 🎵 **Audio Features**
- **Pronunciation Audio**: Listen to correct pronunciation of words
- **High-Quality Audio**: Crystal clear audio from reliable sources
- **Offline Audio**: Cached audio for previously searched words

### 📱 **User Experience**
- **Modern UI**: Material Design 3 with beautiful animations
- **Dark/Light Theme**: Seamless theme switching with system preference support
- **Search History**: Keep track of all your searches
- **Favorites**: Save important words for quick access
- **Random Words**: Discover new words with the random word generator
- **Error Handling**: Elegant error animations and user feedback

### 💾 **Offline Capabilities**
- **Local Storage**: SQLite database for offline word storage
- **Cached Images**: Optimized image loading with caching
- **Search History**: Access your search history without internet
- **Favorites**: Offline access to saved words

## 📸 Screenshots

### Light Theme
| Search History | Home Screen | Word Definition |
|:---:|:---:|:---:|
| ![History Light](images/history_screen.jpeg) | ![Home Light](images/home_screen.jpeg) | ![Result Light](images/result_screen.jpeg) |

### Dark Theme
| Search History | Home Screen | Word Definition |
|:---:|:---:|:---:|
| ![History Dark](images/history_screen(dark).jpeg) | ![Home Dark](images/home_screen(dark).jpeg) | ![Result Dark](images/result_screen(dark).jpeg) |

### Error Animation
<img width="250" height="500" src="images/Error_Preview.gif" alt="Error Animation" />

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (>=3.0.6)
- Dart SDK
- Android Studio / Xcode (for mobile development)
- VS Code / Android Studio (recommended IDEs)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/danger-ahead/flutter_dictionary.git
   cd flutter_dictionary
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the application**
   ```bash
   flutter run
   ```

### Building for Production

**Android APK:**
```bash
flutter build apk --release
```

**iOS App:**
```bash
flutter build ios --release
```

## 🏗️ Architecture

This project follows **Clean Architecture** principles with **Riverpod** for state management:

```
lib/
├── constants/          # App constants and strings
├── controllers/        # Business logic controllers
├── models/            # Data models
├── services/          # API and repository services
├── ui/                # User interface components
│   ├── components/    # Reusable UI components
│   └── widgets/       # Custom widgets
├── utils/             # Utility functions
└── providers.dart     # Riverpod providers
```

### Key Dependencies
- **State Management**: `flutter_riverpod` - Reactive state management
- **HTTP Client**: `http` - API communication
- **Local Storage**: `sqflite` - SQLite database
- **Audio**: `audioplayers` - Pronunciation audio
- **UI**: `google_fonts`, `lottie` - Enhanced UI components
- **Utilities**: `shared_preferences`, `cached_network_image`

## 📖 Usage

### Basic Usage
1. **Search Words**: Enter a word in the search bar
2. **Select Language**: Choose from 11 supported languages
3. **View Results**: See definitions, synonyms, antonyms, and examples
4. **Listen**: Tap the speaker icon for pronunciation
5. **Save**: Star words to add them to favorites

### Advanced Features
- **Random Words**: Use the floating action button to discover random words
- **Search History**: Access your previous searches in the history tab
- **Theme Switching**: Toggle between light, dark, and system themes
- **Offline Mode**: Access saved words and history without internet

## 🔧 Configuration

### API Configuration
The app uses two main APIs:
- **Free Dictionary API**: For word definitions and meanings
- **Random Words API**: For discovering new words

### Database Schema
- **Words Table**: Stores searched words with metadata
- **Favorites Table**: User's favorite words
- **History Table**: Search history with timestamps

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Commit your changes**
   ```bash
   git commit -m 'Add some amazing feature'
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/amazing-feature
   ```
5. **Open a Pull Request**

### Development Guidelines
- Follow Dart/Flutter style guidelines
- Write meaningful commit messages
- Add tests for new features
- Update documentation as needed
- Ensure all tests pass before submitting

## 📱 Download

### Google Play Store
[![Play Store](https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=dangerahead.dictionary&pcampaignid=web_share)

### Amazon Appstore
[![Amazon Appstore](https://static.wikia.nocookie.net/logopedia/images/d/d6/Available_at_Amazon_Appstore.svg/revision/latest/scale-to-width-down/145?cb=20201007175539)](https://www.amazon.com/gp/product/B09BG7C574)

## 🔗 API Resources

- **[Free Dictionary API](https://github.com/meetDeveloper/freeDictionaryAPI)** - Word definitions and meanings
- **[Random Words API](https://github.com/mcnaveen/Random-Words-API)** - Random word generation

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Shourya Shikhar Ghosh**
- Website: [shourya.floatingpoint.co.in](https://shourya.floatingpoint.co.in)
- Telegram: [@danger_ahead](https://telegram.me/danger_ahead)
- GitHub: [@danger-ahead](https://github.com/danger-ahead)

## 🙏 Acknowledgments

- **Free Dictionary API** by [meetDeveloper](https://github.com/meetDeveloper)
- **Random Words API** by [mcnaveen](https://github.com/mcnaveen)
- **Icons** by [Freepik](https://www.freepik.com) from [Flaticon](https://www.flaticon.com/)
- **Amazon Appstore Logo** from [Logopedia](https://logos.fandom.com/wiki/Amazon_Appstore)

## 📊 Project Stats

![GitHub stars](https://img.shields.io/github/stars/danger-ahead/flutter_dictionary?style=social)
![GitHub forks](https://img.shields.io/github/forks/danger-ahead/flutter_dictionary?style=social)
![GitHub issues](https://img.shields.io/github/issues/danger-ahead/flutter_dictionary)
![GitHub pull requests](https://img.shields.io/github/issues-pr/danger-ahead/flutter_dictionary)

---

⭐ **Star this repository if you found it helpful!**
