# Succes Criteria:

## ✔️ Register User:

- **Objective:** The client can register their account into the Willster app.

- **Success Criteria:** The client account is created successfully in the firestore data base with their email and hashed password.

## ✔️ Log In:

- **Objective:** The client can enter in their created account with their email and password, in case of entering any incorrect field error messages will show.

- **Success Criteria:** The client can access to their account in the Willster with their email and password.

## ✔️ Password recovery:

- **Objective:** In case the client forgot their password, an email will be send so he can change their password.

- **Success Criteria:** The client will successfully change their password and can access the app with their new password.

## ✔️ Edit Profile:

- **Objective:** Allow the client to update personal information such as name, profile picture, and study preferences.

- **Success Criteria:** Changes made by the client are successfully updated and stored in Firestore, and reflected immediately in the app.

## ✔️ Notes scanner:

- **Objective:** Enable the client to scan handwritten or printed notes using the camera to extract text.

- **Success Criteria:** The scanner correctly extracts legible text from the image using OCR and displays it in an editable format.

## ✔️ Notes upload:

- **Objective:** Allow the client to upload documents or images as study materials.

- **Success Criteria:** Files are uploaded successfully and stored in Firebase Storage, and metadata is saved in Firestore for retrieval.

## ✔️ Summary generation:

- **Objective:** Let the client generate a short summary of a scanned note or uploaded text using AI.

- **Success Criteria:** The system successfully generates and displays a concise and coherent summary using the Gemini API.

## ✔️ Memory Matching:

- **Objective:** Provide a flashcard-style memory matching game to reinforce concepts visually.

- **Success Criteria:** The game functions smoothly, matching pairs are detected correctly, and a score or feedback is shown upon completion.

## ✔️ Thematic hangman:

- **Objective:** Offer a classic hangman game based on selected study topics to reinforce vocabulary.

- **Success Criteria:** Words are selected from relevant study topics, and the game logic accurately processes guesses and ends with win/loss feedback.

## ✔️ Hangman hints:

- **Objective:** Help users with difficult hangman words by offering context-based hints from the AI.

- **Success Criteria:** Hints are generated correctly using Gemini API and are relevant to the current word/topic.

## ✔️ Kahoot style questionnaire: 

- **Objective:** Enable the client to test their knowledge through a timed, multiple-choice quiz format similar to Kahoot.

- **Success Criteria:** Questions are loaded correctly, user answers are stored and scored in real-time, and results are shown at the end.

## ✔️ Answer review:

- **Objective:** Allow the client to review their answers from questionnaires or quizzes and get explanations.

- **Success Criteria:** Each question displays the selected answer, correct answer, and optionally, an AI-generated explanation when available.

## ✔️ Study reminder session:

- **Objective:** Notify clients about upcoming study sessions, exams, or pending tasks.

- **Success Criteria:** Notifications are sent on time via Firebase Cloud Messaging, and are based on the client’s schedule/preferences.

## ✔️ UI personalization:

- **Objective:** Enable the client to customize the look and feel of the app (themes and font size).

- **Success Criteria:** UI preferences are saved and applied instantly across the app and persist across sessions.

# User Stories:

https://trello.com/invite/b/680fd943d3b697d9ee433b07/ATTI5852e81d3e019cebdeeb7046dee213475CDB4363/hu-willster

# Requirements

## ✅ Functional Requirements

| ID   | Requirement                     | Description                                                                 |
|------|---------------------------------|-----------------------------------------------------------------------------|
| FR1  | User Registration and Login     | Users can register, log in, and recover their password via email.          |
| FR2  | Edit Profile                    | Users can update their profile information and preferences.                |
| FR3  | Note Scanner                    | Users can scan handwritten notes and extract text with OCR.                |
| FR4  | Note Upload                     | Users can upload images or files as study material.                        |
| FR5  | AI Summary Generation           | Users can generate summaries from notes using Gemini API.                  |
| FR6  | Memory Matching Game            | Users can play a flashcard-style game based on their notes.                |
| FR7  | Thematic Hangman                | Users can play hangman based on selected study topics.                     |
| FR8  | Hangman Hints                   | Hints are generated by AI to help users during hangman games.              |
| FR9  | Kahoot-style Quiz               | Users can complete quizzes and get instant feedback.                       |
| FR10 | Answer Review                   | Users can review their quiz answers with correct/incorrect feedback.       |
| FR11 | Study Session Reminder          | The app sends reminders for scheduled study sessions.                      |
| FR12 | UI Personalization              | Users can customize themes, fonts, and layout preferences.                 |

---

## 🛠️ Non-Functional Requirements

