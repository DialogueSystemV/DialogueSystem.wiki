The `QuestionPool` class is a list of `QuestionAndAnswer` objects. This pool will be displayed as the choices the player can choose from.  

This is how a `QuestionPool` would be initialized.  

```csharp
QuestionPool pool = new QuestionPool(
        new List<QuestionAndAnswer>()
        {
            new QuestionAndAnswer("~g~You~s~: Do you know what happened to this person?",QuestionEffect.Neutral,
                "~r~John Doe~s~: I don't know, I just found them here and called you guys right away!"),
            new QuestionAndAnswer("~g~You~s~: Do you know who this is?",QuestionEffect.Neutral,
                "~r~John Doe~s~: I don't know anything about them, sorry I wish I could help more."),
            new QuestionAndAnswer("~g~You~s~: Where are you coming from?",QuestionEffect.Neutral,
                "~r~John Doe~s~: That does not matter. Focus on the person that is lying on the floor DEAD RIGHT NOW!"),
            new QuestionAndAnswer("~g~You~s~: You seem very agitated. Do you need some water or anything?", QuestionEffect.Neutral,
                "~r~John Doe~s~: No. I am fine. Please leave. I do not want to talk to you anymore.")
        }
    );
```
***
There are some helper methods for this class.
- `bool IsValidIndex(int index)` &rarr; Returns whether the index is valid in the `QuestionAndAnswer` list
- `string GetAnswer(int index)`  &rarr; Returns the answer for a given index
- `QuestionEffect GetEffect(int index)` &rarr; Returns the effect for a given index
- `string GetQuestion(int index)`  &rarr; Returns the question for a given index 

***
String interpolation is possible in your dialouge using this framework. This will allow you to add the ped's name, pronouns, and/or information that is specific to that instance of dialogue. In order to accurately use this feature, you will first have to make a pool. As an example we will use:
```csharp
QuestionPool pool = new QuestionPool(
        new List<QuestionAndAnswer>()
        {
            new QuestionAndAnswer("~g~You~s~: Do you know what happened to this person?",QuestionEffect.Neutral,
                "~r~0~s~: I don't know, I just found them here and called you guys right away!"),
            new QuestionAndAnswer("~g~You~s~: Do you know who this is?",QuestionEffect.Neutral,
                "~r~0~s~: I don't know anything about them, sorry I wish I could help more."),
            new QuestionAndAnswer("~g~You~s~: Where are you coming from?",QuestionEffect.Neutral,
                "~r~0~s~: That does not matter. Focus on the person that is lying on the floor DEAD RIGHT NOW!"),
            new QuestionAndAnswer("~g~You~s~: You seem very agitated. Do you need some water or anything?", QuestionEffect.Neutral,
                "~r~0~s~: No. I am fine. Please leave. I do not want to talk to you anymore.")
        }
    );
```

In this example, there are 0s. Using the `FormatStrings()` method, those 0s will be replaced with the specified string. The specified string will be defined in a `string[]` which is defined as `StringsToFormat`. 

In this example, the 0 will be the name of the suspect that we are talking to. The code below will define the array and call the method.  


```csharp
pool.StringsToFormat = new string[] { _name };
pool.FormatStrings();
```

In the example, we only had 0s. If you wanted to replace a second item, you would add a 1 in the dialogue and add the second item into the array. The string that will be replaced corresponds to the array index.


