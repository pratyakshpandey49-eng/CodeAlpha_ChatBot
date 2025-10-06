# Smart Rule-Based Chatbot 🤖

Welcome to **SmartBot**, a simple and friendly rule-based chatbot implemented in Python! This chatbot responds to user input using basic if-elif logic to provide greetings, jokes, date/time information, simple math calculations, and more.

---

## Table of Contents

- [Overview](#overview)  
- [Features](#features)  
- [How It Works](#how-it-works)  
- [Usage](#usage)  
- [Extending the Bot](#extending-the-bot)  
- [License](#license)  

---

## Overview

SmartBot is a console-based chatbot designed to engage users through simple natural language commands. It recognizes keywords or phrases and replies accordingly without using advanced machine learning or NLP techniques. It is an educational example demonstrating how to build a rule-based chatbot from scratch.

---

## Features

- **Greeting Responses:** Replies to common greetings like "hi", "hello", or "hey".
- **Date and Time:** Provides the current date or time on request.
- **Programming Jokes:** Shares fun programming-related jokes.
- **Simple Math Operations:** Adds two or more numbers mentioned in the input.
- **Weather Response:** Offers a canned weather reply.
- **Small Talk:** Handles polite interactions such as "thank you" and questions about the bot.
- **Help Command:** Explains what the bot can do.
- **Exit Commands:** Allows clean termination of the chat session.

---

## How It Works

The core function `chatbot_reply(user_input)` processes the user's input by:

1. Converting input to lowercase and trimming whitespace.
2. Matching input against predefined keywords or phrases using if-elif conditions.
3. Returning relevant responses, sometimes chosen randomly from a list.
4. Performing simple number extraction and addition when asked.
5. Providing fallback response if the input is not recognized.

Example snippet:

```python
if user_input in ("hi", "hello", "hey"):
    return random.choice(["Hello there! 👋", "Hey! How can I help you?", "Hi! Nice to see you."])
