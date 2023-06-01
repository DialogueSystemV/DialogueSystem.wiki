### Documentation for DialogueSystem!
By Roheat
***

#### This framework is meant to help **YOU** implement dialogue efficiently and easily. This framework allows for you to: 
* Create questions with a specified effect:
  * **Positive** - Question will help build trust
  * **Neutral** - No gain or loss
  * **Negative** - Decreases trust between player and other ped
* Create a pool of questions that the player can ask questions from
  * Create many pools in order to have lengthy dialogue with many different outcomes based on what the player chooses
* Create a customizable trust system that will use the questions the player asked and the question effect in order to come up with a final trust level
  * This will allow for you to let the player have control of what happens next instead of `Random.Next()`


