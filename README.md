
## AI Agent with LangChain

This repo contains five notebooks:

- [`1_intro_agents.ipynb`](1_intro_agents.ipynb) - Introduction to Agents with LangChain
- [`2_more_agents.ipynb`](2_more_agents.ipynb) - Creating Agents with Built-in Tools
- [`3_market_intelligence.ipynb`](3_market_intelligence.ipynb) - Building a Real-World Market Intelligence Agent
- [`4_mcp_intro.ipynb`](4_mcp_intro.ipynb) - Introduction to Model Context Protocol (MCP)
- [`5_bonus_project.ipynb`](5_bonus_project.ipynb) - **Final Project**: Building an Integrated Research Assistant

**GitHub Models**. 

GitHub Models provide developers with free access to industry-leading AI models (like OpenAI's `gpt-4o-mini` or Meta's `Llama-3`) directly through an OpenAI-compatible API. This means you don't need to worry about the strict rate limits on traditional free-tier accounts!

## Prerequisites

To run these notebooks, you need a **GitHub Personal Access Token (PAT)**. 

### How to get a GitHub Personal Access Token:
For GitHub Models, the token doesn't need *any* special permissions or access to your code, it just needs to exist to prove you have a GitHub account.

1. Go to [GitHub.com](https://github.com/) and log in.
2. Click your profile photo in the top-right corner, then select **Settings**.
3. Scroll all the way down the left sidebar and click **Developer settings** (at the very bottom).
4. In the left sidebar, click **Personal access tokens**, then select **Tokens (classic)**.
5. Click the **Generate new token** button (select *Generate new token (classic)* if prompted).
6. In the **Note** field, give it a name like "GitHub Models API".
7. Under **Select scopes**, you can **leave everything unchecked**. You don't need to give it access to your repositories to use the AI models.
8. Scroll to the bottom and click **Generate token**.
9. Copy the token (it will start with `ghp_`). **Make sure to copy it now**, as you won't be able to see it again!

### Setting up your `.env` file:

Once you have your token, create a file named `.env` in the root of this repo with the following content:

```
GITHUB_TOKEN="your_token_here"
```

Replace `your_token_here` with the token you just copied.

## Environment

### **`macOS`** type the following commands :

- Install the virtual environment and the required packages by following commands:

  ```BASH
  pyenv local 3.11.3
  python -m venv .venv
  source .venv/bin/activate
  pip install --upgrade pip
  pip install -r requirements.txt
  ```

### **`WindowsOS`** type the following commands :

- Install the virtual environment and the required packages by following commands.

  For `PowerShell` CLI :

  ```PowerShell
  pyenv local 3.11.3
  python -m venv .venv
  .venv\Scripts\Activate.ps1
  python -m pip install --upgrade pip
  pip install -r requirements.txt
  ```
  For `Git-Bash` CLI :

  ```
  pyenv local 3.11.3
  python -m venv .venv
  source .venv/Scripts/activate
  python -m pip install --upgrade pip
  pip install -r requirements.txt
  ```

You are now ready to run the notebooks and experiment with AI agents!
