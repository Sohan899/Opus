🎥 Opal — AI-Powered Real-Time Video Sharing & Desktop SaaS
Repository Description (for GitHub About section):
An AI-powered real-time video recording, streaming, and outreach SaaS platform (Loom clone) with a native Electron desktop app, instant AWS S3/CloudFront streaming, Socket.io real-time chunking, and OpenAI-generated titles, descriptions, and transcripts.
📖 Overview
Opal is a full-stack AI SaaS platform designed to streamline client outreach, team collaboration, and asynchronous video communication. Inspired by Loom, Opal pairs a modern Next.js web platform with a native Electron desktop recording app.
Users can capture their screen and webcam simultaneously, stream video chunks in real-time via Socket.io directly to AWS S3 and CloudFront (eliminating post-recording upload wait times), and leverage OpenAI to automatically transcribe videos and generate SEO-friendly titles and summaries.
✨ Key Features
⚡ Zero-Latency Real-Time Video Streaming: Record screen and webcam via the Electron desktop app while streaming video chunks in real-time using Socket.io and Node.js/Express to AWS S3 & CloudFront.
🤖 AI-Powered Content Generation: Automated video transcription via OpenAI Whisper and intelligent generation of video titles and descriptions for Pro users.
🖥️ Cross-Platform Native Desktop App: Built with Electron, Vite, React, and Tailwind CSS for smooth hardware-accelerated screen/camera capture and system tray controls.
📊 Viewer Engagement & Notifications: Real-time alerts and email notifications when prospects watch a shared video for the first time, enabling timely follow-ups.
🏢 Workspaces & Team Collaboration: Create public or private workspaces, invite team members, move videos across folders, and leave timestamped/threaded comments.
💳 SaaS Subscription & Billing: Integrated Stripe checkout and webhooks supporting Free and Pro tiers (unlocking unlimited recordings, 1080p quality, and AI features).
🔐 Secure Authentication: Seamless user authentication, session management, and organization handling powered by Clerk.
🛠️ Tech Stack
Web Application
Framework: Next.js 14 (App Router), React, TypeScript
Styling & UI: Tailwind CSS, Shadcn UI, Lucide Icons
State & Data Fetching: React Query (TanStack Query), Redux Toolkit
Authentication: Clerk
Database & ORM: PostgreSQL (Neon), Prisma ORM
Payments: Stripe
Desktop App & Real-Time Processing Server
Desktop Client: Electron, Vite, React, TypeScript
Streaming & Processing Server: Node.js, Express, Socket.io
Cloud Storage & CDN: AWS S3, AWS CloudFront
AI Integration: OpenAI API (Whisper & GPT models)
Email Notifications: Nodemailer
🏗️ Architecture Overview
1. Capture (Electron Desktop App): Captures screen and webcam streams using WebRTC/MediaRecorder APIs and emits binary video chunks over WebSockets (Socket.io).
2. Process & Store (Express + AWS): The Node.js/Express server receives chunks in real time, assembles the stream, uploads the file to AWS S3, and serves it globally via AWS CloudFront.
3. AI Enrichment (OpenAI): Once recording finishes, the server extracts audio, generates a transcript using OpenAI Whisper, and prompts GPT to create a concise title and summary.
4. Manage & Share (Next.js Web App): Users manage workspaces, view analytics, share instant links, and collaborate via comments on the Next.js dashboard.
🚀 Getting Started
Prerequisites
Node.js v18+
PostgreSQL database (e.g., Neon)
AWS Account (S3 Bucket + CloudFront Distribution)
Clerk, Stripe, and OpenAI API keys
1. Clone the Repository
