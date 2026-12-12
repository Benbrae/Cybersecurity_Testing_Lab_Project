# 🖥️ Cybersecurity Testing Lab 👾

**CISC-121 | Queen's University**

## 🎬 Demo Video

[Watch the Project Demonstration](https://drive.google.com/file/d/1r8ZoghAw3FqhInC-9irjVQV_9UAus7WY/view?usp=sharing)

## Project Description
<img width="1916" height="940" alt="Screenshot 2026-12-12 153118" src="https://github.com/user-attachments/assets/5cc51a8c-2dbb-4a7d-80ab-68f671983bf0" />

The **Cybersecurity Testing Lab** is an interactive, spy-themed Python application that teaches how secret messages are encrypted, and how they can be broken. Users "log in" as a secret agent, then explore three modules:

1. **Encrypt / Decrypt Studio**: encrypt and decrypt messages with four classic ciphers, while a cipher wheel, zigzag diagram and step-by-step table show exactly what happens to every letter.
2. **Codebreaker**: launch a live brute-force attack on an intercepted message. The program tries every possible key, uses letter-frequency analysis and a dictionary check to find the real message, and can tell when a message *isn't* a Caesar cipher at all.
3. **Agent Missions**: a four-level game where users crack encrypted messages using the tools in the lab, with a score, hints, and a lockout if they guess wrong too many times.

The goal is to make cryptography concepts that are usually abstract (key spaces, brute-force attacks, frequency analysis) visual and hands-on. It is intended for students and anyone curious about how encryption works, with no prior knowledge needed.

## Screenshots

*Figure 1: Login screen with the animated credentials bar.*

<img width="1916" height="940" alt="Screenshot 2026-12-12 153118" src="https://github.com/user-attachments/assets/d0525e72-fed2-41f0-8229-901a488eb51b" />


*Figure 2: Encrypt / Decrypt Studio with the cipher wheel and step-by-step table.*

<img width="1882" height="918" alt="Screenshot 2026-12-12 153156" src="https://github.com/user-attachments/assets/1526acde-1a59-4878-be60-c54734d2220d" />
<img width="1860" height="636" alt="Screenshot 2026-12-12 153256" src="https://github.com/user-attachments/assets/9218b3df-5ff9-4612-988e-04cb48a2ae9a" />


*Figure 3: Codebreaker cracking an intercepted message, with the frequency chart.*

<img width="1874" height="670" alt="Screenshot 2026-12-12 155228" src="https://github.com/user-attachments/assets/2735d85d-3146-41a0-a568-db513c4ee4b3" />
<img width="1888" height="850" alt="Screenshot 2026-12-12 155254" src="https://github.com/user-attachments/assets/9a99f226-5a07-4c65-8ac6-28d53da865fd" />
<img width="1872" height="888" alt="Screenshot 2026-12-12 155333" src="https://github.com/user-attachments/assets/32fe0db8-9c72-4bc1-a6ef-0e9f17882911" />


*Figure 4: Agent Missions (and the "INTRUDER DETECTED" fail screen).*

<img width="1900" height="790" alt="Screenshot 2026-12-12 155416" src="https://github.com/user-attachments/assets/cd7f1845-1fe3-4381-9d0a-aa754c3331c1" />
<img width="1886" height="694" alt="Screenshot 2026-12-12 155445" src="https://github.com/user-attachments/assets/7e4a5b9d-d4aa-464f-a0f3-3bd5ef0e5362" />


*Figure 5: All 55 automated tests passing.*

<img width="672" height="492" alt="Screenshot 2026-12-12 155537" src="https://github.com/user-attachments/assets/28ab5382-c1d3-494c-bee4-5e2014d63762" />
<img width="384" height="600" alt="Screenshot 2026-12-12 155619" src="https://github.com/user-attachments/assets/6c69e5e1-f5a2-4bca-b84b-7ad4b7459721" />
<img width="528" height="738" alt="Screenshot 2026-12-12 155647" src="https://github.com/user-attachments/assets/4047cea6-29e3-4982-8528-080fd698d0bd" />
<img width="472" height="634" alt="Screenshot 2026-12-12 155712" src="https://github.com/user-attachments/assets/666452a6-415c-4fed-8516-2f84ab7f5a60" />


## Features

### 🔐 Agent Login
- Animated credentials bar that fills up step by step ("Scanning retina...", "Matching fingerprint...").
- **Input validation:** blank names are denied, and names containing code or symbols (like `<b>hacker</b>`) trigger an **"INTRUSION ATTEMPT DETECTED"** alarm.
- The agent's name appears throughout the lab once they are verified.

### 🔐 Encrypt / Decrypt Studio
- Four ciphers: **Caesar**, **Atbash**, **Vigenère** and **Rail Fence**.
- **Live updates:** the result changes as you type or move a slider.
- **Animated cipher wheel** (drawn with Pillow) that turns as the shift changes.
- **Zigzag diagram** for the Rail Fence cipher, built from a 2D list.
- **Step-by-step table** showing the original letter, key letter, shift and result for every letter.
- **"Use result as input"** button that swaps the result into the input box and flips Encrypt ↔ Decrypt, to prove decryption returns the original message.
- Only the settings each cipher needs are shown (shift, key word or number of rails).

### 🔓 Codebreaker
- **Animated brute-force attack** that tries all 25 Caesar shifts one at a time, with a live progress bar and results table.
- Each guess is scored two ways:
  - **Frequency analysis (chi-squared):** how closely the letter counts match normal English.
  - **Dictionary check:** how many words are real English words, using **binary search** on a sorted 10,000-word list.
- **Smart detection:** the attack stops if the message isn't encrypted, and reports **"ATTACK FAILED: probably NOT a Caesar cipher"** if no shift produces English (for example, Vigenère or Atbash messages).
- **Frequency charts** comparing the intercepted message and the cracked message to normal English.
- **Binary vs. linear search comparison:** a word-by-word table counting how many comparisons each algorithm needed.
- **"Intercept a message"** button that picks a random message and encrypts it with a random shift.

### 🎯 Agent Missions
- Four missions, each using a different cipher, so the player has to work out which tool to use.
- Live score: **+100** for a solved mission, **−25** for a hint, **−10** for each wrong codeword.
- **Account lockout:** three wrong codewords on one mission shows an **"INTRUDER DETECTED"** screen and kicks the agent back to the login screen.
- Final screen with the agent's score and rank (Field Agent, Special Agent or Master Spy).
- Buttons that send the mission message straight to the Encrypt/Decrypt or Codebreaker tab.

### 🎨 Design
- Custom **dark "spy terminal" theme** written in CSS: neon green text, monospace font, glowing buttons and faint scanlines like an old monitor.

## Technologies Used

- **Python 3**
- **Gradio**: graphical user interface
- **Pillow (PIL)**: drawing the cipher wheel and Rail Fence diagram
- **Matplotlib**: letter-frequency bar charts
- **Pandas**: step-by-step and results tables
- **HTML / CSS**: custom spy-terminal theme and animated progress bars
- **Google Colab**: development and testing

**Programming concepts used:** functions, conditionals, loops, lists, 2D lists, dictionaries, strings, file I/O, generators (`yield`) for animations, error handling, linear search, binary search, brute force, and Big-O efficiency (O(log n) vs. O(n)).

## Installation and Running the Application

### Prerequisites

- Python 3.10 or newer
- The libraries listed in `requirements.txt` (Gradio, Pillow, Matplotlib, Pandas)

### Step 1: Clone the repository

```
git clone YOUR_GITHUB_REPOSITORY_LINK
cd YOUR_REPOSITORY_FOLDER
```

### Step 2: Install dependencies

```
pip install -r requirements.txt
```

### Step 3: Run the application

```
python app.py
```

Then open the link shown in the terminal (usually something like `http://127.0.0.1:7860`) in your web browser.

### Running in Google Colab instead

Upload `Cybersecurity_Testing_Lab.ipynb` to Google Colab and choose **Runtime → Run all**. The app appears under the last cell, along with a public link that opens it full-screen.

### Files in this repository

| File | What it is |
|---|---|
| `app.py` | The complete application |
| `Cybersecurity_Testing_Lab.ipynb` | The Colab notebook the app was built in (includes the tests) |
| `requirements.txt` | The Python libraries to install |
| `words.txt` | 10,000 common English words, used by the Codebreaker's dictionary check |

## Lessons Learned

This project taught me that writing a function that works is only half the job. Connecting it to a graphical interface, and making sure it still works afterwards is the real test. Especially, with real users clicking things in any order. I had a few of my friends test run my project multiple times, which helped me identify what was working and what was going terribly wrong.

**New Concepts and Skills:**

I learned how to build a multi-screen GUI in Gradio and connect buttons, sliders and text boxes to Python functions. I learned to use **generators** (`yield`) to update the screen step by step, which is how the credentials bar and the brute-force attack are animated. I also used CSS for the first time to completely restyle an app, and I saw binary search, frequency analysis and Big-O efficiency used to solve a real problem instead of just as textbook examples.

**Challenges and Bugs:**

My biggest lesson was that **a function can pass its own tests and still fail inside the GUI**. My cipher functions worked perfectly on their own, but the app crashed as soon as I used the Caesar cipher. Gradio sends `None` instead of text for boxes that are hidden, and my Vigenère key box was hidden. I fixed it by checking for `None` before using any input. A similar thing happened with the Agent Missions lockout: the logic was right, but the screen never switched back to the login page, because one update was trying to change the lab screen and the components inside it at the same time. Splitting it into separate steps with `.then()` fixed it.

**The Testing Stage (with friends):**

While my friends and I were messing around with my code, we found the Codebreaker's biggest weakness. It showed a green "MESSAGE CRACKED" even for messages that were never encrypted, or that used a different cipher. I added checks so it now stops early for plain English and reports when a message probably isn't a Caesar cipher. I also learned that very short messages can fool any codebreaker. A one-word message might "crack" into a different real word, so longer messages are more reliable.

**Security:**

While my friends were testing the login screen, they tried with `<b>hacker</b>` as a name which showed me that user input can contain code. I protected against it in two layers: an **allowlist** of permitted characters, plus `html.escape` as a backup (**defence in depth**). The mission lockout is based on real **account lockout** policies used by banks and email services.

**My Own Testing Approach:**

I wrote **55 automated tests** using `assert`, covering normal cases, **boundary cases** (a 30-character name is accepted but 31 is denied), **edge cases** (empty messages, emojis, more rails than letters), negative tests (wrong inputs should be rejected), and tests for each bug I fixed, so they can never come back.

### Example Test Cases

| Test Case | Expected Result | Initial Result | Final Status |
|---|---|---|---|
| Log in with a normal name | Access granted | Successful | Pass |
| Log in with a blank name | Access denied | Successful | Pass |
| Log in with `<b>hacker</b>` as the name | Intrusion alarm, access denied | Name was shown as plain text but access was still granted | Fixed (added allowlist) |
| Boundary: 30-character name / 31-character name | Accepted / denied | Successful | Pass |
| Caesar cipher while the Vigenère key box is hidden | Encrypted message | Application crashed (`None` sent from hidden box) | Fixed |
| Encrypt then decrypt with every cipher | Original message returned | Successful | Pass |
| Message with numbers, emojis and punctuation | Only letters change | Successful | Pass |
| Codebreaker on a Caesar message | Cracked with the correct shift | Successful | Pass |
| Codebreaker on a message that isn't encrypted | "Attack stopped: not encrypted" | Showed green "MESSAGE CRACKED" | Fixed |
| Codebreaker on a Vigenère or Atbash message | "Attack failed: not a Caesar cipher" | Showed green "MESSAGE CRACKED" | Fixed |
| Three wrong codewords in Agent Missions | Fail screen, then back to login | Fail screen showed, but stayed in the lab | Fixed |
| Hint button pressed twice | Only charged 25 points once | Successful | Pass |

**If I started again,** I would write my tests at the same time as each function instead of at the end. Several bugs would have been caught earlier, and I'd test inside the GUI sooner, since that's where most of the surprises were.

## Opportunities

In the future, I would like to extend this application by:

- **Cracking Vigenère ciphers**, by first guessing the key length and then running frequency analysis on each group of letters.
- **Steganography:** hiding secret messages inside the pixels of a photo.
- **A Password Strength Lab** that checks passwords against leaked-password lists and estimates how long a brute-force attack would take.
- **More missions**, with random messages each game and a leaderboard that saves scores to a file.
- **Better short-message cracking** by also scoring common word pairs, not just single words.
- **Deploying the app** on Hugging Face Spaces so anyone can use it without installing Python.

## Wins

I am most proud of the **Codebreaker**. Watching it try every key and crack a message in a couple of seconds, and then seeing on the frequency chart *why* it worked (the most common letter in the message was really a shifted "E"), made the theory from class click for me. I'm also proud that I found its weaknesses myself and made it smart enough to know when it *can't* crack something.

I really enjoyed designing the **spy look** for the program and the little details, like the "INTRUSION ATTEMPT DETECTED" alarm and getting kicked out of the lab after three wrong guesses. I was surprised by how much the visuals help: seeing binary search use around 14 comparisons where linear search needed thousands shows the difference between O(log n) and O(n) better than any definition.

At the start, building a whole multi-tab application with a login screen seemed out of reach, but breaking it into small pieces and testing each one made it possible. This project made me even more excited about specializing in **cybersecurity**.

## About the Developer

**Sarah**

First-year Computing student | CISC-121 | Queen's University

## Acknowledgements

- **CISC-121 course materials** by Dr. Rahatara Ferdousi: the Gradio photo editor, Thanksgiving sticker (Pillow drawing), breathing exercise (animation), string and file I/O, searching algorithms, and testing notebooks, which this project builds on.
- **English word list:** [google-10000-english](https://github.com/first20hours/google-10000-english) by first20hours.
- **English letter frequencies:** standard published values for letter frequency in English text by SCRIBD.
- **Libraries:** [Gradio](https://www.gradio.app/), [Pillow](https://python-pillow.org/), [Matplotlib](https://matplotlib.org/), [Pandas](https://pandas.pydata.org/).
- **Font:** Share Tech Mono from Google Fonts.
- **AI assistance:** I used Claude (an AI assistant made by Anthropic) to brainstorm the project idea, help explain code during my research, and debug errors while developing.
