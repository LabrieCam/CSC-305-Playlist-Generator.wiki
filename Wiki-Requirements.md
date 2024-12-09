# AMPL.FY (Playlist Generator)
## A. Overview

### Project Name: AMPL.FY

### Purpose:
The goal of AMPL.FY is to generate and import custom playlists to Spotify based on user prompts. By combining OpenAI's capabilities with Spotify's music catalog, AMPL.FY offers an easy, prompt-driven way to create playlists tailored to any mood or theme.

### Brief Description:
AMPL.FY allows users to enter prompts that guide the app in generating song lists. Using OpenAI, AMPL.FY interprets the prompt to create a curated playlist of songs, identified by unique Spotify IDs. The playlist is created within the app and then uploaded to Spotify, allowing users to enjoy their custom mixes seamlessly.

### Main Features:

**Spotify Integration:** Playlists are uploaded directly to Spotify.
**OpenAI Integration:** AI-powered song recommendations based on user prompts.
**Daily Playlist Generation:** Users can access a new playlist every day based on varied prompts.
**Saved Playlists:** Store playlists within the app for easy access.
**User Profile:** Users can create a profile that includes a birthday field, profile picture options, and toggles for explicit and copyright-protected content.

### Technologies Used:

**Frontend:** FlutterFlow, for app and UI development.
**Backend:** Firebase, handling data storage and user authentication.

## B. Architecture

### Purpose:
This section outlines the app's architecture, detailing the frontend and backend structure and how the different components interact.

### Architecture Diagram:
To be included: A visual diagram showing the interaction between the frontend (user interface on FlutterFlow), backend (Firebase for data storage and management), and third-party integrations (OpenAI for song selection and Spotify for playlist uploading).

### Frontend Architecture:
The frontend, built with FlutterFlow, includes:

- A User Interface layer, managing prompts, playlist display, and user profile customization.
- State Management components to handle playlist generation and storage.

### Backend Architecture:
The backend, powered by Firebase, includes:

- **User Authentication**: Securing user profiles, including login and signup features.
- **Data Storage**: Firestore database for storing saved playlists, user preferences, and profile details.
- **External APIs**: Interfaces with OpenAI for song suggestions and Spotify for playlist creation and uploading.

## C. UX Flow

**Purpose:**
This section will describe the user flow, guiding a user from prompt entry through playlist generation and uploading to Spotify. The UX flow will cover main interactions, including:

- **Prompt Entry**: Users enter a prompt that reflects their desired playlist theme or mood.
- **Playlist Generation**: The app uses OpenAI to create a song list based on the prompt.
- **Playlist Display and Editing**: Users view and customize the generated playlist in the app.
- **Playlist Upload**: Users save and upload the playlist to Spotify.
- **Profile Management**: Users manage their profile, adjusting settings and viewing saved playlists.



## D. Database Schema

**Purpose: **  
# Database Schema

## Purpose

This document details the structure of the Firestore database used in the ampl.fy app. It provides a comprehensive overview of the collections, documents, and fields, along with their data types and relationships.

---

## Database Diagram




## Collections and Documents

### 1. `users` Collection

- **Document ID:** 
  - **Fields:**
    - `user_id`: 
    - `name`: 
    - `email`: 
    - `created_at`: 

### 2. `daily_playlists` Collection

- **Document ID:** 
  - **Fields:**
    - `daily_image`: 
    - `daily_name`: 
    - `daily_time`: 
    - `daily_url`: 
    - `user`: Reference 

### 3. `playlists` Collection

- **Document ID:** 
  - **Fields:**
    - `playlist_name`: 
    - `tracks`: 
    - `created_by`: 
    - `created_at`: 
---

## Fields and Data Types

- **`daily_image`:** 
  URL pointing to the storage location of the daily playlist image.

- **`daily_name`:** 
  The name of the daily playlist.

- **`daily_time`:** 
  The time when the daily playlist was created or last updated.

- **`daily_url`:** 
  URL linking to the daily playlist.

- **`user`:** 
  A reference to the user document associated with the daily playlist.

---

## JSON Schema

Below is the JSON schema following the 305Soft standard for the `daily_playlists` collection:


### E. Metrics

#### Metrics Description - HEART Framework

**1. Happiness: Net Promoter Score (NPS)**  
- **Process:**  
  - Periodically send NPS surveys, especially after key user interactions like playlist generation or subscription renewal.  
  - Embed surveys within the app to improve accessibility and completion rates.  

- **Scoring:**  
  - **Promoters:** Scores of 9-10  
  - **Passives:** Scores of 7-8  
  - **Detractors:** Scores of 0-6  

**2. Engagement: Playlist Revisit Rate**  
- **Metric:** Measures how often users revisit their saved playlists, indicating ongoing engagement.  
- **Target:** Achieve a **revisit rate of over 50%** of saved playlists per month.  
- **Process:**  
- Track playlist interactions using Firebase Analytics.  
- Monitor events like `playlist_opened` and `playlist_deleted`.  
- Analyze trends to understand playlist usage patterns.  