| ID   | Requirement      | Description                                                                 |
|------|------------------|-----------------------------------------------------------------------------|
| NFR1 | Performance       | The app loads in under 2 seconds and AI functions respond in under 5 seconds. |
| NFR2 | Security          | Passwords are hashed and all data is encrypted in transit and at rest.     |
| NFR3 | Reliability       | The app handles poor connectivity and retries failed requests.             |
| NFR4 | Scalability       | The backend must support at least 10,000 concurrent users.                 |
| NFR5 | Compatibility     | Runs on Android 10+ and iOS 13+ devices.                                   |
| NFR6 | Maintainability   | Clean architecture and comments enable easy updates and fixes.             |
| NFR7 | Localization      | The app supports English and Spanish.                                      |
| NFR8 | Offline Mode      | Users can access previously saved content without internet (optional).     |


# Constraints

| ID   | Constraint Type   | Description                                                                 |
|------|-------------------|-----------------------------------------------------------------------------|
| C1   | Technical          | The app must use Firebase (Firestore, Auth, Storage) as the backend.        |
| C2   | Technical          | AI features must use the Gemini API provided by Google.                     |
| C3   | Technical          | The mobile app must be developed using React Native and Expo.               |
| C4   | Platform           | The app must run on both Android (10+) and iOS (13+).                       |
| C5   | Performance        | Image scanning and AI summaries must return results within 5 seconds.       |
| C6   | Legal              | User data must comply with data protection laws (e.g., GDPR, Habeas Data).  |
| C7   | Time               | The MVP (Minimum Viable Product) must be completed within the semester.     |
| C8   | Resource           | The development team is limited to students working part-time.           |
| C9   | UI/UX              | The app must use accessible colors and fonts (WCAG 2.1 compliance).         |
| C10  | Connectivity       | Core features (login, sync, AI) require internet connection.                |

# Assumptions

| ID   | Assumption Type   | Description                                                                 |
|------|-------------------|-----------------------------------------------------------------------------|
| A1   | Technical          | Firebase services (Auth, Firestore, Storage) will remain available and stable. |
| A2   | Technical          | The Gemini API will respond within acceptable time for AI summaries.       |
| A3   | User Behavior      | Users have basic digital literacy to scan notes, log in, and navigate the app. |
| A4   | Connectivity       | Users will have internet access when using features that require AI or sync. |
| A5   | Development        | The development team will follow the planned timeline and deliver the MVP. |
| A6   | Platform Support   | Expo and React Native will maintain compatibility with Android/iOS versions required. |
| A7   | Data Input         | Uploaded or scanned notes will be legible enough for OCR and AI processing. |
| A8   | Academic Context   | The app will be evaluated in a university context and not launched to public stores during this phase. |

# Risks:

| ID   | Risk Description                                      | Probability | Impact | Mitigation Strategy                                                   |
|------|--------------------------------------------------------|-------------|--------|------------------------------------------------------------------------|
| R1   | Gemini API rate limits or pricing changes              | Medium      | High   | Monitor Gemini’s usage policies; reduce dependency by limiting API calls to essential actions only. |
| R2   | Firebase service outage or misconfiguration            | Low         | High   | Implement error handling; consider offline access for critical features. |
| R3   | Poor OCR results from scanned notes                    | Medium      | Medium | Advise users to scan in good lighting; allow users to edit scanned text. |
| R4   | Feature creep (too many new features added)            | High        | High   | Define a clear MVP scope; prioritize core features and track changes. |
| R5   | Team members running out of time                       | Medium      | High   | Plan with realistic timelines; assign tasks weekly and monitor progress. |
| R6   | Low user participation during testing                  | Medium      | Medium | Invite testers early; use dummy data for simulations if needed.        |
| R7   | Integration issues between modules (OCR, AI, UI, etc.) | Medium      | High   | Conduct modular testing; ensure clear technical documentation.         |
| R8   | Changes in professor or evaluator requirements         | Low         | Medium | Document decisions and share progress regularly for early feedback.    |

# Project Dependencies

| ID   | Dependency             | Type            | Purpose / Usage                                                  | Notes / Risk if Fails                                         |
|------|------------------------|------------------|-------------------------------------------------------------------|---------------------------------------------------------------|
| D1   | Firebase (Auth, Firestore, Storage) | Backend Service   | Handles user authentication, stores data, and manages media.      | Critical service; offline mode partially mitigates failure.  |
| D2   | Gemini API             | AI API           | Used to generate text summaries and hints from notes.             | Limited by quotas or billing; fallback is manual summarization. |
| D3   | Expo + React Native    | Framework        | Core platform to build and run the cross-platform mobile app.     | Development blocked if Expo has breaking changes.            |
| D4   | Expo Camera & Media Library | Library        | Used for scanning and uploading note images.                      | Alternative libraries available if unsupported.              |
| D5   | React Navigation       | Library          | Manages screen transitions and navigation flow.                   | Easy to replace if versioning causes issues.                 |
| D6   | Google Fonts / Icons   | Asset Service    | Provides UI consistency and user-friendly design.                 | Not critical; fallback to system fonts.                      |
| D7   | GitHub + Git           | DevOps Tooling   | Version control and project collaboration.                        | Risk if repos are lost; backups and cloning reduce impact.   |
| D8   | Team Availability      | Human Resource   | Required for project development, testing, and documentation.     | Team planning helps prevent bottlenecks.                     |



