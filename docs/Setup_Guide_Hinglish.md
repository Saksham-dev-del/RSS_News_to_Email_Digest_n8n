# Setup Guide — RSS News to Email Digest

## 1. n8n start karo
```powershell
npx n8n
```

Open:
```text
http://localhost:5678
```

## 2. Workflow import karo
```text
Workflows → New Workflow → 3 dots menu → Import from File
```

Import:
```text
n8n_workflows/RSS_News_to_Email_Digest_Gmail.json
```

## 3. Gmail credential connect karo
`📩 Send Email Digest` node open karo:
```text
Credentials → Create New → Gmail OAuth2 → Sign in with Google
```

## 4. Recipient email set karo
```text
Send To = your_email@gmail.com
Subject = {{ $json.subject }}
Message = {{ $json.html }}
```

## 5. RSS feeds edit karo
`🧾 Prepare RSS Sources` node open karo aur feed URLs replace/add kar sakta hai.

## 6. Test workflow
```text
Execute Workflow
```

Email aa gaya toh workflow activate kar de.

## 7. Activate
```text
Active = ON
```
