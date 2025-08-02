# 📖 AI Story Generator

---
[cite_start]This is a Python application built with Streamlit that generates a story based on a series of uploaded images[cite: 1]. It uses the Google Gemini model to create the narrative and Google Text-to-Speech (gTTS) for audio narration.

---
## Features

-   [cite_start]Upload 1 to 10 images to inspire the story[cite: 1].
-   [cite_start]Choose a story style, including Comedy, Thriller, Fairy Tale, and more[cite: 1].
-   Generates a written story connecting all images in sequence.
-   [cite_start]Provides an audio narration of the generated story[cite: 1].
-   Uses Indian names, characters, and places in the narrative.
---

## Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git)
    cd YOUR_REPOSITORY_NAME
    ```

---

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

---

3.  **Install the required packages:**
    ```bash
    pip install -r requirements.txt
    ```
---

4.  **Set up your API Key:**
    Create a file named `.env` in the root of the project and add your Google API key:
    ```
    GOOGLE_API_KEY="YOUR_API_KEY_HERE"
    ```
---

## How to Run

[cite_start]Launch the Streamlit application with the following command[cite: 1]:

```bash
streamlit run app.py

---