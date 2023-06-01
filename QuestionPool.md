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
