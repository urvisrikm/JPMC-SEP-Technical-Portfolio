# AI-Driven Security & PII Redaction Gateway

### The Project
I built this project to solve a massive problem in banking: **Data Leaks**. Instead of manually checking every document, this tool uses **Machine Learning** to "read" text and decide if it’s too sensitive to be public.

### How it works:
1.  **AI Classification:** I trained a **Naive Bayes** model using a custom NLP pipeline. It can distinguish between "Public" documents (like brochures) and "Private" documents (like salary data or merger strategies).
2.  **Auto-Redaction:** If the AI flags a document as private, a **Regex engine** immediately scans for sensitive patterns (like Social Security Numbers) and scrubs them before they can be leaked.

### Tech Stack:
*   **Scikit-Learn:** For the TfidfVectorizer and MultinomialNB model.
*   **Pandas:** For managing the training datasets.
*   **Regex:** For high-speed data sanitization.

### Why JPMC?
This hits the core of the **Software Engineer Program (SEP)** requirements: **Artificial Intelligence**, **Cybersecurity**, and **Automation**. It’s a direct response to the need for "Secure, High-Quality Code" that protects client data.
