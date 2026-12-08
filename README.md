# GenAI RAG App Deployment on AWS EC2

## Deploy on AWS EC2
Step-by-step guide to deploy the **Financial Policy Document Assistant** (GenAI RAG app built with Streamlit, LangChain, ChromaDB and OpenAI) on an AWS EC2 instance and make it publicly accessible.

**App repository:** <https://github.com/ajeetkumarAI/Financial_Policy_Document_Assistant>

```
User → http://<EC2-Public-IP>:8501 → Streamlit app on EC2 → ChromaDB (local) + OpenAI API
```

---

## Step 1: Launch an EC2 Instance

1. Log in to the **AWS Management Console**.
2. Navigate to **EC2 → Instances → Launch Instances**.
3. Configure:
   - **Name:** `financial-policy-assistant`
   - **AMI:** Ubuntu Server 24.04 LTS (or the latest Ubuntu LTS)
   - **Instance type:** `t3.small` (2 GB RAM) recommended. `t3.micro` (1 GB) can run out of memory while installing ChromaDB.
   - **Key pair:** create or select an existing `.pem` key pair (e.g. `financial-policy-key.pem`)
   - **Network:** allow **SSH (port 22)** in the security group for initial access
   - **Storage:** 20 GiB (the Python packages are large)
4. Click **Launch Instance**.

---

## Step 2: Connect to the EC2 Instance via SSH

Open a terminal (**Git Bash** on Windows, **Terminal** on macOS/Linux).

```bash
# Navigate to where your .pem key file is stored
cd Downloads/
```

```bash
# Secure the key file (required by SSH; prevents the "permissions too open" error)
chmod 400 "financial-policy-key.pem"
```

```bash
# Connect to the EC2 instance using its public DNS
# Replace the hostname with your instance's Public IPv4 DNS from the EC2 console
ssh -i "financial-policy-key.pem" ubuntu@ec2-<your-ip>.<region>.compute.amazonaws.com
```

When prompted **"Are you sure you want to continue connecting?"**, type: `yes`

> **Tip:** find your instance's Public IPv4 DNS in the EC2 console under
> **Instances → select your instance → Details → Public IPv4 DNS**.
> No terminal? Use **Connect → EC2 Instance Connect → Connect** to open a terminal in the browser.

---

## Step 3: Update System Packages

```bash
# Update the package index and upgrade all installed packages to the latest versions
sudo apt update && sudo apt upgrade -y
```

---

## Step 4: Install Required System Dependencies

```bash
# Install pip (Python package manager)
sudo apt install python3-pip -y
```

```bash
# Install Git, Python 3 and venv (usually pre-installed on Ubuntu, but make sure they're present)
sudo apt install git python3 python3-venv -y
```

---

## Step 5: Clone the Repository

```bash
# Clone the project repository from GitHub

git clone https://github.com/ajeetuk/Project_1_Financial_Policy_ChatBot_Rag_Implementation.git

git clone https://github.com/ajeetkumarAI/Financial_Policy_Document_Assistant.git
```

```bash
# Change into the project directory
cd Financial_Policy_Document_Assistant/
```

---

## Step 6: Create and Activate a Virtual Environment

```bash
# Create a Python virtual environment named 'venv'
python3 -m venv venv
```

```bash
# Activate the virtual environment
# All pip installs now go into venv/ instead of the system Python
source venv/bin/activate
```

Your prompt now starts with `(venv)`.

---

## Step 7: Install Python Dependencies

```bash
# Check the dependencies that will be installed
cat requirements.txt
```

```bash
# Install all required Python packages (takes 3–5 minutes)

pip install langchain-community langchain-core langchain-text-splitters langchain-openai pymupdf chromadb streamlit python-dotenv pyyaml

pip install -r requirements.txt
```

---

## Step 8: Configure the OpenAI API Key

The app reads the key from a `.env` file in the project folder (`load_dotenv()` in `app.py`).

```bash
# Create the .env file and add your OpenAI API key
nano .env
```

In the nano editor:
- **Type:** `OPENAI_API_KEY=sk-your-actual-api-key-here`
- **Save:** press `Ctrl+O`, then press `Enter`
- **Exit:** press `Ctrl+X`

```bash
# Make the file readable only by you
chmod 600 .env
```

