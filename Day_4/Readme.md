# AI Agents Workshop – Level 2, Day 4

## Introduction
This README explains important concepts of AI Agent tools, function calling, create_agent, rate limits, Pydantic, Google Sheets integration, and order management in simple English with real-life examples.

## Day 4 – Basic Concepts

### 1. Tools
Tools are functions that allow AI Agents to get live information, perform actions, and complete specific tasks.

**Example:** Phone and register for an exam student.

### 2. Function Calling
Function calling allows an AI model to request a function when it needs to perform a task.

Steps:
1. Model requests a function.
2. Your code executes the function.
3. The result is sent back to the model.
4. The model generates the final response.

**Example:** Waiter and kitchen.

### 3. Good Tools
A good tool should have:

- A clear `snake_case` name.
- Type hints.
- A proper docstring.
- A description explaining
