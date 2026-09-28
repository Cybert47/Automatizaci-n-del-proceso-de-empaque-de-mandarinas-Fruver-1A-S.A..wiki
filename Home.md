<html>
<body>
<!--StartFragment--><html><head></head><body><h1>HOME</h1><h1>Automatización del proceso de empaque de mandarinas — Fruver 1A S.A.</h1><h2>Integrantes</h2><ul><li><p>Santiago Martinez Rodriguez</p></li><li><p>Esteban David Hernandez Parra</p></li></ul><hr><h1>1. Descripción del proceso</h1><p>El proceso planteado corresponde a la automatización de una línea de empaquetamiento de mandarinas de la empresa Fruver 1A S.A. El objetivo es automatizar principalmente la clasificación de las mandarinas y el movimiento de las cajas mediante dos bandas transportadoras.</p><p>La primera banda es utilizada para transportar las mandarinas y realizar la clasificación. Sobre esta banda se encuentran dos sensores. El primero permite identificar si la mandarina cumple con la condición establecida para ser considerada buena y el segundo detecta cuando la mandarina llega al punto donde se realiza la clasificación.</p><p>Cuando se detecta una mandarina buena, esta condición se almacena en una variable interna para poder utilizarla posteriormente cuando la mandarina llegue al segundo sensor.</p><p>El proceso real considera cajas de 50 mandarinas, pero para el prototipo se trabajó con 5 mandarinas buenas para poder representar la secuencia completa en una escala reducida.</p><p>Después de completar las 5 mandarinas buenas, la primera banda se detiene y, al presionar nuevamente el botón de inicio, se activa la segunda banda para continuar con el movimiento de la caja.</p><p>El enunciado establece que el proceso debe automatizarse utilizando PLC, sensores y actuadores, además de permitir iniciar y detener el proceso e indicar sus estados mediante indicadores luminosos.</p><hr><h1>2. Restricciones de diseño</h1><p>A partir de esto, definimos las principales restricciones del prototipo. Una de las primeras fue trabajar con una maqueta y no con una línea industrial real, por lo que fue necesario representar el proceso utilizando materiales y componentes disponibles.</p><p>Para la estructura utilizamos cartón y trabajamos con motores DC controlados mediante un puente H. El controlador principal utilizado fue un ESP32 ejecutando la lógica mediante OpenPLC.</p><p>Otra restricción fue la cantidad de mandarinas utilizadas para representar el proceso. Aunque el proceso real trabaja con cajas de 50 mandarinas, en nuestro prototipo utilizamos 5 mandarinas buenas para poder demostrar el funcionamiento completo de la automatización.</p><p>Para el control del servomotor utilizamos un Arduino UNO independiente. De esta forma, el ESP32 se encarga de la lógica principal del proceso y el Arduino se encarga directamente del movimiento del servomotor.</p><p>También fue necesario mantener la lógica de clasificación separada del movimiento de las cajas, ya que la primera banda trabaja con las mandarinas y la segunda banda se activa posteriormente para transportar las cajas.</p><p>Por último, para cada parte del sistema definimos cómo comprobaríamos su funcionamiento mediante las pruebas realizadas sobre la simulación y el prototipo físico.</p><hr><h1>3. Solución propuesta</h1><p>La solución desarrollada utiliza un <strong>ESP32 con OpenPLC</strong> como controlador principal del proceso. En este se ejecuta la lógica desarrollada en lenguaje LADDER y se reciben las señales de los sensores y botones.</p><p>Las salidas del ESP32 controlan los indicadores y los motores mediante un puente H. Para el servomotor se utiliza una salida específica que envía la orden al Arduino UNO.</p><p>La distribución general del sistema es:</p><pre><code class="language-text">                    ┌─────────────────────┐
                    │       ESP32         │
                    │      OpenPLC        │
                    │      LADDER         │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
      SENSORES              MOTORES          SERVO_COMPUERTA
          │                    │                    │
          │                    ▼                    ▼
          │                PUENTE H             ARDUINO UNO
          │                                         │
          │                                         ▼
          │                                      SERVOMOTOR
          │
          ▼
     CLASIFICACIÓN</code></pre><p>El ESP32 toma las decisiones del proceso y el Arduino UNO se utiliza para controlar el movimiento del servomotor.</p><hr><h1>4. Arquitectura del sistema</h1><p>La arquitectura está dividida en cuatro partes principales: entradas, controlador, actuadores y mecanismo de clasificación.</p><pre><code class="language-text">┌─────────────────────────────────────────────────────┐
