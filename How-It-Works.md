# 🤖 How It Works

A technical deep dive into the architecture and algorithms powering the Resume Relevance Checker.

## High-Level Architecture

```mermaid
graph LR
    A[Job Description Text] --> B[Text Preprocessing]
    C[Resume Text] --> B
    B --> D[OpenAI Embedding Model]
    D --> E[Vector Representation]
    E --> F[Cosine Similarity Calculation]
    F --> G[Generate Score & Feedback]
    G --> H[Display Results]