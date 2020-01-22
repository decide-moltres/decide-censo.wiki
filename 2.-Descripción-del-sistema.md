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

**Cambios desarrollados para el módulo censo del proyecto**

Estos son las mejoras o cambios que se han implementado para el módulo censo:

**1. Exportación del censo en un excel:** se ha implementado la opción de exportar los datos de un censo a un archivo excel, en el cual se encuentran tres columnas, una con el id del censo otra con la votación y otra con los votantes que participan en dicha votación.

**2. Importación del censo a partir de un excel:** también se ha desarrollado la opción de importar los datos de otros censos mediante un archivo excel.

**3. Traducción de la web Decide al español:**

**4. Mejora de la vista del historial de censo:**

**5. Incluir varios votantes en un censo:**