│                    ENTRADAS                         │
│                                                     │
│ SENS_FRUTA     SENS_CAJA     START       STOP       │
└───────────────────────┬─────────────────────────────┘
                        │
                        ▼
              ┌──────────────────┐
              │      ESP32        │
              │     OpenPLC       │
              │     LADDER        │
              └────────┬─────────┘
                       │
          ┌────────────┼─────────────┐
          │            │             │
          ▼            ▼             ▼
       MOTOR        MOTOR        SERVO_COMPUERTA
       FRUTA        BANDA               │
          │            │                ▼
          ▼            ▼          ┌─────────────┐
    PRIMERA BANDA  SEGUNDA BANDA   │ ARDUINO UNO │
                                   └──────┬──────┘
                                          │
                                          ▼
                                       SERVO</code></pre><p>La primera banda contiene los sensores utilizados para realizar la clasificación. La segunda banda se utiliza posteriormente para transportar la caja.</p><hr><h1>5. Variables</h1><p>Las variables fueron definidas de acuerdo con la función que cumplen dentro del proceso.</p>
<table>
  <thead>
    <tr>
      <th>Variable</th>
      <th>Tipo</th>
      <th>Dirección</th>
      <th>Descripción</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SENS_FRUTA</td>
      <td>BOOL</td>
      <td>%IX0.0</td>
      <td>Detecta la mandarina</td>
    </tr>
    <tr>
      <td>SENS_CAJA</td>
      <td>BOOL</td>
      <td>%IX0.1</td>
      <td>Detecta la llegada de la mandarina al punto de clasificación</td>
    </tr>
    <tr>
      <td>BOTON_START</td>
      <td>BOOL</td>
      <td>%IX0.2</td>
      <td>Inicia el proceso</td>
    </tr>
    <tr>
      <td>BOTON_STOP</td>
      <td>BOOL</td>
      <td>%IX0.3</td>
      <td>Detiene el proceso</td>
    </tr>
    <tr>
      <td>LED_MARCHA</td>
      <td>BOOL</td>
      <td>%QX0.0</td>
      <td>Indica que el sistema está funcionando</td>
    </tr>
    <tr>
      <td>LED_FALLA</td>
      <td>BOOL</td>
      <td>%QX0.1</td>
      <td>Indica una condición de parada</td>
    </tr>
    <tr>
      <td>MOTOR_FRUTA</td>
      <td>BOOL</td>
      <td>%QX0.2</td>
      <td>Controla la primera banda transportadora</td>
    </tr>
    <tr>
      <td>MOTOR_BANDA</td>
      <td>BOOL</td>
      <td>%QX0.3</td>
      <td>Controla la segunda banda transportadora</td>
    </tr>
    <tr>
      <td>SERVO_COMPUERTA</td>
      <td>BOOL</td>
      <td>%QX0.4</td>
      <td>Envía la orden de accionamiento al servomotor</td>
    </tr>
    <tr>
      <td>MARCHA_SISTEMA</td>
      <td>BOOL</td>
      <td>Interna</td>
      <td>Indica que la primera banda está en funcionamiento</td>
    </tr>
    <tr>
      <td>MARCHA_BANDA2</td>
      <td>BOOL</td>
      <td>Interna</td>
      <td>Indica que la segunda banda está en funcionamiento</td>
    </tr>
    <tr>
      <td>M_BUENA</td>
      <td>BOOL</td>
      <td>Interna</td>
      <td>Guarda la condición de que la mandarina fue clasificada como buena</td>
    </tr>
    <tr>
      <td>CAJA_LLENA</td>
      <td>BOOL</td>
      <td>Interna</td>
      <td>Indica que se completaron las 5 mandarinas buenas</td>
    </tr>
    <tr>
      <td>RESET_CONT</td>
      <td>BOOL</td>
      <td>Interna</td>
      <td>Reinicia el contador de mandarinas buenas</td>
    </tr>
    <tr>
      <td>SISTEMA_PARADO</td>
      <td>BOOL</td>
      <td>Interna</td>
      <td>Indica que el sistema se encuentra detenido</td>
    </tr>
    <tr>
      <td>CONTEO_BUENAS</td>
      <td>INT</td>
      <td>Interna</td>
      <td>Almacena la cantidad de mandarinas buenas contabilizadas</td>
    </tr>
    <tr>
      <td>CTU0</td>
      <td>CTU</td>
      <td>Interna</td>
      <td>Realiza el conteo de mandarinas buenas</td>
    </tr>
    <tr>
      <td>TP0</td>
      <td>TP</td>
      <td>Interna</td>
      <td>Controla el tiempo de accionamiento del servomotor</td>
    </tr>
  </tbody>
