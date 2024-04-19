# GraphConfig Class Documentation

The `GraphConfig` class represents a configuration for the `Graph` class, allowing the use of variables in the questions and answers. It provides methods to add and remove variables, as well as replace variables in nodes.

### Constructors

#### `GraphConfig()`

- **Description**: Initializes a new instance of the `GraphConfig` class with an empty dictionary.

#### `GraphConfig(Dictionary<String, String> findAndReplace)`

- **Parameters**:
  - `findAndReplace`: `Dictionary<String, String>` - Dictionary containing key-value pairs for find and replace operations.
- **Description**: Initializes a new instance of the `GraphConfig` class with the specified dictionary.

### Methods

#### `bool AddVariable(String varName, String value, bool shouldOverwrite = false)`

- **Parameters**:
  - `varName`: `String` - The variable name to be replaced.
  - `value`: `String` - The value that will replace the variable.
  - `shouldOverwrite`: `bool` - Indicates whether the variable should be overwritten if it already exists. Defaults to `false`.
- **Returns**: `bool` - `True` if the variable was created or overwritten; `false` if the variable already exists and `shouldOverwrite` is `false`.
- **Description**: Adds a variable to the configuration.

#### `bool RemoveVariable(String varName)`

- **Parameters**:
  - `varName`: `String` - The variable name to be removed.
- **Returns**: `bool` - `True` if the variable was removed; `false` if the variable was not found.
- **Description**: Removes a variable from the configuration.

#### `void ReplaceVariables(Node node)`

- **Parameters**:
  - `node`: `Node` - The node in which the variables will be replaced.
- **Description**: Replaces all the variables in the node with the values in the configuration.

### Examples
```cs
// This will replace all uses of the word fav with favorite
GraphConfig config = new GraphConfig();
config.AddVariable("fav", "favorite");
```
### Explanation
If our question was: "What is your fav movie?"
After the GraphConfig does its magic, the new question will be: "What is your favorite movie?"
