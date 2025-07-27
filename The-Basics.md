## Implementing Dialogue in C#

After you have exported the json file from the web editor, the next step is to load the json file into your plugin/callout pack. For the examples on this page, I will be using a sample callout. There are three main lines that you will be using for basic function.

```cs
Conversation convo = Loader.LoadDialogue(string filePath, UIMenu menu);
convo.Init();
convo.Run();
```
**All dialogue must be present within the `Plugins/DialogueSystem` folder. Thus, when inputting your file path, please remove that. For example, if your filepath was `Plugins/DialogueSystem/AwesomeCalloutPack/CarTheft/dialogue.json`, all you would have to put in Loader.LoadDialogue is `AwesomeCalloutPack/CarTheft/dialogue.json`.**

### Loading Dialogue
```cs
 internal Conversation convo = null;
   
 public override bool OnBeforeCalloutDisplayed()
 {
    convo = Loader.LoadDialogue("ExampleCallouts/dialogue.json", myMenu);
    return base.OnBeforeCalloutDisplayed();
 }
```

### Using Dialogue
After loading dialogue, there are only two more lines you need to add before it is complete. `convo.Init()` can be run at any time. There is some setup that happens in this function. This will be more important later down the line when I add the ability for you to add variables to your dialogue. 

`convo.Run()` is when I subscribe to the `OnItemSelect` event of the UIMenu that you provided me in the LoadDialogue function. I do it this way because if you use the same menu for the entire callout pack, I do not want to interfere with anything. Thus, only call this function when the conversation is close to taking place.