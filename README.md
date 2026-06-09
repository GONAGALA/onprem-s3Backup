[README.md](https://github.com/user-attachments/files/28754624/README.md)
# 🗄️ On-Premises Server to AWS S3 Automated Backup

Automated backup solution that syncs files from an on-premises Windows Server to AWS S3 using PowerShell and Windows Task Scheduler.

---

## 📋 Project Overview

This project automates daily file backups from a local Windows server to an AWS S3 bucket. It handles authentication via AWS credentials, syncs files with change detection, logs every file transfer and error, and runs automatically at 6:00 PM daily using Windows Task Scheduler.

---

## 🏗️ Architecture

```
On-Premises Windows Server
        │
        ├── C:\Users\Admin\Documents\        ← Source files
        ├── C:\BackupScripts\
        │       ├── backup.ps1               ← Backup script
        │       └── backup_log.txt           ← Activity log
        │
        └── Windows Task Scheduler
                └── Triggers backup.ps1 daily @ 6:00 PM
                            │
                            ▼
                    AWS S3 Bucket
              s3://kumanthi/LOCAL-SERVER-BACKUP/
```

---

## ⚙️ Prerequisites

| Requirement | Details |
|---|---|
| OS | Windows Server (any version with PowerShell) |
| AWS CLI | [Install AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-windows.html) |
| IAM Permissions | `s3:PutObject`, `s3:GetObject`, `s3:DeleteObject`, `s3:ListBucket` |
| PowerShell | Version 5.1 or later |

---

## 🔐 AWS Credentials Setup

Configure AWS credentials on the server using IAM user Access Keys:

```powershell
aws configure
```

You will be prompted for:

```
AWS Access Key ID:     <your-access-key-id>
AWS Secret Access Key: <your-secret-access-key>
Default region name:   ap-south-1       # or your region
Default output format: json
```

> ⚠️ **Security Best Practice:** Use an IAM user with the minimum required S3 permissions only. Never use root account credentials.

Credentials are stored at:
```
C:\Users\<username>\.aws\credentials
```

---

## 📁 Project Structure

```
C:\BackupScripts\
├── backup.ps1          # Main backup script
└── backup_log.txt      # Auto-generated activity log
```

---

## 📝 Backup Script

**File:** `C:\BackupScripts\backup.ps1`

```powershell
$LocalFolder  = "C:\Users\Admin\Documents"
$S3Bucket     = "s3://kumanthi/LOCAL-SERVER-BACKUP/"
$LogFile      = "C:\BackupScripts\backup_log.txt"
$Date         = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
Add-Content $LogFile "[$Date] Backup started"

try {
    # Run sync and capture output, then log each uploaded file
    aws s3 sync $LocalFolder $S3Bucket --exact-timestamps | ForEach-Object {
        if ($_ -match "upload:") {
            $FileName = ($_ -split "upload: ")[-1].Split(" to ")[0].Trim()
            $Date = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
            Add-Content $LogFile "[$Date] FILE: $FileName"
        }
    }
    $Date = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    Add-Content $LogFile "[$Date] Backup completed successfully"
}
catch {
    $Date = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    Add-Content $LogFile "[$Date] ERROR: $_"
}
```

### Script Breakdown

| Line / Section | Purpose |
|---|---|
| `$LocalFolder` | Source directory on the local server to back up |
| `$S3Bucket` | Target S3 bucket path |
| `$LogFile` | Log file path where all activity is recorded |
| `aws s3 sync` | Syncs local files to S3 — files deleted locally are **retained** in S3 |
| `--exact-timestamps` | Detects file changes based on exact modification time |
| `ForEach-Object` | Parses AWS CLI output to log each uploaded file individually |
| `try / catch` | Handles and logs any errors during the backup process |

---

## 📅 Automation — Windows Task Scheduler

The backup runs automatically every day at **6:00 PM** using Windows Task Scheduler.

### Setup Steps

1. Open **Task Scheduler** → Click **Create Basic Task**
2. Set the following:

| Field | Value |
|---|---|
| Name | `S3 Daily Backup` |
| Trigger | Daily |
| Start Time | 6:00 PM |
| Action | Start a Program |
| Program | `powershell.exe` |
| Arguments | `-ExecutionPolicy Bypass -File "C:\BackupScripts\backup.ps1"` |

3. Under **General** tab → Check **Run whether user is logged on or not**
4. Click **OK** and enter the server credentials when prompted

---

## 📊 Log File

All backup activity is written to `C:\BackupScripts\backup_log.txt`.

**Sample log output:**

```
[2025-06-09 18:00:01] Backup started
[2025-06-09 18:00:04] FILE: C:\Users\Admin\Documents\report_june.docx
[2025-06-09 18:00:05] FILE: C:\Users\Admin\Documents\data\sales.xlsx
[2025-06-09 18:00:07] Backup completed successfully
```

**On error:**

```
[2025-06-09 18:00:01] Backup started
[2025-06-09 18:00:03] ERROR: Unable to locate credentials...
```

---

## 🚀 How to Run Manually

Open PowerShell as Administrator and run:

```powershell
powershell.exe -ExecutionPolicy Bypass -File "C:\BackupScripts\backup.ps1"
```

---

## 🔒 IAM Policy (Minimum Required)

Attach this policy to your IAM user:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::kumanthi",
        "arn:aws:s3:::kumanthi/*"
      ]
    }
  ]
}
```

---

## 📌 Notes

- The `--delete` flag is intentionally **not used** so S3 retains all files even if deleted locally. Add `--delete` only if you want S3 to mirror local exactly.
- Logs append over time. Consider adding log rotation for long-running servers.
- Tested on Windows Server with AWS CLI v2.

---

## 🛠️ Tech Stack

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS_S3-FF9900?style=flat&logo=amazonaws&logoColor=white)
![Windows](https://img.shields.io/badge/Windows_Server-0078D6?style=flat&logo=windows&logoColor=white)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
