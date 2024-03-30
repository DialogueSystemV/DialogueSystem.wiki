# QuestionNode Class Documentation
![image](https://github.com/DialogueSystemV/DialogueSystem/assets/64939630/cb50a0db-7402-4ad6-b175-3f43c5cd9403)
In this photo, as you can see, the big circles are questions. In DialogueSystem, these are called `QuestionNode`s. Here is how to use them.

### Properties

#### `List<AnswerNode> possibleAnswers`

- **Description**: List of possible answers to the question.
  
#### `boolean removeQuestionAfterAsked`

- **Description**: Indicates whether the question should be removed from the pool after being asked.

### Constructors

#### `QuestionNode(string value, bool removeQuestionAfterAsked = false, params AnswerNode[] possibleAnswers)`

- **Parameters**:
  - `value`: Question to be asked.
  - `removeQuestionAfterAsked`: Whether the question should be removed after being asked. Default is `false`.
  - `possibleAnswers`: Array of possible answers as `AnswerNode` objects.
- **Description**: Initializes a new `QuestionNode` instance with the given question and possible answers.

### Methods

#### `AnswerNode ChooseQuestion(Graph graph)`

- **Parameters**:
  - `graph`: Graph associated with the question.
- **Returns**: The chosen `AnswerNode`.
- **Description**: Chooses the answer to the question based on the probability of the answer and conditions provided.

#### `void ProcessEdit(Graph graph)`
- **Parameters**:
  - `graph`: Graph associated with the question.
- **Description**: Processes all links to be added and removed from the question.

#### `bool HasBeenAnswered()`

- **Returns**: Boolean indicating whether the question has been answered.
- **Description**: Checks if the question has been answered.

### Examples
```cs
// an1 and an2 are AnswerNodes. We will go through what those are in the next page.
QuestionNode node1 = new QuestionNode("What is your name?",false, an1, an2);
```

### Exceptions
- `NoValidAnswerException`: Thrown when there is no valid answer for the question.

