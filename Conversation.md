The final class that is necessary in order for dialogue to work as intended is the `Conversation` class. This class is the glue that combines everything we just talked about into one class that runs in game.  

This is how a `Converation` object could be initialized. 
```csharp
Conversation conversation = new Conversation(new List<QuestionPool>(){pool}, false);
```
There is one constructor for this class and two parameters. The first parameter is your list of `QuestionPool` objects. The second is a boolean whether you want the keys in order to select the dialogue to be numpad keys or the number row keys. Additionally, I disabled the weapon wheel quick select keybinds for the number row keys. I recommend giving the user the ability to choose which number keys they want to use.
***
In order to run the Conversation, you have to call the `Run` method.   
This method is overloaded. It has two overloads. The first overload takes an integer parameter `numberOfQuestionsToAskPerPool`.  
If you want to restrict the number of questions the player can ask per pool, you can use this parameter. 
