# 🛠️ Getting Started

This guide will help you set up the Resume Relevance Checker on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:
*   **Python 3.8+**
*   **pip** (Python package manager)
*   **Git**

## Installation & Setup

Follow these steps to get the application running:

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    cd your-repo-name
    ```

2.  **Create a Virtual Environment (Recommended)**
    ```bash
    # On Windows
    python -m venv venv
    .\venv\Scripts\activate

    # On macOS/Linux
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set Up Environment Variables**
    The app needs an OpenAI API key for generating embeddings.
    *   Create a `.env` file in the root directory.
    *   Add your API key to it:
        ```
        OPENAI_API_KEY='your-openai-api-key-here'
        ```
    *   **Important:** Never commit your `.env` file to GitHub! It is already included in `.gitignore`.

5.  **Run the Application**
    ```bash
    streamlit run app.py
    ```
    The application will open in your default web browser at `http://localhost:8501`.

## 🚀 Quick Start

1.  Open the app in your browser.
2.  Paste a **Job Description** into the first text area.
3.  Paste your **Resume/CV** text into the second text area.
4.  Click the **"Analyze Relevance"** button.
5.  View your **Relevance Score** and detailed feedback!