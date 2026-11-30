# 🏦 Deploy the Financial Policy Document Assistant (GenAI RAG app) on AWS EC2

This guide deploys **[Financial_Policy_Document_Assistant](https://github.com/ajeetkumarAI/Financial_Policy_Document_Assistant)** on an **AWS EC2** Ubuntu server, step by step. It's a Streamlit chatbot using RAG: PDF → chunks → OpenAI embeddings → ChromaDB → OpenAI LLM.

When you finish, the app is live at:

```
http://<EC2-PUBLIC-IP>:8501
```

```
User's browser ──► EC2 (Ubuntu) :8501 ──► Streamlit app ──► ChromaDB (on disk, db/)
                                                   └──────► OpenAI API (embeddings + chat)
```

---

## 📋 What you need

| Item | Notes |
|---|---|
| AWS account | Any region works; this guide uses **Asia Pacific (Sydney) `ap-southeast-2`** |
| OpenAI API key | From <https://platform.openai.com/api-keys>, with billing/credits enabled |
| Key pair *(optional)* | Only needed to SSH from your own PC; the browser-based **EC2 Instance Connect** needs none |

---

## 🔑 Where does the OpenAI API key go?

The app calls `load_dotenv()` in `app.py`, so it reads the key from a **`.env` file in the project folder on the EC2 server**:

```
/home/ubuntu/Financial_Policy_Document_Assistant/.env
```

with this one line:

```
OPENAI_API_KEY=sk-your-real-key
```

✅ **Do:**
- Create `.env` **only on the server**.
- Lock it down with `chmod 600 .env` so only the `ubuntu` user can read it.

❌ **Don't:**
- Put the key in GitHub, in `config.yaml`, or in the EC2 **User Data** (anyone with console access can read User Data).
- Commit `.env`. The repo's `.gitignore` already ignores it.

> 💡 For production, store the key in **AWS Systems Manager Parameter Store** or **AWS Secrets Manager** and load it at startup. For a demo or learning, `.env` is fine.

---

## Step 1 — Launch the EC2 instance

1. Open **EC2 → Instances → Launch instances**.
2. Fill in the form:

| Setting | Value | Why |
|---|---|---|
| **Name** | `financial-policy-assistant` | |
| **AMI** | **Ubuntu Server 24.04 LTS** (64-bit x86) | Ships Python 3.12, which ChromaDB supports |
| **Instance type** | **`t3.small`** (2 vCPU, 2 GB RAM) | `t3.micro` (1 GB) can run out of memory installing or running ChromaDB |
| **Key pair** | Your key (for example `myfirstec2key`), or *Proceed without a key pair* | Only for SSH from your PC |
| **Network → Security group** | Create new: `finapp-sg` | |
| Inbound rule 1 | **SSH, TCP 22**, source *Anywhere* (or *My IP*) | To log in |
| Inbound rule 2 | **Custom TCP, port 8501**, source *Anywhere* `0.0.0.0/0` | Streamlit app |
| **Storage** | **20 GiB** gp3 | The Python packages (ChromaDB, onnxruntime, …) are large |

3. Expand **Advanced details**, scroll to **User data**, and paste the script below.
4. Click **Launch instance**.

### User Data script (automatic install)

It runs **once** at first boot as root. It installs Python, clones the repo, installs requirements, and starts the app as a background service (`finapp`) on port 8501 that **restarts automatically**, even after a reboot.

```bash
#!/bin/bash
# EC2 User Data: installs and starts the Financial Policy Document Assistant (Streamlit) on port 8501
set -eux
export DEBIAN_FRONTEND=noninteractive

apt-get update -y
apt-get install -y python3-venv python3-pip git

cd /home/ubuntu
git clone https://github.com/ajeetkumarAI/Financial_Policy_Document_Assistant.git
cd Financial_Policy_Document_Assistant

python3 -m venv venv
./venv/bin/pip install --upgrade pip
./venv/bin/pip install -r requirements.txt
chown -R ubuntu:ubuntu /home/ubuntu/Financial_Policy_Document_Assistant

cat > /etc/systemd/system/finapp.service <<'EOF'
[Unit]
Description=Financial Policy Document Assistant (Streamlit)
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/Financial_Policy_Document_Assistant
ExecStart=/home/ubuntu/Financial_Policy_Document_Assistant/venv/bin/streamlit run app.py --server.port 8501 --server.address 0.0.0.0 --server.headless true
Restart=always

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now finapp
```

> ⏱️ Wait **about 5 minutes** after the instance shows *Running*; `pip install` takes a while.
> Copy the **Public IPv4 address** from the instance details page.

---

## Step 2 — Open the app (check it's running)

In your browser, go to:

```
http://<EC2-PUBLIC-IP>:8501
```

You should see **"Financial Policy Assistant Chatbot"** with a PDF uploader.
It isn't usable yet, because the OpenAI key comes next.

> Use **`http://`**, not `https://`. Port 8501 has no SSL certificate.

---

## Step 3 — Add the OpenAI API key on the server

### 3.1 Connect to the server

**Option A — from the browser (easiest, no key file):**
**EC2 → Instances → select the instance → Connect → EC2 Instance Connect → Connect**
(Username: `ubuntu`)

**Option B — from your PC (needs the `.pem` key):**

```bash
# Windows PowerShell / macOS / Linux
ssh -i myfirstec2key.pem ubuntu@<EC2-PUBLIC-IP>
```

> On macOS/Linux, run `chmod 400 myfirstec2key.pem` once first.

### 3.2 Create the `.env` file

Run these commands on the server (replace `sk-...` with **your** key):

```bash
cd ~/Financial_Policy_Document_Assistant
echo "OPENAI_API_KEY=sk-your-real-key" > .env
chmod 600 .env
sudo systemctl restart finapp
```

Check it:

```bash
ls -l .env                      # should show -rw------- ubuntu ubuntu
sudo systemctl status finapp    # should show "active (running)"
```

> To clear the key from your shell history afterwards: `history -c`.

---

## Step 4 — Use the app 🎉

1. Open `http://<EC2-PUBLIC-IP>:8501`.
2. **Upload** a financial policy PDF. A sample is in the repo: `data/sample_pdfs/6_financial-policies-and-procedures_2022.pdf` (download it from GitHub to your PC first).
3. Click **Ingest/Process Document** and wait for *"Document processed and indexed successfully!"*
4. Ask a question, then click **Get Answer**. Sample questions:
   - What is the main purpose of the Financial Policy and Procedures manual?
   - What types of bank accounts does Integrity Action maintain?
   - What are the quotation requirements based on purchase value?
   - Who are the current authorised bank signatories?

> Ingest each PDF **once**. Processing the same PDF again adds duplicate chunks. To start fresh, run
> `rm -rf ~/Financial_Policy_Document_Assistant/db && sudo systemctl restart finapp`.

---

## 🛠️ Useful commands (on the server)

| Task | Command |
|---|---|
| App status | `sudo systemctl status finapp` |
| Live logs | `sudo journalctl -u finapp -f` |
| Restart app | `sudo systemctl restart finapp` |
| Stop app | `sudo systemctl stop finapp` |
| See the install log (User Data) | `sudo tail -n 50 /var/log/cloud-init-output.log` |
| Check the app locally | `curl -I http://localhost:8501` |
| Memory / disk | `free -h` / `df -h` |

### Update to the latest code from GitHub

```bash
cd ~/Financial_Policy_Document_Assistant
git pull
./venv/bin/pip install -r requirements.txt
sudo systemctl restart finapp
```

### Change the model or settings

Edit `config/config.yaml` (LLM model, embeddings, chunk size, top-k), then run `sudo systemctl restart finapp`.
If you change the **embedding model**, delete `db/` and ingest the PDFs again.

---

## 🧯 Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Browser can't open `http://IP:8501` (timeout) | Port 8501 not open | Add inbound rule **TCP 8501, 0.0.0.0/0** in the security group |
| Page doesn't load right after launch | Install still running | Wait about 5 min; check `sudo tail -f /var/log/cloud-init-output.log` |
| `Connection refused` | Service not running | `sudo systemctl status finapp`, then `sudo journalctl -u finapp -n 50` |
| Error mentioning `api_key` / `OPENAI_API_KEY` | `.env` missing or wrong | Recreate `.env` (Step 3.2), then `sudo systemctl restart finapp` |
| `401 Incorrect API key` | Wrong or revoked key | Make a new key on the OpenAI dashboard and update `.env` |
| `429 insufficient_quota` | No OpenAI credits | Add billing/credits in your OpenAI account |
| `model ... does not exist` | Your key can't use the model in `config.yaml` | Change `llm.model_name` (for example `gpt-4o-mini`), then restart |
| pip killed / app crashes (out of memory) | Instance too small | Use `t3.small` or bigger |
| `No space left on device` | Disk too small | Use 20 GiB or more for the root volume |
| URL changed after Stop/Start | Public IP changes on stop/start | Attach an **Elastic IP** (free while attached to a running instance) |
| `ssh: Connection timed out` | Port 22 closed | Add inbound rule SSH 22 (*My IP*) or use EC2 Instance Connect |

---

## 🌐 Optional extras

### Use port 80 (no `:8501` in the URL) with Nginx

```bash
sudo apt-get install -y nginx
sudo tee /etc/nginx/sites-available/default > /dev/null <<'EOF'
server {
    listen 80;
    client_max_body_size 50M;
    location / {
        proxy_pass http://127.0.0.1:8501;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 86400;
    }
}
EOF
sudo systemctl restart nginx
```

Then add an inbound rule **HTTP, TCP 80, 0.0.0.0/0** and open `http://<EC2-PUBLIC-IP>`.
(The WebSocket `Upgrade` headers are required; Streamlit won't work without them.)

### Keep the same IP: Elastic IP

**EC2 → Elastic IPs → Allocate → Actions → Associate** with the instance.
⚠️ An Elastic IP that is **not** attached to a running instance is charged; release it when done.

### Restrict who can open the app

In the security group, change the 8501 source from `0.0.0.0/0` to **My IP**. The app has no login, and every question uses your OpenAI credits.

---

## 🧹 Clean up (stop paying)

1. **EC2 → Instances → select → Instance state → Terminate**. This deletes the server and its disk.
2. *(Optional)* **EC2 → Security Groups → `finapp-sg` → Delete** (after the instance is terminated).
3. *(Optional)* Release any **Elastic IP** you allocated.
4. *(Optional)* Revoke the OpenAI key at <https://platform.openai.com/api-keys> if it was only for this demo.

> 💰 `t3.small` costs about **$0.026/hour** in Sydney (about $19/month if left running), plus about $1.6/month for 20 GB of storage. **Stop** the instance when not in use, or **terminate** it when finished.

---

## ✅ Summary

| Step | What you did |
|---|---|
| 1 | Launched Ubuntu 24.04 `t3.small` with ports 22 + 8501 and a User Data install script |
| 2 | Opened `http://IP:8501` and saw the Streamlit app |
| 3 | Saved `OPENAI_API_KEY` in `~/Financial_Policy_Document_Assistant/.env` (chmod 600) and restarted |
| 4 | Uploaded a PDF, ingested it, and asked questions |
| 🧹 | Terminated the instance when done |
