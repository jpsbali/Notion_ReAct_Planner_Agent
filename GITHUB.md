# GitHub Setup and Deployment Guide

This guide will walk you through setting up this project on GitHub and configuring the automated deployment to an AWS EC2 instance using GitHub Actions.

## 1. Creating Your GitHub Repository

First, you need a place on GitHub to store your code.

1.  **Create a new repository:** Go to [github.com/new](https://github.com/new).
2.  **Name your repository:** For example, `notion-react-agent`.
3.  **Keep it public or private:** Your choice.
4.  Click **Create repository**.

## 2. Pushing Your Code to GitHub

Once your repository is created, follow these steps to push your local code:

```bash
# Initialize git if you haven't already
git init

# Add all files
git add .

# Commit changes
git commit -m "Initial commit"

# Link to your GitHub repository (replace YOUR_USERNAME and REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# Rename branch to main
git branch -M main

# Push to GitHub
git push -u origin main
```

## 3. Understanding the Deployment Workflow

This project includes a GitHub Actions workflow file at `.github/workflows/deploy.yml`.

**What it does:**
1.  **Triggers** whenever you push code to the `main` branch.
2.  **Builds** a Docker image of your application.
3.  **Pushes** the image to the GitHub Container Registry (ghcr.io).
4.  **Connects** to your AWS EC2 server via SSH.
5.  **Pulls** the new image and restarts the container with your environment variables.

## 4. Setting Up Secrets

For the deployment to work, you need to provide sensitive information (like API keys and server credentials) as GitHub Secrets.

1.  Go to your repository on GitHub.
2.  Click **Settings** > **Secrets and variables** > **Actions**.
3.  Click **New repository secret**.

Add the following secrets:

### Server & Deployment Credentials

| Secret Name | Description |
| :--- | :--- |
| `HOST` | The Public IP address or DNS of your AWS EC2 instance. |
| `USERNAME` | The username for your server (e.g., `ubuntu` for AWS Ubuntu AMIs, `ec2-user` for Amazon Linux). |
| `SSH_KEY` | The content of your SSH Private Key (`.pem` file). Copy the entire content including `-----BEGIN RSA PRIVATE KEY-----`. |
| `CR_PAT` | A GitHub Personal Access Token. This is needed so your EC2 instance can log in to download the Docker image. <br>1. Go to GitHub Developer Settings.<br>2. Generate a **Classic** token.<br>3. Select `read:packages` scope.<br>4. Copy the token. |

### Application Environment Variables

These are the same keys you used in your local `.env` file.

| Secret Name | Description |
| :--- | :--- |
| `GROQ_API_KEY` | Your Groq API Key. |
| `NOTION_API_KEY` | Your Notion Integration Secret. |
| `NOTION_CALENDAR_DB_ID` | The ID of your Notion Calendar Database. |
| `NOTION_NOTES_DB_ID` | The ID of your Notion Notes Database. |

## 5. Verifying Deployment

Once you have pushed your code and set the secrets:

1.  Go to the **Actions** tab in your GitHub repository.
2.  You should see a workflow run named "Deploy to AWS EC2".
3.  If it shows a green checkmark, your application is live!
4.  Visit `http://YOUR_SERVER_IP:8000` to see your agent.