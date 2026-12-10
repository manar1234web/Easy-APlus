# EasyA+ — Study Assistant

EasyA+ is a study assistant platform designed to help students improve time management, concentration, and long-term retention by combining evidence-based learning strategies into one unified experience—reducing passive cramming, stress, and burnout.

## Key Features
- **Pomodoro Timer:** Structured focus and break sessions (including 25:00 focus mode, short break, and long break) to boost concentration.
- **Flashcards & Spaced Repetition:** Interactive question-and-answer cards with self-rating (**Bad**, **Ok**, **Good**, **Perfect**) to support active recall and spaced review.
- **AI Quizzes:** Customizable chapter quizzes (5, 10, or 15 questions) to test understanding and reinforce memory.
- **AI Summary:** Automated chapter summarization from uploaded study files (such as PDF) for quick concept review.
- **Courses & Progress Tracking:** Organize courses, chapters, and files while tracking study progress.

## Database Design (ER Diagram)

<details>
<summary>Click to expand or collapse the EasyA+ Entity-Relationship Diagram</summary>

Models core entities and relationships including `User`, `STUDY_FILE`, `FILE_SUMMARY`, `FLASHCARD_DECK`, `POMODORO_SESSION`, `QUIZ`, `QUIZ_QUESTION`, `QUIZ_OPTION`, `QUIZ_ATTEMPT`, `QUIZ_ATTEMPT_ANSWER`, and `PROGRESS_SNAPSHOT`.

![EasyA+ ER Diagram](er%20digram%20easy%20a+.png)

</details>

## Database Sample Data & Records

<details>
<summary>Click to expand or collapse Database Sample Data Tables (Users, Decks, Flashcards, Deck Mapping, Spaced Review, Quizzes & Pomodoro Sessions)</summary>

* **Users Records (`user_id`, `username`, `email`, `password`, `created_at`):**
  ![Users Records](jpg.%D8%AC%D8%AF%D9%88%D9%84%20%D8%A7%D8%AF%D8%AE%D8%A7%D9%84%20%D8%A7%D9%84%D9%85%D8%B3%D8%AA%D8%AE%D8%AF%D9%85)

* **Study Decks Records (`deck_id`, `user_id`, `deck_name`, `created_at`):**
  ![Study Decks Records](jpg.%D8%A7%D9%86%D8%B4%D8%A7%D8%A1%20%D9%85%D9%85%D9%84%D9%81%D8%A7%D8%AA%20%D9%84%D8%AA%D8%B7%D8%A8%D9%8A%D9%82%20%D8%A7%D9%84%D8%A7%D8%B3%D8%AA%D8%B1%D8%A7%D8%AA%D8%AC%D9%8A%D8%A7%D8%AA)

* **Flashcards Records (`card_id`, `user_id`, `question`, `answer`, `created_at`):**
  ![Flashcards Records](jpg.%D8%A7%D8%AF%D8%AE%D8%A7%D9%84%20%D8%A7%D9%84%D8%A8%D8%B7%D8%A7%D9%82%D8%A7%D8%AA%20%D8%A7%D9%84%D8%AA%D8%B9%D9%84%D9%8A%D9%85%D9%8A%D8%A9)

* **Deck-to-Card Mapping Records (`id`, `deck_id`, `card_id`):**
  ![Deck-to-Card Mapping](jpg.%D8%B1%D8%A8%D8%B7%20%D8%A7%D9%84%D8%A8%D8%B7%D8%A7%D9%82%D8%A7%D8%AA%20%D8%A8%D9%85%D8%AC%D9%85%D9%88%D8%B9%D8%AA%D9%87%D8%A7)

* **Spaced Repetition Schedule Records (`review_id`, `user_id`, `card_id`, `next_review_date`, `difficulty`, `last_review_date`):**
  ![Spaced Repetition Schedule](jpg.%D8%A7%D8%AF%D8%AE%D8%A7%D9%84%20%D8%A8%D9%8A%D8%A7%D9%86%D8%A7%D8%AA%20%D8%AC%D8%AF%D9%88%D9%84%D8%A9%20%D9%84%D9%84%D9%85%D8%B1%D8%A7%D8%AC%D8%B9%D8%A9)

