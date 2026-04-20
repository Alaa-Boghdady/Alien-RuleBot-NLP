# Alien-RuleBot-NLP
A Rule-based Chatbot implemented in Python using Regular Expressions (Regex) to simulate an alien conversation.

# Alien Rule-Bot (NLP with Regex) 👽

## 📌 Project Overview
This project is a Python-based chatbot that uses **Pattern Matching** and **Regular Expressions (Regex)** to interact with users. The bot takes on the persona of an alien visiting Earth to learn about human life.

## 🛠️ How it Works
Unlike AI models that require heavy training, this bot operates on a **Rule-based engine**:
* **Intent Recognition:** It uses the `re` (Regular Expression) library to identify user goals (Intents) from their input.
* **Regex Patterns:** Each intent is mapped to a specific regex pattern (e.g., `r'.*\s*your planet.*'`).
* **Randomized Responses:** To make the conversation feel natural, the bot selects responses randomly from predefined tuples.

## 💻 Technical Stack
* **Language:** Python 3.x
* **Core Library:** `re` (Regular Expressions)
* **Logic:** Object-Oriented Programming (OOP) using Classes.

## 📁 Repository Structure
* `rule_bot.py`: The main script containing the `RuleBot` class.
* `README.md`: Project documentation and logic explanation.
