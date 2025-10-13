# 🧩 Mad Libs Text Replacer

A simple yet fun **Mad Libs** program written in Python that lets users add their own words (adjectives, nouns, verbs, or adverbs) into text templates.  
The program automatically detects all `.txt` files in the current directory, identifies placeholder words (like `noun`, `verb`, `adjective`, `adverb`), and replaces them with user-provided input to generate a hilarious, personalized story.

---

## 🚀 Features

- Automatically detects all `.txt` files in the current folder.
- Reads and displays file contents for user convenience.
- Prompts the user to input replacement words for every occurrence of `adjective`, `noun`, `verb`, or `adverb`.
- Saves the completed Mad Libs story into the same file after replacements.
- Simple and beginner-friendly — perfect for learning file I/O and string manipulation in Python.

---

## 🛠️ Requirements

- Python 3.x
- Basic understanding of terminal or command prompt

No external libraries are required — only Python’s built-in modules (`os`, `re`, etc.) are used.

---

## 📦 Installation

1. Clone or download this repository:
   ```bash
   git clone https://github.com/Benedictosefaosei/mad-libs.git
   cd mad-libs
   ```

Place one or more .txt files in the same directory.
Example file:

Today I went to the noun and saw a adjective dog verb quickly.

Make sure your script file (e.g., madlibs.py) is in the same directory.

▶️ Usage

Run the script from your terminal:

python madlibs.py

Then follow the prompts to enter your own words.
Example:

Enter the noun: park
Enter the adjective: funny
Enter the verb: ran
Enter the adverb: quickly

Once completed, your .txt file will be updated automatically with your customized story!

🧠 Example Output

Original File (story.txt):

The adjective cat decided to verb over the noun very adverb.

User Input:

Enter the adjective: lazy
Enter the verb: jump
Enter the noun: fence
Enter the adverb: quickly

New File Content:

The lazy cat decided to jump over the fence very quickly.

⚠️ Common Issues

FileNotFoundError – Ensure your .txt files are in the same folder as the Python script.

SyntaxError – If using Python 3, make sure you use input() instead of raw_input().

os.listdir typo – The correct function is os.listdir('.') (not os.listdirs).

🧩 Updated Script (Python 3 Compatible)

Here’s the corrected version of your script for Python 3:

import os

words = ['adjective', 'adverb', 'noun', 'verb']

# List all .txt files in current directory

for filename in os.listdir('.'):
if filename.endswith('.txt'):
with open(filename, 'r') as file:
content = file.read()
print("\nOriginal Text:\n", content)

        # Replace placeholders with user input
        for w in words:
            while w in content:
                replacement = input(f"Enter a {w}: ")
                content = content.replace(w, replacement, 1)

        # Write the updated content back to file
        with open(filename, 'w') as file:
            file.write(content)

        print(f"\n✅ Story updated and saved in '{filename}'!")

💡 Future Enhancements

Add GUI support with Tkinter.

Generate new output files instead of overwriting originals.

Use regex to handle case-sensitive replacements.

Allow users to select which .txt file to modify.

📜 License

This project is open-source under the MIT License.
You’re free to use, modify, and distribute it for educational or personal purposes.

👨‍💻 Author

Your Name
Python Developer | Learning Automation & File Handling
📧 [your.email@example.com
]
🌐 https://github.com/your-username
