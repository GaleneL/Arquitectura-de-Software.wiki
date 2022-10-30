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
 - Tubos y filtros: Continuamente el proceso recibe un conjunto de datos para procesarlos o filtrarlos y da como salida que pasa a otra etapa esos datos para continuar su procesamiento.

## Centradas en Datos
Tendrá múltiples componentes y uno de ellos se enfocará en almacenar y tener disponibles a los datos para su uso y modificación.
 - Pizarrón: Es el componente central, es el centralizador de la información y cada componente se comunica con este componente central dando datos. Cuando el pizarrón se dé cuenta que todos los datos ya están completos puede este tener una salida específica.
 - Centrado en base de datos: Aplicación que usan BBDD para cada componente. En vez de que los componentes se comuniquen entre sí para enviarse datos, se comunican a la base de datos para alojar ahí los datos y cualquier componente de manera independiente pueda consultarlos.
 - Sistema experto - Basado en reglas: Muy particular. Un componente cliente se comunicará con un componente que va a inferir las reglas y una vez sabiendo si es una regla o una consulta se comunicará con la base de datos de conocimiento.
