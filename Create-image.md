#### Given a prompt, the model will generate a new image.

1. Initialize the image creation model in your project by passing an API key in the parameter.
```java
ImageBuilder imageBuilder = new ImageBuilder("YOUR_API_KEY");
```
2. Pass your parameters to the createImage() method parameter and enjoy the result.
```java
String imageUrl = imageBuilder.createImage("A text description of the desired image");
```