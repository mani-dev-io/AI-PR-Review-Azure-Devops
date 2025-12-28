This is a great idea. Having a single "Source of Truth" document ensures that your POC is repeatable, shareable, and professional.

Below is the complete, start-to-finish "Standard Operating Procedure" (SOP) for setting up your Local AI Code Reviewer. You can copy and paste this directly into a **README.md** file or a Wiki page.

---

# 📋 SOP: Local AI Code Reviewer (Azure DevOps + Codestral)

## 1. Prerequisites

* **Hardware:** Windows 11 Laptop (Min 16GB RAM, 32GB Recommended).
* **Software:** Docker Desktop installed (with WSL 2 Backend enabled).
* **Access:** Azure DevOps account with permissions to create Personal Access Tokens.

---

## 2. Generate Authentication Key (Azure PAT)

The agent needs a "key" to talk to your Azure DevOps repository.

1. Log in to your **Azure DevOps** organization.
2. Navigate to **User Settings** (top-right) > **Personal Access Tokens**.
3. Click **+ New Token**.
4. **Name:** `Local-AI-Reviewer-POC`
5. **Scopes:** Select **Custom Defined**.
6. Check **Read & Write** for both:
* **Code**
* **Pull Request Threads**


7. Click **Create** and **Copy the Token**. (Save it securely; it won't be shown again).

---

## 3. Setup WSL 2 
	wsl --install

## 4. Install Docker Desktop
	Download the Docker Desktop for Windows installer.
	Run the installer. Crucial: Ensure the checkbox "Use WSL 2 instead of Hyper-V (recommended)" is selected during the installation process.
	When the installation finishes, launch Docker Desktop.
	Accept the Service Agreement. You don’t need to sign in; you can click "Continue without signing in."

## 5. Infrastructure Configuration

Create a folder named `C:\AI-PR-Agent`. Inside that folder, create a file named `docker-compose.yml` and paste the following:

```yaml
services:
  # The AI Brain (Ollama)
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    volumes:
      - ./ollama_data:/root/.ollama
    ports:
      - "11434:11434"
    shm_size: '2gb'
    deploy:
      resources:
        limits:
          memory: 20G # Optimized for 32GB RAM machines

  # The Reviewer Agent (Qodo Merge)
  pr-agent:
    image: codiumai/pr-agent:latest
    container_name: pr-agent
    depends_on:
      - ollama
    environment:
      - CONFIG.GIT_PROVIDER=azure
      - AZURE_DEVOPS.PAT=${AZURE_PAT}
      - CONFIG.MODEL=ollama/codestral
      - OLLAMA.API_BASE=http://ollama:11434
    entrypoint: ["tail", "-f", "/dev/null"]

```

---

## 6. Execution Steps (One-Time Setup)

Open **Windows Terminal** in the `C:\AI-PR-Agent` folder and run these commands in order:

```powershell
# A. Inject your Azure Key into the session
$env:AZURE_PAT="YOUR_COPIED_TOKEN_HERE"

# B. Launch the Docker Containers
docker compose up -d

# C. Download the Codestral Model (13GB - Requires Internet)
docker exec -it ollama ollama pull codestral

```

---

## 7. Running a Code Review

Every time you want to review a new Pull Request, run this command in your terminal:

```powershell
docker exec -it pr-agent python -m pr_agent.cli --pr_url="PASTE_YOUR_AZURE_PR_URL_HERE" review

```

---

## 8. Maintenance & Cleanup

* **To Stop the Agent:** `docker compose stop`
* **To Start again:** `docker compose start` (Note: You must re-run `$env:AZURE_PAT="..."` if you closed your terminal).
* **To Remove Everything:** `docker compose down -v` (This deletes the containers and the 13GB model to free up space).

---

### Verification Checklist

* [ ] Task Manager shows Virtualization: **Enabled**.
* [ ] Docker Desktop shows "WSL 2 based engine": **Active**.
* [ ] Azure PAT has **Read/Write** permissions for Code & PR Threads.
* [ ] `docker ps` shows both `ollama` and `pr-agent` containers as **Up**.

**Would you like me to help you add a "Custom Instructions" section to this document so you can tell the AI to follow your specific team's coding style?**