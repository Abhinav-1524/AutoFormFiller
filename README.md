# Google Form Auto-Filler with Groq AI

A Python tool that automatically fills Google Forms with AI-generated responses. Perfect for students who need to fill out multiple forms with personalized answers.

## 📋 Table of Contents

- [What This Tool Does](#what-this-tool-does)
- [What You Need](#what-you-need)
- [Step-by-Step Setup](#step-by-step-setup)
- [How to Use](#how-to-use)
- [Features](#features)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)

---

## What This Tool Does

This tool automatically:
- Opens Google Forms in your browser
- Generates personalized answers using AI (Groq)
- Fills in all form fields automatically
- Handles multi-page forms
- Submits the form when done

**Example:** If you have a form asking "What are you grateful for?" multiple times, the tool will give different, unique answers each time.

---

## What You Need

Before you start, make sure you have:

1. **Python 3.7 or higher** installed on your computer
   - Check by opening terminal/command prompt and typing: `python --version`
   - If not installed, download from [python.org](https://www.python.org/downloads/)

2. **Google Chrome browser** installed

3. **A Groq API Key** (free to get)
   - Go to [console.groq.com](https://console.groq.com/)
   - Sign up for a free account
   - Create an API key
   - Copy the key (it looks like: `gsk_xxxxxxxxxxxxx`)

4. **Internet connection** (required for AI to generate responses)

---

## Step-by-Step Setup

### Step 1: Download/Clone This Project

If you downloaded a ZIP file:
- Extract it to a folder (e.g., `C:\Auto_Form` or `~/Auto_Form`)

If you're using Git:
```bash
git clone <repository-url>
cd Auto_Form
```

### Step 2: Install Python Packages

1. Open **Terminal** (Mac/Linux) or **Command Prompt** (Windows)
2. Navigate to the project folder:
   ```bash
   cd path/to/Auto_Form
   ```
   (Replace `path/to/Auto_Form` with your actual folder path)

3. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```

   **What this does:** Installs all the Python libraries needed (Groq, Selenium, etc.)

   **If you get an error:** Try `pip3` instead of `pip`, or `python -m pip install -r requirements.txt`

### Step 3: Create Your Configuration File

1. **Find the file named `config.example.py`** in the project folder

2. **Copy it and rename the copy to `config.py`**
   
   **On Windows:**
   - Right-click `config.example.py` → Copy
   - Right-click in folder → Paste
   - Rename the copy to `config.py`

   **On Mac/Linux (Terminal):**
   ```bash
   cp config.example.py config.py
   ```

3. **Open `config.py` in any text editor** (Notepad, VS Code, etc.)

4. **Fill in your information:**

   ```python
   # Replace 'your_groq_api_key_here' with your actual API key
   GROQ_API_KEY = 'gsk_your_actual_api_key_here'

   # Replace with your actual information
   STUDENT_PROFILE = {
       "Name": "John Doe",                    # Your full name
       "Branch": "Computer Science",          # Your branch/department
       "year": "3rd Year",                    # Your year (1st Year, 2nd Year, etc.)
       "Roll number (Format U4AIE...)": "U4CS12345",  # Your roll/registration number
       "Gender": "Male",                      # Your gender
       "Email": "john.doe@example.com"        # Your email
   }
   ```

5. **Save the file**

**Important:** 
- ✅ `config.py` is already in `.gitignore` - it won't be uploaded to GitHub
- ❌ Never share your `config.py` file - it contains your API key!

---

## How to Use

### First Time Setup Check

1. Make sure `config.py` exists and has your information filled in
2. Make sure all packages are installed (Step 2 above)

### Running the Tool

1. **Open Terminal/Command Prompt** and navigate to the project folder:
   ```bash
   cd path/to/Auto_Form
   ```

2. **Run the script:**
   ```bash
   python FormFill.py
   ```
   (On some systems, use `python3` instead of `python`)

3. **You'll see:**
   ```
   ============================================================
   Google Form Auto-Filler with Groq AI
   ============================================================
   
   [INFO] Testing Groq API connection...
   [SUCCESS] Groq API connection successful!
   ```

4. **Choose your mode:**
   ```
   [INFO] Choose filling mode:
     1. Interactive mode - Ask for confirmation before filling each question (default)
     2. Auto-fill mode - Fill all questions automatically without confirmation
   Enter choice (1 or 2, default=1):
   ```
   - Type `1` and press Enter for interactive mode (recommended for first time)
   - Type `2` and press Enter for auto-fill mode (faster, but no confirmation)

5. **Enter the Google Form URL:**
   ```
   Enter the Google Form URL: https://forms.google.com/...
   ```
   - Copy the full URL from your browser
   - Paste it and press Enter

6. **Chrome will open automatically:**
   - A new Chrome window will open
   - The form will load
   - **Sign in to Google if needed** (you may need to log in)

7. **Press Enter in the terminal** after signing in:
   ```
   [INFO] Press Enter after signing in (if needed) to continue filling the form...
   ```

8. **Watch it work!**
   - The tool will show each question
   - Generate an answer using AI
   - Ask for confirmation (if interactive mode)
   - Fill the form automatically

9. **For multi-page forms:**
   - The tool automatically clicks "Next" buttons
   - Fills all pages
   - Shows you when it's done

10. **Submit the form:**
    ```
    [INFO] Submit button found!
    Submit the form? (yes/no, default=yes):
    ```
    - Type `yes` or just press Enter to submit
    - Type `no` to skip submission

11. **Done!** Press Enter to close the browser

---

## Features

### 🧠 Smart Memory System
- Remembers previous answers for numbered questions
- Example: "Gratitude 1" and "Gratitude 2" will get different answers

### 👤 Personal Responses
- All answers are in first person ("I am...", "I like...")
- Uses natural, casual language like a real student
- Includes technical terms when relevant

### 🔄 Multi-Page Support
- Automatically navigates through all pages
- Clicks "Next" buttons automatically
- Submits at the end

### 🎯 Smart Question Detection
- Skips section headers
- Only fills actual questions
- Handles various field types

### ⚙️ Two Modes
- **Interactive Mode:** Review each answer before filling
- **Auto-Fill Mode:** Fill everything automatically

---

## Troubleshooting

### Problem: "config.py file not found"

**Solution:**
1. Make sure you copied `config.example.py` to `config.py`
2. Make sure `config.py` is in the same folder as `FormFill.py`
3. Check the file name is exactly `config.py` (not `config.py.txt`)

### Problem: "ModuleNotFoundError: No module named 'groq'"

**Solution:**
```bash
pip install groq selenium webdriver-manager
```
Or:
```bash
pip install -r requirements.txt
```

### Problem: "ChromeDriver" errors

**Solution:**
- The tool automatically downloads ChromeDriver
- Make sure you have internet connection
- If it still fails, try:
  ```bash
  pip install --upgrade webdriver-manager
  ```

### Problem: API connection fails

**Solution:**
1. Check your API key in `config.py` is correct
2. Make sure there are no extra spaces in the API key
3. Verify your API key at [console.groq.com](https://console.groq.com/)
4. Make sure you have internet connection

### Problem: Form fields not being filled

**Solution:**
1. Make sure you're signed in to Google in the Chrome window
2. Check if the form URL is correct
3. Some forms may have CAPTCHA - you'll need to solve it manually
4. Try refreshing the page in Chrome

### Problem: "Chrome is already running"

**Solution:**
1. Close all Chrome windows completely
2. Check Task Manager (Windows) or Activity Monitor (Mac) for Chrome processes
3. End any Chrome processes
4. Run the script again

### Problem: Python command not found

**Solution:**
- Windows: Try `py FormFill.py` instead of `python FormFill.py`
- Mac/Linux: Try `python3 FormFill.py`
- Make sure Python is installed and added to PATH

---

## FAQ

### Q: Is this free to use?

**A:** Yes! Groq offers free API access. You just need to sign up for an account.

### Q: Will this work with any Google Form?

**A:** Most forms work, but some may have:
- CAPTCHA (you'll need to solve manually)
- Custom layouts (may not be detected)
- Restricted access (you need permission)

### Q: Can I edit answers before submitting?

**A:** Yes! In interactive mode, you can review and skip questions. You can also edit directly in the Chrome window before submitting.

### Q: Is my data safe?

**A:** 
- Your `config.py` file stays on your computer (it's in `.gitignore`)
- The tool only opens forms in your browser
- API calls go to Groq's servers (check their privacy policy)

### Q: Can I use this for multiple forms?

**A:** Yes! Just run the script again with a different form URL.

### Q: What if the form has file uploads?

**A:** File upload fields are not supported. You'll need to upload files manually.

### Q: Can I customize the responses?

**A:** Yes! Edit your `STUDENT_PROFILE` in `config.py`. The AI uses this information to generate personalized responses.

### Q: Does this work offline?

**A:** No, you need internet connection for:
- AI to generate responses
- ChromeDriver to download
- Accessing Google Forms

---

## Example Output

When you run the tool, you'll see something like:

```
============================================================
Google Form Auto-Filler with Groq AI
============================================================

[INFO] Testing Groq API connection...
[SUCCESS] Groq API connection successful!

[INFO] Choose filling mode:
  1. Interactive mode - Ask for confirmation before filling each question (default)
  2. Auto-fill mode - Fill all questions automatically without confirmation
Enter choice (1 or 2, default=1): 1

[INFO] Interactive mode enabled - you'll be asked to confirm each answer

Enter the Google Form URL: https://forms.google.com/...

[INFO] Opening Chrome...
[SUCCESS] Chrome opened successfully!

[INFO] Opening form URL in Chrome...
[SUCCESS] Form opened in Chrome!

============================================================
FORM FILLING STARTED
============================================================

============================================================
PAGE 1
============================================================
[INFO] Found 3 questions on page 1
[INFO] Starting to fill form with AI-generated responses...

[QUESTION 1] What is your name?
[TYPE] text
[INFO] Generating response...
[ANSWER] Abhinav Karri
Fill this answer? (yes/no/skip, default=yes): yes
[SUCCESS] Question filled!

[QUESTION 2] What are you grateful for?
[TYPE] textarea
[INFO] Generating response...
[ANSWER] I am grateful for my ECE professors who helped me understand complex circuit design concepts
Fill this answer? (yes/no/skip, default=yes): yes
[SUCCESS] Question filled!
[MEMORY] Stored answer for pattern 'what are you grateful for' (total: 1 answers)

...
```

---

## Need Help?

If you encounter issues:
1. Check the [Troubleshooting](#troubleshooting) section above
2. Make sure all setup steps are completed correctly
3. Verify your `config.py` file is correct
4. Check that you have the latest version of Python and Chrome

---

## Disclaimer

This tool is for educational purposes only. Always ensure you have permission to fill forms automatically and comply with the terms of service of Google Forms and the form creator.

---

## License

MIT License - Feel free to use and modify!

---

**Made with ❤️ for students who need to fill a lot of forms**
