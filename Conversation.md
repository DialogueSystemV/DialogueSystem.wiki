# Conversation Class Documentation

The `Conversation` class represents a conversation in a dialogue system. It manages the flow of the conversation, tracks the current node, and updates the conversation menu based on the available options.

### Properties

#### `public Graph graph`

- **Type**: `Graph`
- **Description**: Gets the graph associated with the conversation.

#### `public bool convoStarted`

- **Type**: `bool`
- **Description**: Indicates whether the conversation has started.

#### `public UIMenu convoMenu`

- **Type**: `UIMenu`
- **Description**: The conversation menu displayed to the user.

### Events

#### `public event EventHandler<(QuestionNode, AnswerNode)> OnQuestionSelect`

- **Description**: Event raised when a question is selected in the conversation.

#### `public event EventHandler OnCoversationEnded`

- **Description**: Event raised when the conversation ends.

### Constructors

#### `public Conversation(Graph graph, UIMenu convoMenu, params QuestionNode[] startNodes)`

- **Parameters**:
  - `graph`: `Graph` - The graph associated with the conversation.
  - `convoMenu`: `UIMenu` - The conversation menu.
  - `startNodes`: `QuestionNode[]` - Array of starting nodes for the conversation.
  - **Description**: Initializes a new instance of the `Conversation` class with the specified graph, conversation menu, and starting nodes.

### Methods

#### `public void Init()`

- **Description**: Initializes the conversation by cloning the adjacency list and updating the menu.

#### `public void Run()`

- **Description**: Runs the conversation by subscribing to the menu item select event. Ends the conversation by closing the menu, resetting the chosen answers, and raising the conversation ended event.


### Examples
Expands upon the Graph made in the Graph class documentation.
```cs
// Code from Graph class
Conversation convo = new Conversation(graph, MainMenu, node1);
```

If you wanted multiple starting points a Player can start from, you would just add more arguments to the end.
```cs
// Code from Graph class
Conversation convo = new Conversation(graph, MainMenu, node1, node2, node3, node4);
convo.Init();
convo.Run();
```