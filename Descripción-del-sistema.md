El sistema es una plataforma de voto electrónico educativa con el objetivo de implementar voto electrónico seguro, que cumpla una serie de garantías básicas, como la anonimicidad y el secreto del voto.

Se trata de un sistema de votación educativo, en el cual prima la simplicidad por encima de la eficiencia cuando sea posible. Por lo tanto se asumen algunas carencias para permitir que sea entendible y extensible.

Dicho sistema esta formado por ocho módulo diferentes que son independientes unos de otros, lo cual nos permite distribuir el trabajo en diferentes equipos cada uno de los cuales encargado de un módulo distinto.

Los módulos en los que se divide el sistema son los siguientes:

* Base: se utiliza para funcionalidades comunes, es similar a una librería.

* Authentication (autenticación): permite la autenticación de los votantes, actualmente funciona con usuario/contraseña.

* Census (censo): está muy relacionado con el módulo de autenticación, en él se guarda quién puede votar y quién no.

* Voting (votación): En este módulo se definen las votaciones (preguntas, opciones, tipo de voto, etc).

* Booth (cabina de votación): se encarga de la cabina de votación en la que entrará el votante para emitir su voto.

* Mixnet: se encarga de la parte criptográfica. La mixnet sería una red de ordenadores (1 a n), los cuales generan una clave compartida para cifrar votos, por lo que solo se podrán descifrar los votos, una vez todas se pongan de acuerdo. En el recuento, el votante se desliga del voto, ya que cada autoridad realiza un barajado y se lo pasa a la siguiente, anonimizando el voto.

* Postproc (postproducción): se encarga del postprocesado del voto, donde con los números obtenidos en el recuento, se genera un resultado coherente al tipo de votación. Se aplican las reglas necesarias, dependiendo del tipo de votación: simple, ley de paridad o ley de d'Hondt.

* Visualizer (visualización): se trata del visualizador de datos. Es un frontend, donde con los resultados obtenidos, los representamos de forma visual (gráficas o tablas).

* Store (almacenamiento): se encarga de almacenar los votos cifrados.