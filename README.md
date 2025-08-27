I cannot access the project files themselves. However, based on our conversation and the images you've shared, I can create a comprehensive `README.md` file for your n8n workflow. This `README` will describe the project, its purpose, and how to set it up and use it.

### `README.md`

# AI-Powered Code Reviewer for GitHub

This n8n workflow automates the code review process for GitHub repositories. Using a large language model (LLM) as a code review agent, it automatically generates and posts a professional, file-by-file code review directly to your commits.

The project is designed to speed up the code review process, provide immediate feedback, and free up developers to focus on higher-level architectural and logical considerations.

## Features

* **Automated Triggering**: Automatically starts a review whenever a new push is made to a monitored branch.
* **Intelligent Code Analysis**: Fetches code changes (diffs) from the push event.
* **LLM Integration**: Sends the diffs to a powerful AI model to generate a detailed code review.
* **Automated Commenting**: Posts the AI-generated review as a comment directly on the commit, making it easy to see the feedback in one place.
* **Customizable AI Persona**: The AI is instructed to act as a "senior iOS developer," ensuring high-quality, relevant feedback.

## Prerequisites

* A running instance of **n8n**.
* A **GitHub** account with a repository where you have `admin` access to create webhooks.
* An **AI service** (e.g., OpenAI, Google Gemini, etc.) with API credentials.

## Workflow Overview

The workflow is built with n8n and consists of the following steps:

1.  **GitHub Push Trigger**: Listens for a `push` event on a specified GitHub repository and branch.
2.  **Get Commit Diffs**: An HTTP Request node fetches the file changes and patches for the last commit in the push using the GitHub API.
3.  **Create AI Prompt**: A Function node formats the raw diffs into a clear, structured prompt for the AI. This step includes setting the AI's persona and instructions.
4.  **AI Code Review Agent**: A node for your chosen AI service sends the prompt and receives the generated code review.
5.  **Post Review as Commit Comment**: A final GitHub node posts the AI's review as a comment on the commit that triggered the workflow.

## Setup Instructions

### 1. n8n Configuration

1.  **Import the Workflow**: Import the provided n8n workflow file into your n8n instance.
2.  **Add Credentials**:
    * **GitHub**: Add your GitHub API credentials. Ensure they have the necessary scopes to read repository data and write commit comments.
    * **AI Service**: Add your AI service API credentials (e.g., OpenAI API Key).
3.  **Configure the GitHub Trigger**:
    * Select your GitHub credentials.
    * Specify the repository (`Thee-Unruly/GIT-N8N` based on our conversation).
    * Select `push` under `Events`.
    * Click "Listen for Test Event" to ensure the connection works.

### 2. GitHub Configuration

When you activate the workflow in n8n, it will automatically create a webhook on your GitHub repository.

1.  Go to your repository's `Settings` -> `Webhooks`.
2.  Verify that a new webhook has been created that points to your n8n instance.
3.  Ensure the "Push" event is selected under the webhook's settings.

### 3. Finalize the Workflow Nodes

* **HTTP Request Node**: Verify that the URL is correctly configured to fetch commit diffs:
    * `https://api.github.com/repos/{{$json.body.repository.owner.login}}/{{$json.body.repository.name}}/commits/{{$json.body.after}}`
* **Function Node**: Ensure the provided JavaScript code is in place to format the diffs for the AI.
* **AI Service Node**: Set up the node to use your AI credentials and to send the `user_message` from the previous step.
* **Post Review Node**: Confirm the GitHub node is configured to post a comment.
    * **Resource**: `Commit`
    * **Commit SHA**: `{{$json.body.after}}` (This is crucial for commenting on the correct commit).
    * **Comment Body**: This should be the output of your AI service node.

## Usage

Once the workflow is activated, simply push a new commit to your monitored branch on GitHub. The workflow will automatically trigger, and within a few moments, you will see a new comment with an AI-generated code review on your commit.