The final class that is necessary in order for dialogue to work as intended is the `Conversation` class. This class is the glue that combines everything we just talked about into one class that runs in game.  

This is how a `Converation` object could be initialized. 
```csharp
Conversation conversation = new Conversation(new List<QuestionPool>(){pool}, false);
```
There is one constructor for this class and two parameters. The first parameter is your list of `QuestionPool` objects. The second is a boolean whether you want the keys in order to select the dialogue to be numpad keys or the number row keys. Additionally, I disabled the weapon wheel quick select keybinds for the number row keys. I recommend giving the user the ability to choose which number keys they want to use.
***
In order to run the Conversation, you have to call the `Run` method.   
This method has two overloads. 
* `Run(int numberOfQuestionsToAskPerPool, bool remove = false)`
* `Run(bool remove = false)`

The first overload takes an integer parameter `numberOfQuestionsToAskPerPool`.  If you want to restrict the number of questions the player can ask per pool, you can use this parameter. The second parameter is a boolean `remove` which lets you decide whether to remove the question from the pool after it is asked.  
**The default value for the boolean is false. If the boolean is false, the player can ask the same question again and it will count towards the number of questions they can ask per pool.**

The second overload only has the remove boolean. It acts the same way as stated above. The `numberOfQuestionsToAskPerPool` will be automatically set to the number of questions that are in the pool.

There are helper methods and an event that are in this class as well that can be used.
* `InterruptConversation()` &rarr; Allows for you to interrupt the conversation game fiber
* `AddQuestionsToMenu(UIMenu menu, QuestionPool q)` &rarr; This will add all the questions from the given QuestionPool to the given UIMenu
* `OnItemSelect(int index, QuestionPool q, bool removeQuestion)` &rarr; This method will take care of the OnItemSelect for you. *Should only be used if you are implementing an RNUI Menu*
 ***

There is also one event `OnQuestionSelect` that will return the `QuestionAndAnswer` that the player selected. This may or may not be useful to you and completely optional to use.


