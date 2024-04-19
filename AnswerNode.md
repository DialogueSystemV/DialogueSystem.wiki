# AnswerNode Class Documentation

The `AnswerNode` class represents a node in a dialogue system that contains an answer to a question. It includes properties to define the probability of the answer being chosen, conditions for the answer to be selected, and actions to be executed when the answer is chosen.

### Properties

#### `int probability`

- **Type**: `int`
- **Description**: Probability the answer gets chosen.

#### `Predicate<Ped>? condition`

- **Type**: `Predicate<Ped>`
- **Description**: Condition that has to be met for the answer to be chosen.

#### `bool endsConversation`

- **Type**: `bool`
- **Description**: Indicates whether the answer ends the conversation abruptly.

#### `Action? action`

- **Type**: `Action`
- **Description**: Method that gets run when the answer gets chosen.

### Constructors

#### `AnswerNode(string answer, int probability, bool endsConversation = false, Action action = null)`

- **Parameters**:
  - `answer`: `string` - The answer text.
  - `probability`: `int` - The probability of the answer being chosen.
  - `endsConversation`: `bool` - Whether the answer ends the conversation abruptly. Default is `false`.
  - `action`: `Action` - The action to be executed when the answer is chosen. Default is `null`.
- **Description**: Initializes a new instance of the `AnswerNode` class with the specified answer, probability, and optional parameters for ending the conversation and action to be executed.


### Examples
```cs
 AnswerNode an1 = new AnswerNode("Roheat", 40);
 AnswerNode an2 = new AnswerNode("Rohit", 60);
```

```cs
// From QuestionNode Documentation
QuestionNode node1 = new QuestionNode("What is your name?",false, an1, an2);
```

