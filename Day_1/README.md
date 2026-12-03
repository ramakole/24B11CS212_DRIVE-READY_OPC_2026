# LLM and Generative AI – Basic Concepts

## Introduction
This README explains the basic concepts of Large Language Models (LLMs), APIs, and AI Engineering in simple English with real-life examples.

## Basic Concepts

### 1. Why Now?
AI models are now available through APIs, so developers can easily use ready-made models without building them from scratch.

**Example:** Swiggy instead of opening a restaurant.

### 2. LLM (Large Language Model)
An LLM predicts the next token based on the given input. It repeats this process to generate a complete answer.

**Example:** Super autocomplete.

### 3. Token
A token is a small unit of text. One token is approximately ¾ of a word.

Tokens are used to measure API costs and input/output limits.

**Example:** Lego bricks.

### 4. Temperature
Temperature controls how creative or predictable the AI response is.

- Low temperature: More focused and predictable answers.
- High temperature: More creative and varied answers.

**Example:** Strict evaluator vs. creative teacher.

### 5. No Memory
An LLM does not automatically remember previous conversations in a normal API call. Our code must send the conversation history again when needed.

**Example:** Doctor and receptionist.

### 6. Context Window
The context window is the maximum amount of text (tokens) a model can process at one time. It includes both input and output.

**Example:** A 5-litre bottle.

### 7. Hallucination
Hallucination happens when AI generates information that sounds correct but is actually false.

We can reduce it by providing reliable facts and checking the answers.

**Example:** Bluffing in a viva vs. an open-book exam.

### 8. AI Engineer
An AI engineer builds applications using existing AI models instead of creating the entire model from scratch.

**Example:** Builds the car, not the engine.

### 9. API Call
An API allows our application to communicate with an AI model.

Usually, we create the client once and call `create()` whenever we need a new response.

**Example:** Set up the phone, then make a call.

## Conclusion
These concepts help beginners understand how LLMs work and how AI engineers use existing models to build real-world applications.
