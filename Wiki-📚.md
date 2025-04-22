# Welcome to the CodeWise Reviewer Wiki

This wiki contains all the information you need to get started with **CodeWise Reviewer**, contribute to the project, and understand its architecture.

---

## 📚 Table of Contents

1. [Getting Started](./Getting-Started)
2. [Features](./Features)
3. [Architecture](./Architecture)
4. [Contributing](./Contributing)
5. [FAQ](./FAQ)

---

## About CodeWise Reviewer

**CodeWise Reviewer** is an AI-powered tool designed to automate code reviews. It integrates with GitHub to analyze Pull Requests and provide actionable feedback on code quality, bugs, and best practices.
```

---

#### **Getting Started**
```markdown
# Getting Started

Follow these steps to set up and use **CodeWise Reviewer**.

---

## 📦 Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/codewise-reviewer.git
cd codewise-reviewer
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Set up environment variables:

Create a `.env` file in the root directory with the following content:

```plaintext
GROQ_API_KEY=your_groq_api_key
GITHUB_TOKEN=your_github_token
```

4. Run the application:

```bash
python -m reviewer.main
```

---

## 🧪 Testing

To test the application locally, ensure you have a GitHub repository with open Pull Requests. The application will automatically fetch the next PR and post comments.
```

---

#### **Features**
```markdown
# Features

**CodeWise Reviewer** offers the following features:

1. **Automated Code Reviews**
   - Analyzes code in Pull Requests.
   - Provides feedback on code quality, bugs, and best practices.

2. **GitHub Integration**
   - Fetches open Pull Requests automatically.
   - Posts comments directly on PRs.

3. **Extensibility**
   - Supports multiple file types (e.g., `.py`, `.js`, `.html`).
   - Can be extended with linters like `pylint` or `flake8`.

4. **Customizable**
   - Modify prompts and rules to suit your project's needs.
```

---

#### **Architecture**
```markdown
# Architecture

The **CodeWise Reviewer** is built with the following components:

1. **GitHub API Integration**
   - Fetches open Pull Requests.
   - Posts comments on PRs.

2. **Groq API**
   - Uses GPT models to analyze code and generate feedback.

3. **Core Modules**
   - `main.py`: Entry point for the application.
   - `github_api.py`: Handles GitHub API interactions.
   - `groq.py`: Manages interactions with the Groq API.

4. **Environment Variables**
   - `GROQ_API_KEY`: API key for Groq.
   - `GITHUB_TOKEN`: Personal access token for GitHub.
```

---

#### **FAQ**
```markdown
# FAQ

### 1. What is CodeWise Reviewer?
CodeWise Reviewer is an AI-powered tool that automates code reviews by analyzing Pull Requests and providing actionable feedback.

### 2. What languages does it support?
Currently, it supports Python and can be extended to support other languages like JavaScript and HTML.

### 3. How do I set up the environment variables?
Create a `.env` file in the root directory with the following content:
```plaintext
GROQ_API_KEY=your_groq_api_key
GITHUB_TOKEN=your_github_token
```

### 4. How do I contribute?
Check out the [CONTRIBUTING.md](../CONTRIBUTING.md) file for detailed guidelines.