## Core Concept

Every dialogue session is guided by five key stages:

1. **Initialization**  
   The system loads all available dialogue data and establishes the **initial pool of questions** that the player can ask. 

2. **Question Selection**  
   The player selects a question from the current pool. This question is then presented to the suspect or NPC for response.

3. **Response Generation**  
   Each question has one or more **possible answers** predefined within the dialogue data.  
   Every answer can include:
   - **Conditions** → Logic that determines if this answer is available (e.g., trust level, previous choices).  
   - **Consequences** → Effects applied when the answer is chosen (e.g., unlocking or disabling future questions, adjusting suspicion levels, or triggering game events).

4. **Pool Update**  
   When an answer is chosen, the DialogueSystem updates the **available pool of questions**.  
   New questions might be unlocked based on conditions met, and irrelevant or already-asked questions may be removed.

5. **Continuation or Conclusion**  
   After the pool updates, the game checks if there are any remaining questions.  
   - If yes → The conversation continues, now with the updated set of available choices.  
   - If no → The dialogue concludes or transitions to a narrative outcome (such as a confession, silence, or ending branch).

---

## Web Editor Integration

To simplify the creation of complex branching dialogues, a [custom built web editor](https://dialoguesystem.vercel.app) is provided. This tool allows you to construct conversations of any depth — visually linking questions, answers, and outcomes.  

While the reference image may not display every nuance (for example, conditional responses or branching triggers), the system fully supports these advanced behaviors. Designers can define what happens when particular answers are selected, specify conditions for unlocking new dialogue paths, or set variables that influence future interactions.

This editor enables rapid experimentation and iteration, allowing you to visualize and fine-tune the flow of interrogation-based or narrative-driven dialogues without manually managing complex link structures.

![image](https://github.com/user-attachments/assets/176ff477-9acf-490b-8b97-d16385eeccc8)

---

## Summary

The **DialogueSystem** provides a flexible, modular framework for building branching conversations that react dynamically to player input. By combining:
- Structured dialogue data (questions and answers),  
- Conditional logic,  
- Consequence-driven state updates, and  
- A robust visual editor,  

you can create natural, evolving conversations where the outcome truly depends on how the player chooses to engage.