# Expense Reimbursement Automation
   
   **Quick summary** (1 paragraph): what it does, who uses it, outcome
   - "Automated reimbursement processing: friend submits receipt via Telegram, 
      AI extracts expense details, validates, posts to Google Sheets & Drive"
   
   **Architecture diagram** (visual, not text)
   - Use Mermaid, Excalidraw, or even a simple PNG
   - Flow: Telegram → n8n → Gemini API → validation → Google Sheets/Drive
   
   **Tech stack** (bullets)
   - n8n, Docker Compose, Postgres, AWS EC2, Cloudflare Tunnel, Gemini API, Google Sheets API
   
   **Key features** (3-4 bullets)
   - AI receipt parsing
   - Automatic Google Sheets updates
   - Multi-currency support (if relevant)
   - Audit trail in Drive
   
   **How to deploy it yourself** (step-by-step)
   - Prerequisites (AWS account, n8n knowledge, API keys)
   - Clone repo → set env vars → docker compose up
   - Configure Telegram bot + Google Sheets
   - Link to your Terraform module here (or skip if you don't build it)
   
   **Infrastructure decisions** (brief, 2-3 bullets)
   - Why Cloudflare Tunnel (no port forwarding, easier DNS)
   - Why Postgres (reliability vs SQLite)
   - Why n8n (visual workflows, built-in integrations)
   
   **Lessons learned or gotchas** (optional but strong)
   - "Google Sheets API has a 300-request/minute limit; batching requests solved this"
   - "Cloudflare Tunnel was easier than anticipated for NAT traversal"
   
   **Status**: In production use. Not actively maintained (hobby project).