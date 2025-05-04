# Succes Criteria:

## Register User:

- **Objective:** The client can register their account into the Willster app.

- **Success Criteria:** The client account is created successfully in the firestore data base with their email and hashed password.

## Log In:

- **Objective:** The client can enter in their created account with their email and password, in case of entering any incorrect field error messages will show.

- **Success Criteria:** The client can access to their account in the Willster with their email and password.

## Password recovery:

- **Objective:** In case the client forgot their password, an email will be send so he can change their password.

- **Success Criteria:** The client will successfully change their password and can access the app with their new password.

## Edit Profile:

- **Objective:** Allow the client to update personal information such as name, profile picture, and study preferences.

- **Success Criteria:** Changes made by the client are successfully updated and stored in Firestore, and reflected immediately in the app.

## Notes scanner:

- **Objective:** Enable the client to scan handwritten or printed notes using the camera to extract text.

- **Success Criteria:** The scanner correctly extracts legible text from the image using OCR and displays it in an editable format.

## Notes upload:

- **Objective:** Allow the client to upload documents or images as study materials.

- **Success Criteria:** Files are uploaded successfully and stored in Firebase Storage, and metadata is saved in Firestore for retrieval.

## Summary generation:

- **Objective:** Let the client generate a short summary of a scanned note or uploaded text using AI.

- **Success Criteria:** The system successfully generates and displays a concise and coherent summary using the Gemini API.

## Memory Matching:

- **Objective:** Provide a flashcard-style memory matching game to reinforce concepts visually.

- **Success Criteria:** The game functions smoothly, matching pairs are detected correctly, and a score or feedback is shown upon completion.

## Thematic hangman:

- **Objective:** Offer a classic hangman game based on selected study topics to reinforce vocabulary.

- **Success Criteria:** Words are selected from relevant study topics, and the game logic accurately processes guesses and ends with win/loss feedback.

## Hangman hints:

- **Objective:** Help users with difficult hangman words by offering context-based hints from the AI.

- **Success Criteria:** Hints are generated correctly using Gemini API and are relevant to the current word/topic.

## Kahoot style questionnaire: 

- **Objective:** Enable the client to test their knowledge through a timed, multiple-choice quiz format similar to Kahoot.

- **Success Criteria:** Questions are loaded correctly, user answers are stored and scored in real-time, and results are shown at the end.

## Answer review:

- **Objective:** Allow the client to review their answers from questionnaires or quizzes and get explanations.

- **Success Criteria:** Each question displays the selected answer, correct answer, and optionally, an AI-generated explanation when available.

## Study reminder session:

- **Objective:** Notify clients about upcoming study sessions, exams, or pending tasks.

- **Success Criteria:** Notifications are sent on time via Firebase Cloud Messaging, and are based on the client’s schedule/preferences.

## UI personalization:

- **Objective:** Enable the client to customize the look and feel of the app (themes and font size).

- **Success Criteria:** UI preferences are saved and applied instantly across the app and persist across sessions.

# User Stories:

https://trello.com/invite/b/680fd943d3b697d9ee433b07/ATTI5852e81d3e019cebdeeb7046dee213475CDB4363/hu-willster

# Requirements

# Constraints:

# Risks:


