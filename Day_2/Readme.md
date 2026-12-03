# Generative AI – Day 2: Basic Concepts

## Introduction
This README explains important concepts of LLMs, prompt engineering, Python, JSON, memory, functions, and error handling in simple English with real-life examples.

## Day 2 – Basic Concepts

### 1. Messages and Roles
Messages define who is speaking in a conversation.

- **System:** Gives instructions to the AI.
- **User:** Asks questions.
- **Assistant:** Provides answers.

**Example:** A drama script.

### 2. System Prompt
A system prompt tells the AI how to behave and respond.

It contains:
- Role
- Facts
- Rules
- Format

**Example:** First-day briefing.

### 3. Few-Shot Prompting
Few-shot prompting means providing a few examples to help the AI understand the expected output format.

**Example:** Showing a cashier two bills.

### 4. JSON Output
JSON is a structured format used to store and exchange data.

We can ask the AI to return specific fields and use `json.loads()` in Python to convert JSON text into a Python dictionary.

**Example:** Application form, not a letter.

### 5. Memory by Hand
LLMs do not automatically remember previous API conversations. We can maintain memory by:

- Appending new messages.
- Sending conversation history.
- Removing older messages when needed.

**Example:** Reading the notebook aloud.

### 6. Dictionaries and JSON
A Python dictionary stores data in key-value pairs.

The `.get()` method retrieves a value without causing an error if the key is missing.

**Example:** Phone contacts.

### 7. Functions
A function is a reusable block of code that performs a specific task.

Good functions use:
- One clear job.
- Type hints.
- Docstrings.

**Example:** Labelled vending machine.

### 8. Decorators
A decorator adds extra functionality to an existing function without changing its original code.

`@d` is equivalent to `f = d(f)`.

**Example:** Gift wrapping.

### 9. Try and Except
`try` and `except` are used to handle errors in Python without stopping the entire program unexpectedly.

We should catch specific errors and display polite messages.

**Example:** Safety net.

## Conclusion
Day 2 helps us understand how to manage AI conversations, create structured outputs, write reusable Python code, and handle errors effectively.
