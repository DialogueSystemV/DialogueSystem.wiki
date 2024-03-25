# QuestionNode Class Documentation
![image](https://github.com/DialogueSystemV/DialogueSystem/assets/64939630/cb50a0db-7402-4ad6-b175-3f43c5cd9403)
In this photo, as you can see, the big circles are questions. In DialogueSystem, these are called `QuestionNode`s. Here is how to use them.

### Properties

#### `public List<AnswerNode> possibleAnswers { get; set; }`

- **Description**: List of possible answers to the question.
  
#### `public bool removeQuestionAfterAsked { get; set; }`

- **Description**: Indicates whether the question should be removed from the pool after being asked.

### Constructors

#### `public QuestionNode(string value, bool removeQuestionAfterAsked = false, params AnswerNode[] possibleAnswers) : base(value)`

- **Parameters**:
  - `value`: Question to be asked.
  - `removeQuestionAfterAsked`: Whether the question should be removed after being asked. Default is `false`.
  - `possibleAnswers`: Array of possible answers as `AnswerNode` objects.
- **Description**: Initializes a new `QuestionNode` instance with the given question and possible answers.

### Methods

#### `public AnswerNode ChooseQuestion(Graph graph)`

- **Parameters**:
  - `graph`: Graph associated with the question.
- **Returns**: The chosen `AnswerNode`.
- **Description**: Chooses the answer to the question based on the probability of the answer and conditions provided.

#### `private AnswerNode ChooseAnswer()`

- **Returns**: The chosen `AnswerNode`.
- **Description**: Internal method to choose the answer based on probability and conditions.

#### `public override void ProcessEdit(Graph graph)`

- **Parameters**:
  - `graph`: Graph associated with the question.
- **Description**: Processes all links to be added and removed from the question.

#### `public bool HasBeenAnswered()`

- **Returns**: Boolean indicating whether the question has been answered.
- **Description**: Checks if the question has been answered.

### Exceptions
- `NoValidAnswerException`: Thrown when there is no valid answer for the question.

