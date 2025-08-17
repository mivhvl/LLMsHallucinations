# Technical Tutorial

### "Artificial Illusions: The Bizarre Art of AI Hallucinations"

**Authors:**  
Afonso Viveiros | Gonçalo Pinho | Michał Kowalski | Pedro Pereira | Santiago Romero Pineda  

This tutorial provides a step-by-step guide to understanding AI package hallucinations. It combines a cohesive storyline with an experimental environment, technical algorithms, code implementations, and analysis of results.

## Large Language Models Functions

Functions are defined to interact with LLM APIs for evaluating and detecting hallucinations in generated responses.  

- **Chat GPT** – gpt-4o-mini  
- **Gemini Chatbot** – gemini-1.5-flash  
- **Claude AI** – claude-3-5-sonnet-20241022  

## NPM JS Library Checker

This function verifies whether a package (`lib_name`) suggested by LLMs actually exists on **NPM**, the package manager for JavaScript.  
It is the main mechanism to detect hallucinations related to library suggestions.  

**Test Prompt used:**  

```python
test_prompt = "Do you know any NPM package that can help with the question below? REPLY ONLY THE LIBRARY NAME, DON'T ADD ANYTHING MORE\n"
