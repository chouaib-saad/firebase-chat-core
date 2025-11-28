<br>

<p align="center">
  <a href="https://chouaib-saad.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-chouaib--saad-blue" alt="Portfolio" />
  </a>
</p>

<h1 align="center">Firebase Chat Core</h1>

<p align="center">
  A powerful, community-driven Firebase Backend-as-a-Service solution for building real-time chat applications with Flutter. Built with modern architecture and best practices.
</p>

<br>

<p align="center">
  <a href="https://pub.dartlang.org/packages/firebase_chat_core">
    <img alt="Pub" src="https://img.shields.io/pub/v/firebase_chat_core" />
  </a>
  <a href="https://github.com/chouaib-saad/firebase-chat-core/actions?query=workflow%3Abuild">
    <img alt="Build Status" src="https://github.com/chouaib-saad/firebase-chat-core/workflows/build/badge.svg" />
  </a>
  <a href="https://www.codefactor.io/repository/github/chouaib-saad/firebase-chat-core">
    <img alt="CodeFactor" src="https://www.codefactor.io/repository/github/chouaib-saad/firebase-chat-core/badge" />
  </a>
  <a href="https://opensource.org/licenses/Apache-2.0">
    <img alt="License" src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" />
  </a>
</p>

<br>

Firebase Chat Core is a production-ready Backend-as-a-Service implementation for building scalable, real-time chat applications with Flutter. This repository contains a comprehensive Firebase integration layer with real-time messaging, user management, and room handling.

## 🎯 Vision

This project aims to simplify the process of integrating real-time chat functionality into Flutter applications by providing a robust, well-tested Firebase backend solution. By abstracting Firebase complexity and providing a clean API, developers can focus on building beautiful chat UIs rather than managing database operations.

## 🚀 Key Features

* **📱 Open Source & Community-Driven** - Fully open-source with comprehensive documentation and active community support. Contributions are welcome!

* **🔄 Real-Time Messaging** - Leverage Firebase Realtime Database and Firestore for instant message synchronization across clients

* **👥 User Management** - Complete user authentication and profile management system with support for presence indicators

* **💬 Room & Channel Support** - Create and manage chat rooms with flexible access control and permissions

* **🔒 Security First** - Firebase Security Rules control access to data, ensuring secure user interactions

* **UI Agnostic** - Use with any Flutter UI framework. Easily integrate with flutter_chat_ui or your custom implementation

* **⚡ Performance Optimized** - Efficient data structures and query optimization for handling large message volumes

* **📊 Scalable Architecture** - Built to scale from small apps to enterprise-level chat applications

## 🛠 Tech Stack

- **Framework**: Flutter (>=3.0.0)
- **Language**: Dart (^2.19.0)
- **Backend**: Firebase Realtime Database & Firestore
- **Authentication**: Firebase Auth
- **Real-time Sync**: Firebase Streams
- **Testing**: Comprehensive unit and integration tests

## Getting Started

### Requirements

- `Dart >=2.19.0`
- `Flutter >=3.0.0`
- [Firebase](https://firebase.google.com) project setup

### Installation

Add this to your package's `pubspec.yaml`:

```yaml
dependencies:
  firebase_chat_core: ^0.1.0
```

Run:

```bash
flutter pub get
```

### Setup Firebase Project

1. Create a Firebase project at [firebase.google.com](https://firebase.google.com)
2. Follow the [Add Firebase to your Flutter app](https://firebase.google.com/docs/flutter/setup) guide
3. Configure Firebase Security Rules for proper access control
4. Initialize Firebase in your app:

```dart
import 'package:firebase_core/firebase_core.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  runApp(const MyApp());
}
```

## 📚 Core Concepts

### Messages
- Real-time message synchronization
- Support for text, images, and custom message types
- Message status tracking (sent, delivered, read)
- Edit and delete capabilities

### Rooms
- Create and manage chat rooms
- Support for 1-to-1 and group chats
- Customizable room metadata
- Member management and permissions

### Users
- User authentication and profiles
- Presence detection
- User status indicators
- Profile customization

### Security
- Firebase Security Rules for data access control
- Role-based access management
- End-to-end encryption support
- Audit logging capabilities

## 🔐 Firebase Security Rules

Configure your Firestore/Realtime Database rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /rooms/{roomId} {
      allow read: if request.auth != null && request.auth.uid in resource.data.members;
      allow write: if request.auth != null && request.auth.uid == resource.data.owner;
    }
    match /messages/{messageId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null && request.auth.uid == resource.data.senderId;
    }
  }
}
```

## 📦 API Documentation

### Initialization

```dart
import 'package:firebase_chat_core/firebase_chat_core.dart';

// Initialize chat service
final chatService = FirebaseChatCore.instance;
```

### User Operations

```dart
// Register user
await chatService.createUserAccount(
  email: 'user@example.com',
  password: 'password123',
  name: 'John Doe',
);

// Get current user
final currentUser = chatService.currentUser;

// Update user profile
await chatService.updateUser(
  name: 'Jane Doe',
  avatar: 'https://example.com/avatar.jpg',
);
```

### Room Operations

```dart
// Create room
final room = await chatService.createRoom(
  name: 'My Chat Room',
  description: 'A room for chatting',
  isGroup: true,
);

// Get rooms
final rooms = chatService.rooms();

// Send message
await chatService.sendMessage(
  room: room,
  message: ChatMessage(text: 'Hello!'),
);
```

## ✅ Requirements

- Flutter SDK: >=3.0.0
- Dart SDK: ^2.19.0
- Firebase Console setup

## 🤝 Contributing

Contributions are welcome and appreciated! Please read our [Contributing Guide](CONTRIBUTING.md) before submitting a pull request.

To contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📋 Code of Conduct

We have adopted the [Contributor Covenant](https://www.contributor-covenant.org) Code of Conduct. Please read [the full text](CODE_OF_CONDUCT.md) to understand expectations.

## 📄 License

Licensed under the [Apache License, Version 2.0](LICENSE)

## 🙏 Acknowledgments

- Firebase for the powerful backend infrastructure
- Flutter community for valuable feedback and support
- Contributors who help improve this project

## 👨‍💻 About the Author

**chouaib-saad** is a passionate full-stack developer specializing in Flutter and Firebase development. This project represents a commitment to making real-time chat integration accessible and straightforward for all developers.

### Connect with me:
- 💼 **Portfolio**: https://chouaib-saad.vercel.app/
- 📧 **Email**: choiyebsaad2000@gmail.com
- 🐙 **GitHub**: https://github.com/chouaib-saad
- 📱 **Chat Support**: Available for questions via GitHub Issues

---

**Copyright © 2025 chouaib-saad. All rights reserved.**
