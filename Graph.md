# Graph Class Documentation

The `Graph` class represents a graph structure that manages nodes (questions) and edges (links between questions) in a dialogue system. It provides methods to add nodes, add edges, link questions, and perform various operations on the graph.

### Properties

#### `GraphConfig vars`

- **Type**: `GraphConfig`
- **Description**: Gets or sets the `GraphConfig` that allows using variables in the questions and answers.

### Constructors

#### `Graph(List<QuestionNode> nodes, HashSet<Edge> edges, GraphConfig config)`

- **Parameters**:
  - `nodes`: `List<QuestionNode>` - List of nodes to add to the graph.
  - `edges`: `HashSet<Edge>` - Set of edges to add to the graph.
  - `config`: `GraphConfig` - Graph configuration for variables in questions and answers.
- **Description**: Initializes a new instance of the `Graph` class with the specified nodes, edges, and configuration.

### Methods

#### `void LinkQuestions(QuestionNode fromNode, QuestionNode toNode)`

- **Parameters**:
  - `fromNode`: `QuestionNode` - The source node.
  - `toNode`: `QuestionNode` - The destination node.
- **Description**: Adds a(n) link(edge) between the specified nodes.

#### `void RemoveLink(QuestionNode fromNode, QuestionNode toNode)`

- **Parameters**:
  - `fromNode`: `QuestionNode` - The source node.
  - `toNode`: `QuestionNode` - The destination node.
- **Description**: Removes the link(edge) between the specified nodes.

#### `List<QuestionNode> GetAllConnectedQuestionsFromNode(QuestionNode n)`

- **Parameters**:
  - `n`: `QuestionNode` - The node to get connected nodes from.
- **Returns**: `List<QuestionNode>` - List of connected nodes.
- **Description**: Gets all connected questions from the specified node.

#### `void RemoveAllLinksFromQuestion(QuestionNode n)`

- **Parameters**:
  - `n`: `QuestionNode` - The node to remove all links from.
- **Description**: Removes all links(edges) connected to the specified node.

