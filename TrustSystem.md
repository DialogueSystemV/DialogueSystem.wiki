SYSTEM NOT YET IMPLEMENTED INTO DIALOGUE SYSTEM 2.0
This class may have piqued your interest when you were reading the Introduction page. This class will help you decide what scenario to choose instead of having random scenarios. 

The trust system has one constructor with 5 parameters. The parameter list and example is as follows.

* `Conversation conversation` &rarr; The `Conversation` object that you want the TrustSystem to be attached to
* `int[] effectArray` &rarr; This is the effectArray that will be used to apply the different weightages to the different questions. **THIS HAS TO BE IN THE ORDER OF NEGATIVE EFFECT WEIGHTAGE, NEUTRAL EFFECT WEIGHTAGE, POSITIVE EFFECT WEIGHTAGE OR YOUR SYSTEM WILL BE MESSED UP**
* `int positiveThreshold` &rarr; This will be the threshold to determine whether the final effect of the conversation is positive or neutral. It is inclusive.
* `int negativeThreshold` &rarr; This will be the threshold to determine whether the final effect of the conversation is negative or neutral. It is also inclusive.
* `int trustLevel` &rarr; The starting trust level

How to initialize a TrustSystem object?
```csharp
TrustSystem trustSystem = new TrustSystem(new int[] {-3,0,3}, -5, 5, 0)
```

As usual, there are helper methods and an event.
* `CalculateEffect()` &rarr; Can be used at any time in order to calculate the trust level. Will return a QuestionEffect.
* `CalculateFinalEffect(Action[] arrayOfEffects)` &rarr; This will calculate the final effect of the conversation, interrupt the conversation, and run the method specified.
***
There is one event `OnTrustLevelChanged` that will return the new trust level which is a QuestionEffect.

*** 

THIS SYSTEM IS COMPLETELY OPTIONAL. THE DIALOGUE SYSTEM CAN BE USED WITHOUT THE TRUST SYTEM.
