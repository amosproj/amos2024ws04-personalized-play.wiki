# Introduction

Welcome to the Design Documentation for the MUMBI Project! 🎉

This document provides an in-depth look at the architecture, runtime components, and technical setup of our AI-powered family play companion. Our goal is to create a seamless, adaptive play experience that integrates neuroscience, child development principles, and cutting-edge AI.

Below, you'll find detailed information on our system architecture, runtime flow, tech stack, and project structure to help you understand how MUMBI works and how it’s being developed.

# Code Components

Our system architecture consists of multiple interconnected projects , with the core built on [React Native Expo](https://expo.dev/), supported by [Node.js](https://nodejs.org/en) and [NPM](https://www.npmjs.com/) for development.

## Key Components

1. **React Native Expo Application**: Our cross-platform app for Android and iOS, powered by a single React Native codebase.
2. **Firebase GenKit Flows**: Handles all LLM-related operations, including text and multimodal AI queries.
3. **Firebase Functions**: Acts as a secure intermediary layer between the app and Firestore to enhance data security and access control.
4. **Deployment**:
  - Mobile apps are built and deployed via `expo.dev`.
  - Backend operations (Firebase Functions and GenKit Flows) are deployed separately on Firebase infrastructure.
  - Development is supported by Android and iOS emulators with a local Firebase environment.

## Diagram of code components
 
![Code components diagram](https://github.com/amosproj/amos2024ws04-personalized-play/blob/b6f0a3f1f8b8d40283071a872df7b5a3fc4bf792/Deliverables/sprint-02/code-components.png?raw=true)

# Runtime Components

## System Overview

The system integrates React Native, Firebase, and OpenAI APIs to deliver personalized, interactive play experiences.

1. **React Native**: Allows users to interact with an AI that generates personalized play suggestions for parents of children under 5. 

2. **Firestore**: Stores user data such as parent profiles, child information (e.g., name, age), and play preferences, enriching AI-driven suggestions.

3. **Input Processing**:
  - **Speech-to-Text**: Voice inputs are converted to text via Google Cloud Speech-to-Text API.
  - **Multimodal Embeddings**: Text and image inputs are processed using a multimodal embeddings model to generate vector representations.
  - **Document Retrieval**: Embeddings are used to search a vector database for relevant documents.
  - **Chat Generation**: Relevant documents and user queries are passed to the Chat Generation Model, with responses delivered back to the app.

## Diagram of runtime components
![Runtime Components Diagram](https://github.com/amosproj/amos2024ws04-personalized-play/blob/main/Deliverables/sprint-02/runtime-components.png?raw=true)

# Tech Stack Used

For our project, we are going to use the following tech stack: 

## Frontend

1. [Typescript](https://www.typescriptlang.org/)
2. [React Native](https://reactnative.dev/)
3. [Expo Framework](https://expo.dev/)
4. [React Native Reusables UI Library](https://rnr-docs.vercel.app/getting-started/introduction/)
5. [Vite for easy setup/build](https://vite.dev/)

## Backend

1. [Node.js](https://nodejs.org/en)
2. [Firebase](https://firebase.google.com/)
3. [Google Cloud](https://cloud.google.com/)
4. [Firebase GenKit](https://firebase.google.com/docs/genkit)
5. [OpenAI API](https://platform.openai.com/docs/overview)

## DevOps

1. [GitHub Actions](https://github.com/features/actions)

# Detailed Project Structure

## Components

1. **Core**
 - [Node.js](https://nodejs.org/en)
 - [Expo CLI](https://expo.dev/)
 - Firebase CLI
 - Emulators
2. **Project Setup**
  - **Turborepo**: `monorepo` tool for managing multiple `js/ts` projects.
  - **Firebase services**:
    - **Auth**: For user authentication.
    - **Firestore**: For data storage.
    - **Functions**: For server-side logic.
    - **GenKit**: For AI-driven logic.
  - **Biome.js**: For linting and code formatting.
  - **Google Cloud Platform**: APIs for speech-to-text and other services.

# Repository Structure

```bash
├── .firebaserc  
├── .gitignore  
├── .turbo  
│   └── daemon  
├── Documentation  
│   └── README.md  
├── README.md  
├── biome.json  
├── firebase.json  
├── firestore.indexes.json  
├── package.json  
├── turbo.json  
├── apps  
│   ├── flows  
│   │   ├── package.json  
│   │   └── vite.config.ts  
│   ├── functions  
│   │   ├── package.json  
│   │   └── vite.config.ts  
│   └── mobile  
│       ├── App.tsx  
│       ├── app.json  
│       ├── global.css  
│       ├── metro.config.js  
│       └── tailwind.config.js  
├── Deliverables  
│   ├── README.md  
│   └── sprint-01  
│       ├── feature-board.tsv  
│       └── readme.md  
└── .github  
    └── ISSUE_TEMPLATE  
        ├── bug_report.md  
        └── feature_request.md  
```