> **Important:** replace `sk-your-actual-api-key-here` with your real OpenAI API key from <https://platform.openai.com/api-keys>.
> Never push `.env` to GitHub (it is already listed in `.gitignore`).

---

## Step 9: Start the Streamlit Application

```bash
# Run Streamlit on port 8501, binding to all network interfaces (0.0.0.0)
# --server.address 0.0.0.0  →  allows external access (not just localhost)
# --server.port 8501        →  the port the app listens on
streamlit run app.py --server.port 8501 --server.address 0.0.0.0
```

**Keep it running after SSH disconnect.** Use `nohup` or `tmux` so the app keeps running when you close the terminal (press `Ctrl+C` first to stop the app started above).

```bash
# Option A: nohup (runs in the background, logs to app.log)
nohup streamlit run app.py --server.port 8501 --server.address 0.0.0.0 > app.log 2>&1 &
```

```bash
# Option B: tmux (lets you reattach later to see live output)
tmux new -s app
streamlit run app.py --server.port 8501 --server.address 0.0.0.0
# Detach: press Ctrl+B, then D
# Reattach later: tmux attach -t app
```

---

## Step 10: Configure Security Group (Allow Port 8501)

1. Go to the **EC2 Console → select your instance → Security** tab.
2. Click the **Security Group** link.
3. Click **Edit inbound rules → Add rule**:
   - **Type:** Custom TCP
   - **Port range:** `8501`
   - **Source:** `0.0.0.0/0` (Anywhere-IPv4)
4. Click **Save rules**.

---

## Step 11: Access the Application

Open your browser and go to:

```
http://<your-ec2-public-ipv4>:8501/
```

Find your current Public IPv4 address in the EC2 console:
**Instances → select your instance → Details → Public IPv4 address**

Example: `http://3.25.90.206:8501/`

**Use the app:**
1. Upload a financial policy PDF (a sample is in the app repo: `data/sample_pdfs/6_financial-policies-and-procedures_2022.pdf`).
2. Click **Ingest/Process Document**.
3. Ask a question and click **Get Answer**. For example:
   - What is the main purpose of the Financial Policy and Procedures manual?
   - What types of bank accounts does Integrity Action maintain?
   - What are the quotation requirements based on purchase value?
   - Who are the current authorised bank signatories?

---

## ⚠ Important Notes

- Use **`http://`** (not `https://`). Streamlit does not serve HTTPS by default.
- The **Public IPv4 address changes** every time you stop/start the instance.
- To get a fixed IP, attach an **Elastic IP** to your instance (free while the instance is running).
- Anyone with the link can use the app, and every question uses your **OpenAI credits**. To limit access, set the port 8501 source to **My IP**.
- Ingest each PDF **once**. To start fresh, delete the `db/` folder and restart the app.
- If you see **"connection refused"**, check:
  - The Streamlit process is still running (`curl http://localhost:8501` from SSH)
  - The Security Group inbound rule for port 8501 is configured correctly
  - You're using the **current** Public IPv4 address (not an old one)

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `ERR_CONNECTION_REFUSED` when opening the public URL | 1. Check Streamlit is running: `curl http://localhost:8501` on the EC2. 2. Verify the Security Group allows port 8501. 3. Confirm you're using the current Public IPv4 address. |
| App stops when the SSH session closes | Use `nohup` or `tmux` (see Step 9). |
| Public IP changed after restart | Attach an Elastic IP to your instance. |
| `ModuleNotFoundError` | Activate the virtual environment: `source venv/bin/activate` |
| `OPENAI_API_KEY` not found | Check that `.env` exists in the project root with the correct key, then restart the app. |
| `401 Incorrect API key` / `429 insufficient_quota` | Check the key, or add billing/credits in your OpenAI account. |
| `model ... does not exist` | Change `llm.model_name` in `config/config.yaml` (e.g. `gpt-4o-mini`) and restart. |
| `pip install` is killed / instance freezes | Not enough RAM. Use `t3.small` or larger. |
| `No space left on device` | Increase the root volume to 20 GiB or more. |
| Port 8501 already in use | Kill the existing process: `sudo lsof -ti:8501 \| xargs kill -9` |

---

## Stop / Clean Up

```bash
# Stop the app (if started with nohup)
pkill -f "streamlit run"
```

Then in the EC2 console: **Instances → select your instance → Instance state → Terminate** (deletes the server and its disk) so you stop paying. Release any **Elastic IP** you attached.
