The class that really is the backbone for the whole system is the `QuestionAndAnswer` class. The name really explains most of it. It is a class that contains a question, an answer, *and* an effect. 

Using the `QuestionEffect` enum, each question will have an effect that in the end can affect the end result of the conversation. This is the enum.   

```csharp
public enum QuestionEffect
{
    Positive,
    Neutral,
    Negative
}
```
This is an example of a `QuestionAndAnswer` object being initialized. 
```csharp
QuestionAndAnswer qanda = new QuestionAndAnswer("~g~You~s~: Do you know what happened to this person?",QuestionEffect.Neutral,
              "~r~0~s~: I don't know, I just found them here and called you guys right away!");
```
