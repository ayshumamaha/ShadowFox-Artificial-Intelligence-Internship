# AI-Powered Student Utility Application

## Project Overview

The AI-Powered Student Utility Application is a simple application designed to help students with their academic activities using Artificial Intelligence and a Large Language Model (LLM) API.

The application allows users to enter notes, questions, or study-related content and generate useful AI-powered responses. It can perform tasks such as summarising notes, generating quizzes, improving answers, and explaining concepts.

## Objectives

- Develop a simple AI-powered student assistance application.
- Integrate an LLM API for intelligent text generation.
- Implement structured prompts to generate relevant responses.
- Provide a simple and user-friendly interface.
- Handle invalid inputs and API errors.

## Features

- **Note Summarisation:** Converts lengthy notes into concise summaries.
- **Quiz Generation:** Creates questions based on the provided study material.
- **Answer Improvement:** Improves the clarity and quality of written answers.
- **Concept Explanation:** Explains academic topics in an understandable manner.
- **Input Validation:** Prevents empty or invalid inputs.
- **Error Handling:** Handles API failures and unexpected responses.

## Technologies Used

- Python
- Streamlit
- Large Language Model (LLM) API
- Requests / API SDK

## How It Works

1. The user enters study material or a question.
2. The user selects the required AI utility.
3. The application prepares a structured prompt.
4. The prompt is sent to the LLM API.
5. The AI processes the input and generates a response.
6. The generated result is displayed through the application interface.

## Project Structure

```text
Task1/
│
├── app.py
├── requirements.txt
├── .env
└── README.md
```

## Installation and Execution

1. Install Python on your system.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Configure your LLM API key using an environment variable.
4. Run the application:

```bash
streamlit run app.py
```

## Expected Outcome

A functional AI-powered student utility application that provides useful academic assistance through text generation, summarisation, quiz creation, answer improvement, and concept explanation.

## Conclusion

This project demonstrates the practical application of LLM APIs, prompt engineering, input validation, and interface development in building an AI-powered application for students.

## Author
M. Ayshwarya
