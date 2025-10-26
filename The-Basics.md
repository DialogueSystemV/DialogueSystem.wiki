# Implementing Dialogue in C\#

Once you’ve exported your dialogue from the **Web Editor**, the next step is to **load and run your conversation** within your plugin or callout pack.  

This section covers how to load, initialize, and run a dialogue at runtime using the DialogueSystem.  
We’ll use examples from a simple sample callout for clarity.

---

## Basic Syntax

The three most important lines you’ll use for basic functionality are:

```csharp
Conversation convo = Loader.LoadDialogue(string filePath, UIMenu menu);
convo.Init();
convo.Run();
```

Here’s what each line does:

| Line | Description |
|------|--------------|
| `Loader.LoadDialogue(filePath, menu)` | Loads and parses the exported JSON dialogue file into a `Conversation` object. You’ll pass a relative file path (explained below) and the `UIMenu` instance you plan to use for selecting dialogue options. |
| `convo.Init()` | Performs initial setup — creating internal data structures, preparing conditions, and initializing any variables or states related to the conversation. |
| `convo.Run()` | Subscribes to your menu’s `OnItemSelect` event and begins listening for player input related to dialogue choices. This prepares the system to manage dialogue flow dynamically. |

---

### File Path Notes

When specifying a path to your JSON file, **use the path relative to the `Plugins/DialogueSystem/` folder**.

For example, if your JSON file is located at:

```
Plugins/DialogueSystem/AwesomeCalloutPack/CarTheft/dialogue.json
```

Then your `LoadDialogue` call should look like this:

```csharp
convo = Loader.LoadDialogue("AwesomeCalloutPack/CarTheft/dialogue.json", myMenu);
```

This format makes your dialogue references much cleaner and ensures portability across different callout packs.

---

## Loading Dialogue

Below is an example showing how to load a dialogue file inside a callout class before the callout is displayed:

```csharp
internal Conversation convo = null;

public override bool OnBeforeCalloutDisplayed()
{
    convo = Loader.LoadDialogue("ExampleCallouts/dialogue.json", myMenu);
    return base.OnBeforeCalloutDisplayed();
}
```

### How It Works

- The `Loader` reads your exported dialogue JSON and creates a `Conversation` object that stores all questions, answers, and link relationships.
- The `UIMenu` you pass into `LoadDialogue` acts as the **interface layer** between your player and the dialogue system — letting choices appear as interactive menu items.
- This setup allows each callout to have its own dialogue without interfering with others.

---

## Using Dialogue

After loading the dialogue, you only need two additional function calls for the system to run smoothly.

### Initialize – `convo.Init()`

This method sets up everything required for the conversation logic to function correctly, including:

- Loading question/answer data into memory  
- Preparing default states or variables  
- Running any startup conditions (e.g., filtering out unavailable topics)

You can safely call `Init()` at any point before you plan to run your conversation.  
Later versions of the system will allow you to define **custom variables** within your dialogue, making this step even more significant as variable initialization will happen here.

### Run – `convo.Run()`

Calling `Run()` effectively **starts listening for interaction events** by subscribing to the `OnItemSelect` event of your supplied `UIMenu`.

This function:
- Binds the conversation logic to the menu’s selection system  
- Ensures that selecting a question triggers the corresponding answer sequence  
- Manages the dynamic updating of available dialogue options as the conversation evolves  

> **Important:**  
> `convo.Run()` **does not open the menu for you.**  
> It merely connects the dialogue logic to it.  
> This design choice prevents conflicts — especially when the same menu instance is reused throughout a callout pack. You can decide when and how to display it, maintaining full control of your user interface flow.

---

## Full Example

```csharp
internal Conversation convo = null;

public override bool OnBeforeCalloutDisplayed()
{
    convo = Loader.LoadDialogue("ExampleCallouts/dialogue.json", myMenu);
    convo.Init();
    return base.OnBeforeCalloutDisplayed();
}

public override void OnCalloutAccepted()
{
    base.OnCalloutAccepted();

    // When ready to start the conversation
    convo.Run();

    // Show your UIMenu at the desired time
    myMenu.Visible = true;
}
```

This example:
- Loads the dialogue before the callout starts.  
- Initializes the conversation so it’s ready to use.  
- Runs the dialogue logic once the player is ready to interact.  
- Lets you manage when to open or hide the menu to match your gameplay sequence.

---

## Best Practices

- **Reusability:** Use the same menu across multiple dialogues if possible, but avoid running multiple active `Conversation` instances at once.   
- **Testing:** Verify each dialogue path via the web editor first to ensure all question links and conditions are valid.  
- **Performance:** Keep the `Init()` call outside of your main update loop — call it only once per session.