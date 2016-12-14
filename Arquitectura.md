# Tecnologías
Para esta aplicación decidimos utilizar Java 8 como lenguaje principal, [Gradle](https://gradle.org/) como framework para manejar dependencias, [Java Spark](http://sparkjava.com/) como framework web (servicios REST).
En cuanto a la persistencia, decidimos utilizar MongoDB, para conectarnos a la base y hacer queries desde java, utilizamos [mongo-connector](https://github.com/despegar/mongo-connector)  

# Por que elegimos Java?
Utilizamos Java porque en principio es el lenguaje en el que más hemos trabajado durante nuestra experiencia laboral, pero a su vez nunca habíamos usado java 8, y aprovechamos la oportunidad para usar los nuevos features que provee esta nueva versión de java, un poco más funcional.
Por otro lado, sabemos que es un lenguaje que tiene muchísima documentación, que hay muchos ejemplos, frameworks, librerías para poder desarrollar cualquier aplicación web con cierta libertad de opción.

# Por que elegimos Mongo?
Elegimos Mongo porque no queríamos utilizar una base de datos relacional y ambas teníamos un poco de experiencia de otras materias utilizando Mongo y nos quedo una buena sensación. Además de eso, pensamos el modelo de la aplicación de una forma muy objetosa y no tanto de forma relacional. Además, desde el principio no sentimos que hubiera que hacer muchas entidades relacionadas, lo cual perdía el sentido utilizar por que si, un modelo relacional. El volumen de queries que tenemos es casi despreciable, tenemos pocas entidades y para eso Mongo nos parecía la mejor opción.

# Desafíos
Muchas de las tecnologías que elegimos (Spark, Gradle) eran completamente nuevas para las dos, lo cual implicaba un gap de aprendizaje sobre la marcha, asumimos ese desafío y creímos que no nos iba a retrasar, no saber utilizar 
# Problemas

# Soluciones

# Conclusiones