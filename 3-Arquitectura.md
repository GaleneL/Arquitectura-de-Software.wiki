# Estilos de Arquitectura
Un estilo de arquitectura es una **colección de decisiones de diseño**, aplicables en un contexto determinado, que **restringen las decisiones arquitectónicas específicas** en ese contexto y **obtienen beneficios**en cada sistema resultante.

Podemos utilizar decisiones tomadas en el pasado que fueron un éxito e implementarlas en nuestro contexto esperando que tengan un éxito similar.

## Llamado y Retorno
En este caso los componentes hacen llamados a otros componentes y esperan una respuesta de ellos.
 - Programa principal y subrutinas
 - Orientado a objetos
 - Multinivel <- Cliente-Servidor: El nivel superior tendrá su propia lógica y puede llamar al nivel inferior que también tiene su propia lógica.

## Flujo de Datos
En este estilo nos preocupamos cómo los datos van fluyendo de un punto a otro y no la secuencia de ejecución.
 - Lote secuencial: se ejecuta un bloque o proceso funcional y al terminar la salida de este bloque es la entrada del siguiente bloque.

![lotesecuencial](https://user-images.githubusercontent.com/86707868/198907684-b8ddbdc9-2d0e-4a69-b1ff-a44393a75dfd.jpg)

 - Tubos y filtros: Continuamente el proceso recibe un conjunto de datos para procesarlos o filtrarlos y da como salida que pasa a otra etapa esos datos para continuar su procesamiento.

![filtro](https://user-images.githubusercontent.com/86707868/198907699-08f04092-f8d5-4261-a4aa-f85559afd9da.jpg)

## Centradas en Datos
Tendrá múltiples componentes y uno de ellos se enfocará en almacenar y tener disponibles a los datos para su uso y modificación.
 - Pizarrón: Es el componente central, es el centralizador de la información y cada componente se comunica con este componente central dando datos. Cuando el pizarrón se dé cuenta que todos los datos ya están completos puede este tener una salida específica.

![centrado en datos2](https://user-images.githubusercontent.com/86707868/198907446-ad222f82-dfcc-42ca-8b87-de9cd06c2f7e.jpg)

 - Centrado en base de datos: Aplicación que usan BBDD para cada componente. En vez de que los componentes se comuniquen entre sí para enviarse datos, se comunican a la base de datos para alojar ahí los datos y cualquier componente de manera independiente pueda consultarlos.

![centrado en datos](https://user-images.githubusercontent.com/86707868/198907453-36c4b7f1-23ad-459f-91ab-a03d6f8ef693.jpg)

 - Estilo repositorio: El almacenamiento de datos es pasivo y los clientes (componentes de software) son activos los cuales controlan la lógica del flujo de datos. Los componentes que participan analizan la base de datos por cambios a través de CRUD.

![repository_architecture_style](https://user-images.githubusercontent.com/86707868/198907543-1bf89a55-70d7-49cb-8716-c4e03dc2c6fb.jpg)

 - Sistema experto - Basado en reglas: Muy particular. Un componente cliente se comunicará con un componente que va a inferir las reglas y una vez sabiendo si es una regla o una consulta se comunicará con la base de datos de conocimiento.

Más información en [este enlace](https://www.tutorialspoint.com/software_architecture_design/data_centered_architecture.htm).

# Componentes Independientes
Estilos de arquitectura donde los componentes no tienen acoplamiento fuerte entre componentes.

 - Invocación implícita: Los componentes pueden mandar mensajes entre sí sin saber exactamente a quién está mandando el mensaje. Existen un **bus de eventos** a los cuales algunos componentes introducen información y este bus de eventos notifica a otros componentes y lo reciben. El bus puede ser inteligente y decidir a qué componente notificar algún estado cambiante.

![implicita](https://user-images.githubusercontent.com/86707868/198908216-74b71e48-04ba-44ce-81ee-d5d06dd15487.png)
![implicita2](https://user-images.githubusercontent.com/86707868/198908245-5cc4b89e-20ce-4548-91fd-b010992c7b94.jpg)

 - Invocación explícita: Los componentes si se conocen entre sí pero siguen siendo independientes. 

![explicita](https://user-images.githubusercontent.com/86707868/198908406-5f25b694-2359-4489-8114-cf5b5105f63e.jpg)

## Ventajas de Estilos
![ventajas estilos](https://user-images.githubusercontent.com/86707868/198908581-a4457425-afe1-48a5-81c9-5720f094f6f0.JPG)