---

**3. Adoption: Onboarding Completion Rate**  
- **Metric:** Tracks new user registration and onboarding completion, indicating effective user acquisition and retention during the initial stages.  
- **Target:** **Over 80%** of users fully complete onboarding, including profile setup.  
- **Process:**  
- Track new user registrations with Firebase.  
- Monitor completion of onboarding steps using `onboarding_completed` events.  
- Analyze drop-off points to refine the onboarding experience.  

---

**4. Retention: Active User Rate**  
- **Metric:** Measures the percentage of users who return to the app consistently over time.  
- **Target:** **80% of users** return at least once a week during the first three months post-registration.  
- **Process:**  
- Use Firebase Analytics to monitor user login frequency.  
- Track interactions with key features like playlist generation and saved playlist revisits.  
- Analyze long-term usage trends to improve feature engagement.  

---

**5. Task Success Rate: Playlist Generation Success**  
- **Metric:** Evaluates how efficiently users can complete primary tasks, such as generating and saving playlists.  
- **Target:** Achieve a **task success rate of 90% or higher** within the first session.  
- **Process:**  
- Track events like `playlist_created` and `playlist_saved`.  
- Monitor error rates and identify potential usability barriers.  
- Conduct user testing to ensure intuitive design and functionality. 

#### Metrics Collection

**Tools Used:**  
- **Firebase Analytics:** Logs user events (e.g., playlist generation, revisit rate, profile completion).  
- **Firestore Database:** Stores user-specific metrics for detailed analysis.


### Firebase Events in Metrics

#### Key Events and Their Relevance
1. **`screen_view`**  
   - Tracks app screen navigation to identify popular features.  
   - Relevant for **Engagement** and **Task Success Rate**.  

2. **`OpenPlaylist_launch_u_r_l`**  
   - Logs instances where users open a playlist link.  
   - Relevant for **Playlist Revisit Rate** under **Engagement**.  

3. **`user_engagement`**  
   - Captures user activity duration in the app.  
   - Relevant for **Retention** and **Engagement**.  

4. **`D_SELECT_COMP_OpenPlaylist_ON_TAP`**  
   - Logs when users select and open a specific playlist.  
   - Relevant for **Playlist Revisit Rate** and **Task Success Rate**.  

5. **`session_start`**  
   - Tracks when a session starts.  
   - Relevant for **Retention** and DAU tracking.  

6. **`SAVED_PLAYLISTS_savedPlaylists_ON_INIT_S`**  
   - Tracks when saved playlists are initialized or displayed.  
   - Relevant for **Engagement** and **Task Success Rate**.  

7. **`SIGN_OUT`**  
   - Logs user logouts.  
   - Provides insights into user dissatisfaction or session trends.  

8. **`GOLDEN_COMPLETE_PAGE_viewPlaylist_ON_TAP`**  
   - Tracks user interactions with the playlist view page.  
   - Relevant for **Engagement** and **Task Success Rate**.  

---

#### How Events Relate to Metrics
| **Metric**              | **Firebase Events Used**                                         | **Purpose**                                                                                                                                           |
|--------------------------|------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Happiness (NPS)**      | -                                                              | Collected through surveys, not directly tied to Firebase events.                                                                                      |
| **Engagement**           | `OpenPlaylist_launch_u_r_l`, `user_engagement`, `D_SELECT_COMP_OpenPlaylist_ON_TAP` | Tracks user interaction with playlists and their ongoing engagement.                                                                                  |
| **Adoption**             | `session_start`, `SAVED_PLAYLISTS_savedPlaylists_ON_INIT_S`    | Measures new user registrations and onboarding process completion.                                                                                    |
| **Retention**            | `session_start`, `SIGN_OUT`                                    | Tracks user return rates and session activity over time.                                                                                              |
| **Task Success Rate**    | `D_SELECT_COMP_OpenPlaylist_ON_TAP`, `GOLDEN_COMPLETE_PAGE_viewPlaylist_ON_TAP` | Monitors how effectively users interact with and complete playlist-related tasks, such as creating, saving, and revisiting playlists.                 |

#### Visualization
Firebase Analytics dashboards can be used to visualize the frequency of these events, identify patterns in user behavior, and refine features based on user engagement insights.


### F. API Documentation

#### Purpose
This section documents the Web APIs and Cloud Functions used in the app, including endpoints, request methods, data formats, and authentication mechanisms.

---

#### API Endpoints

1. **`/login`**
   - **Method:** `GET`
   - **Description:** Redirects users to Spotify's login page for OAuth authentication.
   - **Response:** Redirects to Spotify's authorization page with the required scopes.
   - **Authentication:** Not required.

