#### Given a prompt, the model will return one or more predicted completions, and can also return the probabilities of alternative tokens at each position.

1. Initialize the text completion model in your project by passing an API key in the parameter.
```java
Completions completions = new Completions("YOUR_API_KEY");
```
2. Pass your query in the generateText() method parameter and enjoy the result.
```java
String result = completions.generateText("your question");
```

