# AI Trivia Battle

An AI-powered browser-based trivia game that connects a static HTML frontend to **n8n**, **OpenAI**, and **Google Sheets**.  
Players answer dynamically generated questions and receive personalized feedback based on their past performance.

---

## Highlights

- **AI-Generated Questions** – Each round is powered by OpenAI, creating unique trivia questions and multiple-choice answers.  
- **Seamless Flow** – The HTML frontend communicates directly with n8n webhooks for question generation and score submission.  
- **Smart Feedback** – After the game, n8n uses Google Sheets data and OpenAI to generate personalized comments for each player.  
- **Single File Frontend** – No external scripts or styles; everything is contained within one static `trivia.html`.  
- **Extensible Design** – Future support for leaderboards, Telegram bots, and adjustable difficulty levels.

---

## How It Works

1. **Player Accesses the Game**  
   The player opens `trivia.html` hosted on the server.

2. **Start Game**  
   When the player clicks “Start Game,” the browser sends a POST request to:  
   `https://testmyn8n.duckdns.org/webhook/get-questions`  
   n8n uses OpenAI to generate trivia questions in JSON format and sends them back.

   Example response:
   ```json
   [
     {
       "question": "What is the capital of France?",
       "choices": ["Paris", "Rome", "Madrid", "Berlin"],
       "answer": 0
     }
   ]
   ```

3. **Answering Questions**  
   The browser displays each question, tracks answers, and tallies the score locally.

4. **Game Over**  
   Once all questions are answered, the score is sent via POST to:  
   `https://testmyn8n.duckdns.org/webhook/save-score`

   Example payload:
   ```json
   {
     "player": "Angelique",
     "score": 4,
     "total": 5,
     "date": "2025-10-25T03:20:00Z"
   }
   ```

5. **Score Saving and Feedback**  
   n8n appends the score to a Google Sheet, retrieves player history, and uses OpenAI to generate short feedback.

   Example response:
   ```json
   {
     "feedback": "Nice work, Angelique! You're improving with every round."
   }
   ```

6. **Display Feedback**  
   The browser displays the feedback message on the page.

---

## Data Flow

```
Player (trivia.html)
   │
   ├── POST /webhook/get-questions → n8n → OpenAI → Return Questions
   │
   └── POST /webhook/save-score → n8n → Google Sheets + OpenAI → Return Feedback
```

---

## Folder Structure

```
ai-trivia-battle/
│
├── trivia.html            ← single static HTML file (contains all CSS & JS)
│
└── /n8n/
    ├── get-questions.json  ← workflow for generating questions
    └── save-score.json     ← workflow for saving scores and creating feedback
```

---

## Stack

- **Frontend:** Static HTML (embedded JS + CSS)
- **Automation:** n8n workflows
- **AI Engine:** OpenAI (question and feedback generation)
- **Database:** Google Sheets
- **Hosting:** DigitalOcean (DuckDNS subdomain)

---

## Future Enhancements

- Leaderboard showing top scores from Google Sheets  
- Telegram bot integration for sharing results  
- Dynamic difficulty levels and category selection  

---

## Author

Developed by **Angelique Acuna**  
Powered by **n8n**, **OpenAI**, and **Google Sheets**