2. **`/callback`**
   - **Method:** `GET`
   - **Description:** Spotify's OAuth callback endpoint for exchanging authorization code for access and refresh tokens.
   - **Request Parameters:**
     - `code` (Query String): The authorization code from Spotify.
   - **Response:**
     ```json
     {
       "access_token": "<ACCESS_TOKEN>",
       "refresh_token": "<REFRESH_TOKEN>"
     }
     ```
   - **Authentication:** Required; uses the authorization code.

3. **`/refreshToken`**
   - **Method:** `GET`
   - **Description:** Refreshes the Spotify access token using the refresh token.
   - **Request Parameters:**
     - `refreshToken` (Query String): The user's refresh token.
   - **Response:**
     ```json
     {
       "access_token": "<NEW_ACCESS_TOKEN>",
       "expires_in": 3600
     }
     ```
   - **Authentication:** Required; uses the refresh token.

4. **`/generateDailyPlaylist`**
   - **Method:** `GET`
   - **Description:** Generates a daily playlist for a given genre.
   - **Request Parameters:**
     - `genre` (Query String): The music genre for the playlist (e.g., "pop").
     - `accessToken` (Query String): The Spotify access token.
     - `filterExplicit` (Query String, optional): `true` or `false` to filter explicit songs.
   - **Response:**
     ```json
     {
       "playlistLink": "https://open.spotify.com/playlist/<PLAYLIST_ID>"
     }
     ```
   - **Authentication:** Required; uses the Spotify access token.

5. **`/AIPlaylist`**
   - **Method:** `GET`
   - **Description:** Generates an AI-curated playlist based on a genre or mood.
   - **Request Parameters:**
     - `genreOrMood` (Query String): The mood or genre for the playlist (e.g., "chill").
     - `accessToken` (Query String): The Spotify access token.
     - `filterExplicit` (Query String, optional): `true` or `false` to filter explicit songs.
   - **Response:**
     ```json
     {
       "playlistLink": "https://open.spotify.com/playlist/<PLAYLIST_ID>"
     }
     ```
   - **Authentication:** Required; uses the Spotify access token.

---

#### Request and Response Formats

- **Headers:**
  - `Authorization`: Bearer token for Spotify access token.
  - `Content-Type`: `application/json` for POST requests.

- **Request Body Example (`POST` requests):**
  ```json
  {
    "genreOrMood": "chill",
    "filterExplicit": true
  }



### G. Backend Services

#### Purpose
This section outlines the backend services integrated into the app, including authentication methods, cloud functions, database security, metrics collection, and remote configuration.

---

#### Authentication

- **Configuration:**
  - The app uses **Spotify OAuth 2.0** for user authentication.
  - Access tokens and refresh tokens are securely retrieved and used to authenticate API requests to Spotify.
  - Users are redirected to Spotify’s login page, where they grant the app permissions to create and manage playlists.

- **Authentication Flow:**
  1. The `/login` endpoint redirects users to Spotify's authorization page.
  2. After successful login, Spotify redirects the user to the `/callback` endpoint with an authorization code.
  3. The app exchanges the code for an access token and refresh token.
  4. The refresh token is used to retrieve new access tokens when the current one expires.

- **Custom Integrations:**
  - OpenAI API integration requires an API key passed in the `Authorization` header.
  - Tokens and sensitive keys are stored securely in environment variables.

---

#### Cloud Functions

- **Overview:**
  The app uses several Cloud Functions deployed via Firebase Functions to handle backend operations. Each function has a specific trigger and is optimized for its purpose.

- **Functions Used:**

  1. **`/login`:**
     - **Trigger:** HTTP GET request.
     - **Purpose:** Redirects users to Spotify's login page for OAuth authentication.

  2. **`/callback`:**
     - **Trigger:** HTTP GET request.
     - **Purpose:** Handles the OAuth callback, exchanging the authorization code for an access token and refresh token.

  3. **`/refreshToken`:**
     - **Trigger:** HTTP GET request.
     - **Purpose:** Refreshes the Spotify access token using the stored refresh token.

  4. **`/generateDailyPlaylist`:**
     - **Trigger:** HTTP GET request.
     - **Purpose:** Generates a daily playlist for a specified genre using OpenAI and Spotify APIs.

  5. **`/AIPlaylist`:**
     - **Trigger:** HTTP GET request.
     - **Purpose:** Creates an AI-curated playlist based on a genre or mood.

- **Code Documentation:**
  Each function is commented to explain its logic, parameters, and possible errors. Helper functions like `getUserProfile`, `normalizeSongData`, and `searchSpotifyForTracks` are modular and reusable.

- **Deployment:**
  - Cloud Functions are deployed using the Firebase CLI with the command:
    ```
    firebase deploy --only functions
    ```

---


***


BELOW IS THE REQUIREMENTS!!!



Welcome to the CSC-305-Playlist-Generator wiki! Here are the requirements for the project Wiki:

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
