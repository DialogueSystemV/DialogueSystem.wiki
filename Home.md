# Documentation for DialogueSystem
## By Roheat & Vari
This framework is meant to help **YOU** implement dialogue efficiently and easily. This framework allows for you to: 
* Create questions that can have multiple answers
  * Answers will be chosen by conditions **you** set
  * Answers can lead to methods being ran as well
  * Finally, answers can add and delete questions in order to keep fluidity in the conversation
* NOT YET IMPLEMENTED - Create questions with a specified effect:
  * **Positive** - Question will help build trust
  * **Neutral** - No gain or loss
  * **Negative** - Decreases trust between player and other ped
* NOT YET IMPLEMENTED - Create a customizable trust system that will use the questions the player asked and the question effect in order to come up with a final trust level
  * This will allow for you to let the player have control of what happens next instead of `Random.Next()`

