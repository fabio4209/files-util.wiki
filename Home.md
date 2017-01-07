<a href="http://www.uol.com.br/" target="_blank">example</a>

operacoes em arquivos

<http://www.java2s.com/Tutorials/Java/Java_io/1010__Java_nio_Files_Content.htm>


* Path Operations: https://goo.gl/R8IcMu   
atenção especial para a sessão "What Is a Glob?"


### Escrever em arquivos pequenos
Java Nio Write File Example: https://goo.gl/dPNNsR


It is not a good idea to use a method like this to write larger files, due to its reliance on byte arrays

```java
Path path = Paths.get("src/main/resources/question.txt");
String question = "To be or not to be?";   
Files.write(path, question.getBytes());
```
