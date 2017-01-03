operacoes em arquivos

Path Operations: https://goo.gl/R8IcMu

Java Nio Write File Example: https://goo.gl/dPNNsR

** Escrever em arquivos pequenos **

It is not a good idea to use a method like this to write larger files, due to its reliance on byte arrays

```java
Path path = Paths.get("src/main/resources/question.txt");
String question = "To be or not to be?";   
Files.write(path, question.getBytes());
```
