### 1. **Getting Started**

This guide will help you set up and run the AI Code Reviewer locally or in CI/CD pipelines.

#### Prerequisites

- Python 3.10+
- A GitHub repository
- [Groq API Key](https://console.groq.com/)
- [GitHub Token](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token)

#### Installation

```bash
git clone https://github.com/your-username/ai-code-reviewer.git
cd ai-code-reviewer
pip install -r requirements.txt
```

#### Environment Variables

Create a `.env` file or export these variables manually:

```
GROQ_API_KEY=your_groq_key
GITHUB_TOKEN=your_github_token
GITHUB_REPOSITORY=youruser/yourrepo
PR_NUMBER=123
```

---

### 2. **Architecture Overview**

```plaintext
+-----------------+       +------------------+        +----------------------+
| GitHub PR Event | ---> | GitHub Action CI | --->   | Python Script Runner |
+-----------------+       +------------------+        +----------------------+
                                                        |
                                                        v
                                             +---------------------+
                                             | Groq Code Analyzer  |
                                             +---------------------+
                                                        |
                                                        v
                                              +--------------------+
                                              | GitHub API Comment |
                                              +--------------------+
```

- **main.py**: Entry point for triggering review.
- **groq.py**: Handles Groq-based analysis (Mixtral, LLaMA3).
- **github_api.py**: Posts reviews as comments.

---

### 3. **API Reference**

#### `analyze_code_with_groq(code: str, filename: str) -> str`
Sends Python code to Groq (via Mixtral or other model) and returns a human-readable review.

#### `post_comment(pr_number: str, comment: str)`
Posts the AI-generated comment to the specified PR via GitHub API.

---

### 4. **How to Contribute**

See [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md) for full guidelines.

You can:
- Suggest better prompt engineering
- Add support for more languages
- Add inline comments by file diff
- Build a local testing interface (Streamlit, Gradio)