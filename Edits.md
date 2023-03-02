#### Given a prompt and an instruction, the model will return an edited version of the prompt.

1. Initialize the text editing model in your project by passing an API key in the parameter.
```java
Edits edits = new Edits("YOUR_API_KEY");
```
2. Pass your query in the generateText() method parameter and enjoy the result.
```java
String result = edits.editsText("input text", "instruction");
```