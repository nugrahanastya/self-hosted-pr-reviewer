# Self-Hosted PR Reviewer 🤖💰

Stop paying $50/month for SaaS PR reviewers. Run it yourself for free using local open-source models (like DeepSeek or Llama 3).

This is a GitHub Action that connects to your self-hosted [Ollama](https://ollama.ai/) instance (or any OpenAI-compatible local endpoint). It automatically reviews Pull Requests, analyzes diffs against your `.cursorrules`, and leaves inline comments on your GitHub repo.

## Why?
- **Zero Cost:** Uses open-source models.
- **Total Privacy:** Your code never leaves your server.
- **Customizable:** Teach the bot your exact coding standards.

## Usage

Add this to `.github/workflows/pr-review.yml`:

```yaml
name: PR Code Review
on: [pull_request]

jobs:
  review:
    runs-on: self-hosted
    steps:
      - uses: actions/checkout@v4
      - uses: nugrahanastya/self-hosted-pr-reviewer@main
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          ollama_endpoint: "http://localhost:11434"
          model_name: "deepseek-coder:6.7b"
```

## How it works
1. When a PR is opened, the action triggers.
2. It fetches the PR diff using the GitHub API.
3. It sends the diff + your repo's `.cursorrules` to your local Ollama instance.
4. Ollama streams back a critique.
5. The action posts the critique as inline comments on the PR.

## Requirements
You must run this on a `self-hosted` GitHub Runner that has network access to your Ollama instance.
