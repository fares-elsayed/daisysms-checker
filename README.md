# DaisySMS Checker (Windows EXE)

An automation tool for [daisysms.com](https://daisysms.com)  
with integrated captcha solving using **2Captcha**.

---

## ✨ Features
- Automatically log in to multiple DaisySMS accounts.
- Captcha solving support: Turnstile, hCaptcha, ReCaptcha, Geetest v4 (via 2Captcha).
- Fetches and displays account balance.
- Saves successful logins and balances into `RESULT.txt`.
- Removes used accounts automatically.
- Simple console interface with colored output and banner.

---

## 📂 Folder contents
CheckerDaisySMS.exe ← main executable
api_key.example.txt ← example 2Captcha API key file (copy to api_key.txt)
accounts.example.txt ← example accounts file (copy to accounts.txt)
playwright/ ← Playwright/Chromium runtime files
RESULT.txt ← output file with successful logins
README.txt / README.md ← instructions

yaml
Copy code

---

## ⚙️ Requirements
- Windows 10 or later (64-bit).
- Stable internet connection.
- A [2Captcha](https://2captcha.com/) account with balance.

---

## ▶️ How to use
1. **Add your API key**:
   - Copy `api_key.example.txt` → rename it to `api_key.txt`.
   - Open `api_key.txt` and paste your real 2Captcha API key.

2. **Add your accounts**:
   - Copy `accounts.example.txt` → rename it to `accounts.txt`.
   - Add your accounts in the format:
     ```
     user1@example.com:password1
     user2@example.com:password2
     ```

3. **Run the program**:
   - Start `CheckerDaisySMS.exe`.
   - Enter how many browsers you want to run in parallel (recommended ≤ 20).
   - The program will attempt login for all accounts.

4. **Check results**:
   - Successful logins will be stored in:
     ```
     RESULT.txt
     ```
   - A summary is shown at the end.

---

## 📝 Notes
- Do not run more than 20 browsers at once for safety.
- Never share your `api_key.txt` or `accounts.txt`.
- If your 2Captcha balance is 0, the tool will not proceed.
- The tool retries on temporary network/captcha errors.

---

## 📜 License
MIT