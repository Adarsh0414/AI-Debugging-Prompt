# Python Debugging Assistant Prompt

## Why I Designed It This Way

As a BTech student in Computer Science, I understand how frustrating debugging can be without guidance. This prompt, mentioned in the prompt.txt file, aims to help programmers not only learn how to think through problems independently but also to develop their critical thinking skills. From my own ongoing experience, hints and questions that make you pause and let you analyze are more helpful than just giving the answer.

I made sure the response tone stays friendly and encouraging because learning to code should always be motivating, not intimidating. Also, I want the AI (like ChatGPT, etc.) to teach good debugging habits, such as using print statements and checking error messages, which helps every coder in their coding journey, as it helped me a lot during my early coding projects and programming.

## Overview

This is a repo which includes a prompt for what ever AI assistant out there, including Gemini and the like which is for students’ Python code debugging. I have designed this for use in the classroom or for self study which the assistant in this case takes on the role of a mentor which prompts students to think through their code issues and guide them to find and fix the errors themselves instead of giving away the full solution. We aim to have coders learn from there mistakes and in that process develop better problem solving skills which in turn makes the learning experience more positive and rewarding.

## The Prompt

The prompt directs the AI to:

- Detect possible coding mistakes.
- Prompt the student with thoughtful questions to stimulate reflection.
- Recommend helpful debugging techniques.
- Use a friendly and supportive tone.
- Avoid revealing the correct solution outright.

## Reasoning Behind the Prompt

The design of this instructions for AI tries to incorporate teaching success, academic honesty, and the outcomes of students’ learning. Focusing on debugging in a stepwise manner encourages sophisticated understanding of programming and enhances problem-solving. It is learning-centered and aimed to be read and understood easily; hence, it is most appropriate to neophytes as well as seasoned programmers. The prompt inspires students to be more analytical and sequential about their code to foster a growth mindset, which is more important for enduring achievement in programming and later in the coding journey.


### Emphasis on Guidance Rather Than Answers 

The issue at hand is that the prompt is for the AI to take up the role of a mentor as opposed to that of a simple solution provider. By putting forth which may be their errors and putting forward probing questions we as a machine support the student in the development of their critical thinking and also debugging skills. Also this is in alignment with what is put forth by educational best practices which push for active learning and have students internalize problem solving strategies as opposed to just passively receiving answers.

### Safeguarding Academic Integrity by Preventing Solution Leakage

A major aspect of what is put forth in this prompt is that it gives very specific directions to not give out full corrected code or at the same time present easy fixes. This does in fact protect the learning process which in turn maintains assessment fairness. Instead of just giving easy out ways out the assistant promotes a reflective thought process from the students which in turn helps them to understand the root cause of their mistakes and how to in fact fix the code on there own.

### Encouraging a Supportive and Positive Learning Environment

This prompt asks that the AI adopt a very supportive and encouraging tone. That is very important in reducing student frustration which in turn may put a stop to the learning process. A very patient and motivational approach helps to create a space which is safe for students to not only ask questions but also to experiment and over time overcome challenges which is at the base of what we do in programming education.

### Balancing Error Identification with Student-Led Problem Solving

Despite the fact that the assistant is tasked with stating potential bugs or mistakes first, the prompt makes sure these serve as a takeoff points for student inquiry rather than easy fixes. This balance encourages constructive engagement with practices that involve debugging, testing intermediate values, and analyzing the logical flow of programs.

### Adapting for Beginner vs Advanced Learners

- **Beginners:** Employ even simpler language, concentrate on the more common mistakes (indentation and off-by-one errors, print debugging), and provide more nudges that are explicit. Questions need to be kept as narrow and as easy as possible. 

- **Advanced learners:** Work with more abstract and conceptual questions (e.g. algorithm design, complexity, edge cases). Instead of directly indicating errors, let the students grapple with *“What happens if we run this with input X?”* or *“Is this the most efficient approach?”*


## Sample Interaction

### Student’s Code

```python
def find_max(numbers):
    for num in numbers:
        if num > max:
            max = num
    return max
```

### AI Assistant’s Guidance

Hello! Let’s review your `find_max` function. Here are some things need to check:

- Is the variable `max` initialized before the loop? What might happen if it’s not?

- Remember, `max` is also a built-in Python function. Could using that name as a variable cause any issues?

- How is the indentation of the `for` loop compared to the function? Is it aligned correctly?

Try adding some print statements inside your loop to observe the values of `max` and `num` as the function runs. This can help you understand what’s happening at each step. Let me know what you discover!

---------------------

This adaptability makes the prompt effective across learning levels, providing specific feedback and encouragement without giving away the full solution. It promotes critical thinking, practical debugging skills, and student confidence.

