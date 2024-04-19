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
  - `links`: `HashSet<Edge>` - Set of edges to add to the graph. **Edges and Links are the same thing. It might be easier to think of Edges as links from question to question instead of as Edges.**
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

### Example
```cs
AnswerNode an1 = new AnswerNode("Roheat", 40);
AnswerNode an2 = new AnswerNode("Rohit", 60);
AnswerNode an3 = new AnswerNode("Mission Impossible", 50);
AnswerNode an4 = new AnswerNode("Star Wars", 50);
AnswerNode an5 = new AnswerNode("French Fries", 50);
AnswerNode an6 = new AnswerNode("Pancake", 50);

QuestionNode node1 = new QuestionNode("What is your name?",false, an1, an2);
QuestionNode node3 = new QuestionNode("What is your fav movie?", false, an3, an4);
QuestionNode node4 = new QuestionNode("What is your fav food?", false, an5, an6);
    

// Making the Edges(**or Links**, synonymous)
Edge edge1 = new Edge(node1, node3);
Edge edge2 = new Edge(node1, node4);
var nodes = new List<QuestionNode>()
{
    node1, node3, node4
};
var edges = new HashSet<Edge>()
{
    edge1, edge2
};

// Making the GraphConfig and adding a FindAndReplace variable.
GraphConfig config = new GraphConfig();
config.AddVariable("fav", "favorite");


Graph graph = new Graph(nodes,edges, config);
```

### The order of AnswerNodes and QuestionNodes matter a lot. I highly [recommend](https://excalidraw.com) making a diagram before starting to code this so it is less of a mess when coding. Start from the end of the conversation and go backwards. It will reduce the chance of not having a Node present that is needed for another Node when trying to remove/add Nodes based on a Node that has been chosen.