</table>

<p>La validación se realizó tanto sobre la lógica del sistema como sobre el montaje físico.</p><p>El examen solicita demostrar el funcionamiento completo del HMI y del prototipo funcional.</p><hr><h1>12. Roles y contribuciones</h1><h2>Santiago Martinez Rodriguez</h2><ul><li><p>Diseño de la lógica del proceso.</p></li><li><p>Definición de la secuencia de clasificación.</p></li><li><p>Definición de las condiciones para identificar las mandarinas buenas.</p></li><li><p>Diseño de la lógica del contador.</p></li><li><p>Diseño de la interacción entre las dos bandas.</p></li><li><p>Participación en el montaje físico.</p></li><li><p>Pruebas del funcionamiento.</p></li></ul><h2>Esteban David Hernandez Parra</h2><ul><li><p>Configuración de variables.</p></li><li><p>Implementación de la lógica en OpenPLC.</p></li><li><p>Configuración de entradas y salidas del ESP32.</p></li><li><p>Implementación del control del servomotor mediante Arduino UNO.</p></li><li><p>Desarrollo de la documentación técnica.</p></li><li><p>Pruebas del sistema.</p></li><li><p>Implementación y documentación del HMI.</p></li></ul><hr><h1>13. Uso de Inteligencia Artificial</h1><p>Durante el desarrollo utilizamos <strong>ChatGPT</strong> como herramienta de apoyo para aprendizaje y lluvia de ideas.</p><p>Las consultas realizadas estuvieron enfocadas únicamente en comprender conceptos y explorar posibles formas de abordar el problema.</p><p>Algunas de las instrucciones utilizadas fueron:</p><blockquote><p>¿Cómo funciona un contador CTU dentro de una lógica LADDER?</p></blockquote><blockquote><p>¿Qué función cumple un temporizador TP en una secuencia de automatización?</p></blockquote><blockquote><p>¿Cómo se puede guardar mediante una variable interna la condición detectada por un sensor?</p></blockquote><blockquote><p>¿Cómo funciona la comunicación entre un ESP32 y un Arduino UNO mediante una señal digital?</p></blockquote><blockquote><p>¿Cuál es la diferencia entre una salida digital y una señal PWM para controlar un servomotor?</p></blockquote><blockquote><p>¿Cómo funciona un servomotor y cómo se determina su posición?</p></blockquote><blockquote><p>¿Cómo se puede representar mediante un diagrama una secuencia de sensores, clasificación, actuador y contador?</p></blockquote><blockquote><p>¿Qué elementos debería tener una documentación técnica de un proceso automatizado?</p></blockquote><p>Estas consultas fueron utilizadas para comprender los conceptos involucrados y generar ideas sobre la solución. La programación, el montaje y las pruebas fueron realizados por el equipo.</p><p>Para verificar la información obtenida se compararon las explicaciones con el funcionamiento observado en el prototipo, la configuración utilizada en OpenPLC y las pruebas realizadas con el ESP32, Arduino UNO y servomotor.</p><p>La IA no fue utilizada para reemplazar el desarrollo del proyecto ni para generar la entrega final.</p><p>El examen establece que el uso de herramientas de IA debe ser declarado y que se deben indicar las consultas realizadas y la forma en que se verificó la información.</p><hr><h1>14. Conclusiones</h1><p>El desarrollo del prototipo permitió representar el proceso de clasificación y empaque de mandarinas mediante una solución automatizada utilizando sensores, actuadores, motores DC, un ESP32, OpenPLC y un Arduino UNO.</p><p>La primera banda permite realizar la detección y clasificación de las mandarinas. La información obtenida en el primer sensor se conserva mediante <code inline="">M_BUENA</code> para posteriormente tomar la decisión cuando la mandarina llega al segundo sensor.</p><p>Cuando la mandarina es buena y llega al punto de clasificación, se activa el servomotor y este realiza el movimiento hasta <strong>40°</strong> para desviar la mandarina. Posteriormente regresa a su posición inicial.</p><p>El contador permite detener la primera banda después de completar las cinco mandarinas buenas establecidas para el prototipo. Después de esto, un nuevo <code inline="">START</code> permite activar la segunda banda.</p><p>La integración entre OpenPLC, ESP32 y Arduino UNO permitió separar la lógica de automatización del control directo del servomotor y comprobar el funcionamiento del proceso mediante el prototipo físico.</p><p>El examen plantea precisamente la necesidad de demostrar las funcionalidades de la automatización tanto mediante el HMI como mediante el prototipo funcional.</p></body></html><!--EndFragment-->
</body>
</html>