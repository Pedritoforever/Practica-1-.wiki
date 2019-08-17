# Práctica  N°  1

## Sistemas  empresariales

#### 1) Explique  que  son los  sistemas  empresariales
Los sistemas empresariales también denominados como sistema de planificación de recursos empresariales (ERP) es un sistema de planificación o de regulación de recursos empresariales que consta de varios módulos.

#### 2) Describa  cuales  son las  características  más importantes  de una  aplicación  empresarial
Las características más importantes para una aplicación empresarial son:

- La disponibilidad, que el sistema sea accesible todo el tiempo que sea requerido.
- La capacidad, que el sistema pueda realizar varias tareas dentro de un periodo de tiempo.
- La extensibilidad, que el sistema esté disponible a actualizaciones.
- La flexibilidad, que el sistema permita cambiar su configuración sin afectar la integridad del mismo.
- La manejabilidad, que el sistema permita gestionar los propios recursos del sistema.
- El rendimiento, que el sistema pueda realizar funciones dentro de objetivos específicos.
- La confiabilidad, que el sistema garantice la integridad y consistencia del sistema y las transacciones.
- La reusabilidad, la capacidad de reutilizar cualquier componente.
- La escalabilidad, que el sistema soporte la funcionabilidad cuando la carga aumenta.
- La seguridad, que el sistema garantice la seguridad dela información.
- La validez, que el sistema pueda validar el formato de todos los datos dentro del sistema.

#### 3) Investigue  y  proponga  cinco  (5)  instituciones  que  requerirían  aplicaciones  de  misión  crítica. Justifique  su  respuesta

La empresa de telecomunicaciones Entel, la empresa de transporte Mi teleférico, cualquier institución que maneje grandes cantidades de dinero como los bancos, El aeropuerto de El Alto y por último la UPEA con alguno de sus sistemas que albergue las notas de los estudiantes.

Estas 5 instituciones requieren aplicaciones de misión crítica, por que albergan información muy valiosa que, en caso de fallas, se tendría un impacto significativo en el funcionamiento de cualquiera de las instituciones citadas anteriormente.

#### 4) Explique  cuáles  son  las  diferencias  entre  la  escalabilidad  horizontal  y  escalabilidad  vertical.

- La escalabilidad vertical es la más simple, pues significa hacer crecer el hardware de uno de los nodos, ósea cambia el hardware por otro más potente, lo malo es que siempre se estará limitado por el hardware.

- La escalabilidad horizontal es sin duda la más potente, pero sin duda la más complicada de realizar, ya que requiere crear un Cluster (una red de servidores conocido como una red de nodos) con la finalidad  de repartirse el trabajo entre todos logrando así un crecimiento prácticamente infinito.

#### 5) Que  es  un  servidor  Web  y  que  es  un  servidor  de aplicaciones

- Un servidor Web es hardware o software o ambos, que se dedica a entregar contenido o servicios a los usuarios finales a través de la World wide web, es como un programa que responde a las solicitudes entrantes de la red de recursos web a través del protocolo HTTP.

- Un servidor de aplicaciones es un marco de software basado en componentes que facilitan el desarrollo y la ejecución de aplicaciones basadas en la web.

#### 6)  Con  un gráfico  explique  cómo  funciona  el  protocolo  HTTP



[Imagen](C:\Users\Pedrito\AppData\Local\Temp\msohtmlclip1\01\clip_image002.jpg)



#### 7)  Explique  los  elementos  importantes  de  REQUEST  en  HTTP

- El encabezado o la línea de solicitud, incluye un verbo HTTP y un URL y el número de instancia HTTP.
- Las direcciones de pedido opcionales, son océanos que pueden usarse para describir propiedades específicas relacionadas con la solicitud.
- Una línea en blanco separa el encabezado y el cuerpo de la solicitud HTTP.
- En el texto podemos enviar cualquier otra información sobre la solicitud que queremos enviar al servidor.
#### 8)  Explique  los  elementos  importantes  de  RESPONSE  en  HTTP

- El encabezado o la línea de estado, es la primera línea del título y contiene la versión HTTP y el código de estado, una declaración causal que explica el código del caso.
- Le siguen las direcciones de respuesta opcionales toman la forma de pares de nombre / valor.
- El cuerpo del mensaje de respuesta incluye los datos que solicito el usuario.

#### 9)  Describa  con  un gráfico  la arquitectura  Java  EE
[Imagen2](C:\Users\Pedrito\AppData\Local\Temp\msohtmlclip1\01\clip_image003.jpg)

#### 10)  Explique  cuáles  son  los  contenedores,  componentes  y  servicios  de  Java  EE

Los servidores son:
- Java EE Server: La porción de tiempo de ejecución de un producto Java EE. Provee los contenedores web.
- Contenedor EJB: Maneja la ejecución de los Enterprise beans.
- Contenedor Web: Maneja la ejecución de las páginas web, servlets y algunos componentes EJB(Enterprise JavaBeans) para las aplicaciones Java EE.
- Contenedor de aplicación cliente: Maneja la ejecución de la aplicación cliente no necesita un servidor de aplicaciones.
- Contenedor Applet: Maneja la ejecución de applets, no necesita servidor de aplicaciones, consiste en un browser y el plugin web de java.

#### 11)  Investigue  los métodos más utilizados de las clases HttpServlet, HttpServletRequest  y HttpServletResponse,  y  para  cada  uno  de  los  métodos  muestre  un ejemplo.

Un objeto HttpServletRequest proporciona acceso a todos los datos de cabecera HTTP con el que se ha realizado la petición. El objeto HttpServletRequest también permite obtener los argumentos que el cliente envía como parte de la petición.
Para acceder a los datos del cliente
- El método getParameter devuelve el valor de un parámetro nombrado.
- Si nuestro parámetro pudiera tener muchos valores, deberíamos utilizar getParameterValues. El método getParameterValues devuelve un array de valores del parámetro nombrado.

Un objeto HttpServletResponse proporciona dos formas de devolver datos al usuario.
- El método getWriter devuelve los datos en formato de texto
- El método getOutputStream devuelve un ServletOutputStream devuelve datos binarios.

Todos estos métodos pueden ser utilizados para realizar estafas mediante internet, por que con esta información se puede hacer creer al usuario que disponemos de información privilegiada, cuando en realidad esta información es bastante pública.