# Image Upload Widget (Web)
This repository contains the frontend implementation of an image upload widget, developed as part of my post-graduate studies at Rocketseat. This project complements the backend server, focusing on building a highly interactive, performant, and resilient user interface that handles real-time file processing and network state management.

## Key Concepts & Learnings

* **Advanced State Management with Zustand & Immer:** Implemented a robust store to manage the complex lifecycle of multiple simultaneous uploads, handling transitions between states (progress, success, error, canceled) in an immutable and predictable way.
* **Network Request Control with AbortController:** Integrated AbortController to allow users to instantly terminate active network requests, ensuring a better experience and saving server bandwidth.
* **Image Pre-processing:** Implemented client-side image compression to reduce payload size before transmission, optimizing both upload speed and server storage usage.
* **Reactive UI & UX:** Built a fluid interface using React and Tailwind CSS, featuring real-time progress tracking, progress bars, and conditional rendering for file actions (download and link sharing).
* **Data Consistency:** Developed a reliable interface-backend contract, ensuring seamless communication between the client-side state and the storage backend.

## Tech Stack

* **React** - Component-based UI library.
* **TypeScript** - Ensuring type safety and maintainable code.
* **Zustand & Immer** - Scalable state management and immutable data handling.
* **Axios** - Efficient HTTP request handling with progress event support.
* **Tailwind CSS** - Modern, responsive styling.
* **Vite** - High-performance build tool and development server.