* **Quiz Attempts & Scores Records (`quiz_id`, `user_id`, `quiz_date`, `score`, `total_questions`, `completed`):**
  ![Quiz Attempts Records](jpg.%D8%A7%D9%84%D9%83%D9%88%D9%8A%D8%B2)

* **Pomodoro Sessions Records (`session_id`, `user_id`, `duration`, `session_date`, `status`):**
  ![Pomodoro Sessions Records](jpg.%D8%AA%D9%82%D9%86%D9%8A%D8%A9%20%D8%A7%D9%84%D8%A8%D9%88%D9%85%D9%88%D8%AF%D9%88%D8%B1)

</details>

## Project Timeline & Gantt Chart

<details>
<summary>Click to expand or collapse the Project Schedule, Gantt Chart & Task Table (Deadline: 16/12/2025)</summary>

### Gantt Chart Timeline
![EasyA+ Gantt Chart](guntt%20chart%20Deadline.jpg)

### Task Schedule Breakdown
![EasyA+ Gantt Chart Task Table](%D8%AC%D8%AF%D9%88%D9%84%20guntt%20chart.jpg)

| Task ID | Task Description | Start Date | End Date | Duration (Days) |
| :---: | :--- | :---: | :---: | :---: |
| **A** | Problem Definition | 09-Sep | 13-Sep | 4 |
| **B** | Objective Definition | 14-Sep | 18-Sep | 4 |
| **C** | Expected Outcome | 19-Sep | 20-Sep | 1 |
| **D** | Scope of the Project | 20-Sep | 21-Sep | 1 |
| **E** | Analysis | 21-Sep | 02-Oct | 11 |
| **F** | Work Plan | 03-Oct | 07-Oct | 4 |
| **G** | Functional Requirements | 08-Oct | 22-Oct | 14 |
| **H** | Non-Functional Requirements | 23-Oct | 06-Nov | 14 |
| **I** | Use Case Descriptions | 07-Nov | 13-Nov | 6 |
| **J** | ER Diagram | 14-Nov | 20-Nov | 6 |
| **K** | Design Strategies | 21-Nov | 27-Nov | 6 |

</details>

## Interface Preview

| Sign In | My Courses | Course Selected |
| :---: | :---: | :---: |
| ![Sign In](login.jpeg) | ![My Courses](courses-dashboard.jpeg) | ![Course Selected](courses-dashboard-selected.jpeg) |

| Course & Chapters | Flashcards Selected | Pomodoro Selected |
| :---: | :---: | :---: |
| ![Course Chapters](course-chapters-overview.jpeg) | ![Flashcards Selected](course-flashcards-selected.jpeg) | ![Pomodoro Selected](course-pomodoro-selected.jpeg) |

| Quiz Selected | Summary Selected | Flashcards (Question) |
| :---: | :---: | :---: |
| ![Quiz Selected](course-quiz-selected.jpeg) | ![Summary Selected](course-summary-selected.jpeg) | ![Flashcards Question](flashcards-question.jpeg) |

| Flashcards (Answer & Rating) | Pomodoro Timer | AI Quiz Setup |
| :---: | :---: | :---: |
| ![Flashcards Answer](flashcards-answer-rating.jpeg) | ![Pomodoro Timer](pomodoro-timer.jpeg) | ![Quiz Setup](quiz-setup.jpeg) |

| AI Summary | | |
| :---: | :---: | :---: |
| ![AI Summary](ai-summary-generate.jpeg) | | |

## Try the Prototype (Scan QR Code)
Scan the QR code below to open and experience the **EasyA+** prototype directly:

![EasyA+ QR Code](EasyA+.png)

## Team Members
- Abrar Ibrahim
- Elan Almajmaj
- Manar Alsubaihi
- Noor Alwakel
