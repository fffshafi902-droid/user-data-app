# Faisal API Integration Project

A Flutter application demonstrating REST API integration by fetching and displaying user data from a remote server.

## 🚀 Features

- **API Integration**: Fetches real-time data from [JSONPlaceholder](https://jsonplaceholder.typicode.com/).
- **User Directory**: Clean list view displaying user names and emails.
- **Detailed Profiles**: Dedicated screen for each user with complete contact and account information.
- **Error Handling**: Robust error management with a retry mechanism for network issues.
- **Modern UI**: Built with Flutter's Material 3 design system, featuring:
  - Gradient backgrounds
  - Interactive cards
  - Custom loading states
  - Responsive layouts

## 🛠️ Built With

- [Flutter](https://flutter.dev/) - UI framework
- [http](https://pub.dev/packages/http) - For making network requests
- [JSONPlaceholder](https://jsonplaceholder.typicode.com/) - Free fake API for testing

## 📸 Screenshots

![users screen](screenshots/usersScreen.jpg)
![users profile](screenshots/userProfile.jpg)

## 📂 Project Structure

```text
lib/
└── main.dart          # Entry point, Models, Services, and UI Screens
```

- **User Model**: Structured data class with factory constructor for JSON parsing.
- **ApiService**: Encapsulated logic for handling HTTP requests.
- **UserListScreen**: Main interface using `FutureBuilder` for asynchronous data handling.
- **UserProfileScreen**: Detailed view with a modern gradient header.

## ⚙️ Getting Started

### Prerequisites
- Flutter SDK installed ([Installation Guide](https://docs.flutter.dev/get-started/install))
- An IDE (VS Code or Android Studio)

### Installation
1. Clone the repository:
   ```bash
   https://github.com/fffshafi902-droid/user-data-app.git
   ```
2. Navigate to the project directory:
   ```bash
   cd faisal_api_integration_project
   ```
3. Install dependencies:
   ```bash
   flutter pub get
   ```
4. Run the app:
   ```bash
   flutter run
   ```

## 🔗 GitHub Repository

Check out the full source code here:
[https://github.com/YOUR_USERNAME/faisal_api_integration_project](https://github.com/YOUR_USERNAME/faisal_api_integration_project)

---
*Created by Faisal*
