# llama-qwen-offline-aichatbot
# Offline Qwen3 (4B Thinking) + Llamafile

Download the files from the Google Drive folder below into the **same folder** on your Windows laptop to run the model offline.

## Google Drive Folder
- **Download Both Files Here:** https://drive.google.com/drive/folders/1Bs5SgPTAc7SmVwxbDsKBZU9dQzqLrxLk?usp=sharing
  - `qwen3-4b-thinking-2507.Q4_K_M.gguf`
  - `llamafile-0.10.7.exe.exe`

## How to Run on a Windows Laptop
1. Download both files from the Google Drive folder into one folder (for example, `C:\OfflineAI\`).
2. If the llamafile ends in `.exe.exe`, rename it to `llamafile-0.10.7.exe` if needed.
3. Open Command Prompt in that folder and run:
   ```cmd
   llamafile-0.10.7.exe -m qwen3-4b-thinking-2507.Q4_K_M.gguf

