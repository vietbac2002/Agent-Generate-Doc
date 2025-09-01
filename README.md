<div align="center"><a name="readme-top"></a>

<img height="180" src="https://cdn-icons-png.flaticon.com/512/1384/1384029.png">

<h1>Zalo Clone</h1>

A real-time chat application with features inspired by Zalo.

</div>

## ✨ Features

- 🌈 Real-time one-to-one and group chat.
- 📦 User authentication (login, registration, OTP verification).
- 🛡 Support for sending text messages, images, and files.
- ⚙️ Real-time notifications for new messages and events.
- 🌍 Profile management and user search.
- 🎨 Separate clients for Web and Mobile (React Native).

## 🚀 Tech Stack

- **Backend**: Node.js, Express.js, Socket.IO, MongoDB, Redis
- **Frontend (Web)**: React, Vite, Redux, Sass, Socket.IO Client
- **Frontend (Mobile)**: React Native, Expo, Redux, Socket.IO Client
- **File Storage**: Cloudinary
- **Email**: Nodemailer

## 🏛️ Project Architecture

Here is a diagram illustrating the architecture of the application:

```mermaid
graph TD
    subgraph "User Clients"
        A["Web Browser <br> (React, Vite)"]
        B["Mobile App <br> (React Native, Expo)"]
    end

    subgraph "API & Real-time Layer"
        C("Backend Server <br> Node.js, Express")
        D("WebSocket Server <br> Socket.IO")
    end

    subgraph "Data & Storage"
        E["MongoDB <br> (Database)"]
        F["Redis <br> (Caching, Sessions)"]
    end

    subgraph "Third-party Services"
        G["Cloudinary <br> (Media Storage)"]
        H["Nodemailer <br> (Email Service)"]
    end

    A -- REST API (HTTPS) --> C
    B -- REST API (HTTPS) --> C

    A -- WebSocket --> D
    B -- WebSocket --> D

    C -- interacts with --> E
    C -- interacts with --> F
    C -- uploads to --> G
    C -- sends mail via --> H

    D -- publishes events to --> A
    D -- publishes events to --> B
```

## 🔄 Application Workflow

This diagram outlines the user flow within the application, from authentication to engaging in real-time chat.

```mermaid
graph TD
    subgraph "User Interaction"
        A(Start) --> B{User Authenticated?};
        B -- No --> C[Register/Login Page];
        C --> D[Submit Credentials];
        D --> E{Authentication};
        E -- Success --> F[Chat Interface];
        B -- Yes --> F;
    end

    subgraph "Backend Processing"
        E --> G(Verify Credentials);
        G -- Valid --> H(Generate JWT);
        G -- Invalid --> C;
    end
    
    subgraph "Real-time Chat"
        F --> I(Select Conversation);
        I --> J(Fetch Message History);
        J --> K(Display Chat);
        K --> L(Send/Receive Messages);
        L --> M{Via Socket.IO};
        M --> L;
    end

    H --> F;
```

## 🖥 Environment Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- iOS & Android via React Native (Expo)

## 📦 Install & Run

### 1. Backend

```bash
cd backend
npm install
# Create a .env file based on .env.example and fill in your details
npm start
```

### 2. Web Frontend

```bash
cd web
npm install
npm run dev
```

### 3. Mobile Frontend

```bash
cd mobile
npm install
# For Android
npm run android
# For iOS
npm run ios
```

## 🤝 Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## 🚧 Limitations & Future Development

### Current Limitations
*   **No End-to-End Encryption:** Messages are not encrypted end-to-end, which is a critical feature for a production-ready chat application.
*   **Limited Scalability:** The current architecture has not been tested for a large number of concurrent users.
*   **Basic UI/UX:** The user interface is functional but lacks the polish of a commercial application.
*   **No Video/Audio Calls:** The application only supports text and file messaging.

### Future Development
*   **Implement End-to-End Encryption:** Use a library like `libsodium` to implement E2EE for all messages.
*   **Improve Scalability:** Implement load balancing and a more robust Redis-based adapter for Socket.IO to handle more users.
*   **Enhance UI/UX:** Redesign the UI to be more modern and user-friendly.
*   **Add Video/Audio Calls:** Integrate WebRTC for real-time video and audio communication.
*   **Message Status:** Add features like "seen" and "typing" indicators.
*   **Offline Support:** Implement service workers on the web and background services on mobile to improve offline capabilities.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
