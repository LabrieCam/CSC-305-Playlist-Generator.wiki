Welcome to the CSC-305-Playlist-Generator wiki! Here are the requirements for the project Wiki:

Creating a Wiki

Navigate to Your Repository: Go to your GitHub repository where you want to create the documentation.
Access the Wiki Tab: Click on the "Wiki" tab at the top of your repository.
Create the First Page: If it's your first time, GitHub will prompt you to create the first page of your Wiki. Click "Create the first page."
Outline and Titles: Start by creating a clear structure using the outline you developed. Create separate pages for different sections like "Requirements," "Architecture," "User Guides," etc.
Page Links: Use Markdown to link between pages for easy navigation. For example:  [Architecture](https://github.com/your-repo/wiki/Architecture)
Adding Content

Write clear, concise content for each page, using plain language and avoiding unnecessary jargon. Use generative AI to help refine each section. Upload images, flowcharts, and screenshots to the Wiki. Use Markdown to embed these visuals. 

Follow this 305Soft Wiki outline:

A. Overview

Project name:
Purpose: Provide a high-level overview of the project, including its goals and objectives.
Brief description:
Main features:
Technologies used (e.g., Dart/Flutter, FlutterFlow, Firestore, Firebase):
B. Architecture

Purpose: Detail the structure and components of the app, both frontend and backend.
Architecture Diagram. Visual representation of the system architecture, showing the interaction between different components.
Frontend Architecture. Overview of the frontend structure, major components, and libraries used.
Backend Architecture.  Overview of the backend structure, including the server, database, and third-party services.
C. UX Flow

Purpose: Describe the user experience flow, including the navigation and interaction within the app.
Wireframes: Visual sketches of each app screen.
App Screen Flow: Flowchart showing the sequence of user interactions and transitions between screens.
D. Database Schema

Purpose: Detail the structure of the Firestore database used in the app.
Database Diagram. Visual representation of the collections and documents.
Collections and Documents. Description of each collection and the structure of its documents.
Fields and Data Types. Details of the fields within each document, including data types and any relationships between collections.
JSON Schema. 305Soft standard JSON schema
E. Metrics

Metrics description - HEART framework
Metrics collection (formerly METRICS.md)
F. API Documentation

Purpose: Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats.
API Endpoints: List of API endpoints with descriptions of their purpose.
Request and Response Formats: Details of the expected request and response formats, including headers, parameters, and body content. If JSON is used, then provide the JSON schema.
Authentication: Description of any authentication mechanisms used (e.g. API keys and how they are managed).
G. Backend Services

Purpose: Detail the configuration and usage of various services integrated into the app.
Authentication. Configuration and usage of Authentication, including the authentication method(s) used (e.g. email/password, Google, Facebook, etc) any custom rules or integrations
Cloud Functions.  Overview of Cloud Functions used, their triggers, code, code documentation, and deployment
Database Security. Describe database security rules and how/where they are set.
Metrics/Analytics.  Describe how all metrics are collected referring to specific services on the backend (e.g. Firebase Analytics).
Remote Configuration. If Remote Configuration is used with your app, then describe the configurations controlled by it and the typical instances in which a component would be updated.
Track Documentation Changes

GitHub Wikis use Git under the hood, so every change you make to your documentation is recorded in the commit history. This helps track changes over time and understand the evolution of the documentation. You can review past changes and revert to previous versions if needed. This is useful for maintaining the accuracy and relevance of your documentation.



Real Examples

[Hystrix (uses GitHub Wiki for Developer Documentation)](https://github.com/Netflix/Hystrix/wiki)
Hystrix uses 13 main pages for its wiki section, and each has its own sub-pages for different questions or discussions.
[NullAway (uses GitHub Wiki for Developer Documentation)](https://github.com/uber/NullAway/wiki)
Review all links on the wiki; the How NullAway Works
[Flutter Architecture (uses its own website for Developer Documentation)](https://docs.flutter.dev/resources/architectural-overview)
Although not implemented as a GitHub Wiki, it is well-written developer documentation.
