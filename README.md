# Ticket Classifier

A Flask web application that analyzes a submitted support-ticket message and provides two lightweight signals:

- **Priority estimate:** A rule-based classification using urgency-related keywords.
- **Sentiment analysis:** A sentiment score and positive, neutral, and negative breakdown produced by VADER.

The project demonstrates a simple NLP-assisted workflow for inspecting incoming support requests. It is a prototype, not an automated production ticket-routing system.

## Features

- Browser-based support-ticket submission form.
- Text preprocessing with spaCy: stop-word and punctuation filtering, lemmatization, and lowercasing.
- Rule-based priority levels:
  - **High:** More than one urgent keyword is detected.
  - **Medium:** Exactly one urgent keyword is detected.
  - **Low:** No urgent keywords are detected.
- VADER sentiment polarity score and component scores.
- Results displayed in the web interface after submission.

## Tech Stack

Python 3, Flask, spaCy, VADER Sentiment, Jinja2, and Bootstrap 5.

## Getting Started

### Prerequisites

- Python 3.9+

### 1. Clone the repository

```bash
git clone https://github.com/thewizlaw/ticket_classifier.git
cd ticket_classifier
```

### 2. Create a virtual environment

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows**
```powershell
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install Flask spacy vaderSentiment
python -m spacy download en_core_web_sm
```

The spaCy English model must be downloaded separately.

### 4. Start the application

```bash
python app.py
```

Open http://127.0.0.1:5000 in your browser.

## How It Works

1. A user submits a support-ticket description through the home page.
2. spaCy processes the text, removing stop words and punctuation and converting remaining tokens to lowercase lemmas.
3. The application counts matches against the configured urgency keywords: outage, down, failure, urgent, critical, immediately, unreachable, and broken.
4. The number of matches determines the High, Medium, or Low priority estimate.
5. VADER calculates sentiment polarity scores for the original ticket text.
6. The result is stored in the Flask session and displayed on the home page.

## Project Structure

```text
ticket_classifier/
├── app.py
└── templates/
    ├── base.html
    └── home.html
```

## Example

Input:

```text
The service is down and the outage is affecting our team. Please fix it immediately.
```

The message contains multiple urgency keywords, so the rule-based priority estimate will be **High**. The sentiment score is calculated separately by VADER and depends on the submitted wording.

## Limitations and Next Steps

- Priority is based on a small, fixed keyword list; it does not learn from historical tickets or understand context.
- Sentiment is not the same as urgency. A neutral-sounding outage can still be critical.
- The spaCy model is loaded inside the request handler, adding avoidable per-request overhead.
- The app uses a hard-coded Flask secret key and enables debug mode when run directly. Both must be changed before deployment.
- Add input validation, automated tests, configurable rules, persistent ticket storage, and a production deployment configuration before using this with real support data.

## Screenshots

Add a screenshot of the ticket submission form and the analysis result here.

## License

No license file is currently included in this repository.
