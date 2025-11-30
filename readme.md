# PiXeLFLoW Video - AI Video Generation Suite

PiXeLFLoW Video is a powerful, browser-based application that allows users to generate, edit, and extend high-quality videos using Google's state-of-the-art AI models. It provides a comprehensive suite of tools for creative video production, from initial concept to a multi-clip timeline.

This project is built as a Progressive Web App (PWA), making it installable on mobile devices and capable of offline use.

## ✨ Key Features

- **AI Video Generation**: Create videos from text prompts using Google's Veo model.
- **Image-to-Video**: Animate a static image by providing it as a starting frame for video generation.
- **Magic Editor**: Capture a frame from any video and use AI to edit its content with natural language prompts (e.g., "add a hat," "change the car to blue").
- **Video Extension**: Create longer narratives by extending a previously generated video with a new prompt.
- **Interactive Timeline**: Arrange, reorder (drag-and-drop), and manage generated or imported clips.
- **Generative Audio**: Add AI-generated voiceovers (TTS) or music/sound effects to your video clips.
- **Project Management**: Save and load your entire timeline and progress locally using IndexedDB.
- **PWA Ready**: Installable on mobile devices with an "Add to Home Screen" feature and offline capabilities.
- **Guided Onboarding**: A simple, one-time tour for new users to quickly learn the core features.

## 🚀 Getting Started & Deployment

This project is ready for beta testing and can be deployed for free using services like Vercel or Netlify.

### Deploying with Vercel (Recommended)

Follow these steps to deploy the app and get a shareable link for your testers:

1.  **Create a GitHub Repository**:
    -   Go to [GitHub](https://github.com/new) and create a new, empty repository.
    -   Upload all the files from this project into that repository.

2.  **Sign up for Vercel**:
    -   Go to [Vercel](https://vercel.com) and sign up for a free account using your GitHub profile.

3.  **Import Your Project**:
    -   On your Vercel dashboard, click "**Add New...**" -> "**Project**".
    -   Select the GitHub repository you just created. Vercel will automatically detect that it's a React/Vite project.

4.  **Configure and Deploy**:
    -   Vercel will likely pre-fill all the necessary settings. You don't need to change anything.
    -   Click the "**Deploy**" button.

5.  **Share Your App!**
    -   After a minute or two, Vercel will provide you with a public URL (e.g., `your-project-name.vercel.app`).
    -   You can send this URL to anyone to test your application. When they open it on an Android device, they will be prompted to "Add to Home Screen".

## 🛠️ Tech Stack

-   **Frontend**: React (with TypeScript)
-   **AI Model Integration**: Google Gemini API (`@google/genai`)
-   **Styling**: Tailwind CSS
-   **Local Storage**: IndexedDB for robust project saving
-   **App Framework**: Progressive Web App (PWA) with a Service Worker