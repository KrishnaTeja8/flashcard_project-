# Flashy: French-English Flashcard App

**Flashy** is a simple and interactive flashcard application built with **Python** and **Tkinter**. It helps users learn French words and their English translations in a fun and efficient way. Users can flip cards to see the English meaning and mark words as "known" to track their learning progress.

---

## Features

* Randomly displays French words on flashcards.
* Automatically flips cards to show the English translation after 3 seconds.
* Allows users to mark words as "known" or "unknown".
* Saves the progress in a CSV file (`words_to_learn.csv`) so you can resume learning later.
* Simple, clean GUI using **Tkinter**.

---

## Screenshots

**Front of the card (French word):**
![Card Front](images/card_front.png)

**Back of the card (English word):**
![Card Back](images/card_back.png)

**Buttons:**

* ❌ Unknown / Next word
* ✅ Known

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/yKrishnaTeja8/flashy.git
cd flashy
```

2. Install the required packages (if not already installed):

```bash
pip install pandas
```

3. Make sure you have the following file structure:

```
flashy/
│── data/
│   ├── french_words.csv
│   └── words_to_learn.csv  (optional, auto-generated)
│── images/
│   ├── card_front.png
│   ├── card_back.png
│   ├── wrong.png
│   └── right.png
│── main.py
└── README.md
```

---

## Usage

Run the application with:

```bash
python main.py
```

* A French word will appear on the card.
* Wait 3 seconds to see the English translation.
* Click ✅ if you know the word to remove it from your learning list.
* Click ❌ to skip to the next word without removing it from the list.

---

## How It Works

1. Loads words from `data/words_to_learn.csv`. If it doesn't exist, it loads from `data/french_words.csv`.
2. Randomly selects a word and displays it on a flashcard.
3. Automatically flips the card after 3 seconds to show the English translation.
4. Updates the CSV file when a word is marked as known.

---

## Dependencies

* Python 3.x
* Tkinter (usually included with Python)
* Pandas


