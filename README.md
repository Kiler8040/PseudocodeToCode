# PseudocodeToCode



An AI powered tool that helps junior programmers bridge the gap between an idea and its implementation in Python.



\## Why this project?



Learning to program involves two different skills: understanding how to solve a problem and knowing how to express that solution in code. For beginners, the second part can become a barrier, even when they understand the logic behind their solution.



General-purpose AI coding assistants can solve entire problems, sometimes leaving learners with working code they do not understand. This project takes a different approach: \*\*the learner provides the logic, and the AI helps translate it into code.\*\*



The goal is not to replace problem-solving, but to help learners connect algorithmic thinking with real programming syntax.



\## How it works



1\. The learner describes their solution step by step in informal pseudocode.

2\. A custom AI model translates each instruction into Python code, preserving the original instruction as a comment directly above its corresponding code.

3\. The learner reads, tests and experiments with the generated code to understand how their idea works in practice.

4\. The code might not work as they thought so the developer can see where their logic is wrong



No predefined pseudocode syntax is required. The original instructions remain visible in the generated code, making it easier to understand how each step translates into Python.



\### Example



\*\*Input\*\*



```text

Ask the user for a number.

If the number is greater than 10, print "Big".

Otherwise, print "Small".

```



\*\*Expected output\*\*



```python

\# Ask the user for a number.

number = int(input("Enter a number: "))



\# If the number is greater than 10, print "Big".

if number > 10:

&#x20;   print("Big")

\# Otherwise, print "Small".

else:

&#x20;   print("Small")

```



\## Project goals



\- Make the transition from algorithmic thinking to programming easier for beginners.

\- Encourage learners to develop their own solutions instead of outsourcing problem-solving to AI.

\- Translate informal instructions into Python without requiring a rigid pseudocode syntax.

\- Develop and train a specialised encoder-decoder Transformer from scratch using PyTorch.

\- Evaluate the model on unseen instructions through syntax checks and functional tests.



\## Initial scope



The first prototype will focus on fundamental Python concepts:



\- Variables and arithmetic

\- Input and output

\- Conditional statements

\- Loops





\## Project status



This project is currently in the planning and development stage as a personal learning challenge. The aim is to explore Generative AI and Natural Language Processing (NLP) through the development of an educational code-generation tool.



\## Core principle



> Think for yourself. Let AI help you express your solution in code.





