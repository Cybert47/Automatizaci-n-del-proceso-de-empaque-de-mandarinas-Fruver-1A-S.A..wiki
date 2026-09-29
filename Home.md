<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Automatización del proceso de empaque de mandarinas</title>

    <style>
        body {
            font-family: Arial, Helvetica, sans-serif;
            line-height: 1.6;
            color: #24292f;
            background-color: #ffffff;
            max-width: 1100px;
            margin: 0 auto;
            padding: 40px;
        }

        h1 {
            color: #176b3a;
            border-bottom: 3px solid #176b3a;
            padding-bottom: 10px;
        }

        h2 {
            color: #176b3a;
            margin-top: 45px;
            border-bottom: 1px solid #d0d7de;
            padding-bottom: 8px;
        }

        h3 {
            color: #1f4f8f;
            margin-top: 30px;
        }

        p {
            text-align: justify;
        }

        .integrantes {
            background-color: #f6f8fa;
            border-left: 5px solid #176b3a;
            padding: 20px;
            margin: 25px 0;
        }

        .objetivo {
            background-color: #eef8f1;
            border: 1px solid #b7dfc5;
            border-radius: 8px;
            padding: 20px;
            margin: 25px 0;
        }

        .nota {
            background-color: #fff8dc;
            border-left: 5px solid #e0a800;
            padding: 15px;
            margin: 20px 0;
        }

        .ia {
            background-color: #f6f8fa;
            border-left: 4px solid #8250df;
            padding: 18px;
            margin: 20px 0 30px 0;
        }

        .ia strong {
            color: #6639ba;
        }

        .imagen {
            text-align: center;
            margin: 30px 0;
        }

        .imagen img {
            max-width: 100%;
            border-radius: 8px;
            border: 1px solid #d0d7de;
        }

        .imagen p {
            text-align: center;
            color: #57606a;
            font-size: 14px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin: 25px 0;
        }

        th {
            background-color: #176b3a;
            color: white;
            padding: 12px;
            border: 1px solid #d0d7de;
        }

        td {
            padding: 10px;
            border: 1px solid #d0d7de;
        }

        tr:nth-child(even) {
            background-color: #f6f8fa;
        }

        pre {
            background-color: #f6f8fa;
            border: 1px solid #d0d7de;
            border-radius: 6px;
            padding: 20px;
            overflow-x: auto;
            line-height: 1.4;
        }

        code {
            font-family: Consolas, Monaco, monospace;
            background-color: #f6f8fa;
            padding: 2px 5px;
            border-radius: 4px;
        }

        pre code {
            background-color: transparent;
            padding: 0;
        }

        .arquitectura {
            background-color: #f6f8fa;
            border: 1px solid #d0d7de;
            padding: 25px;
            border-radius: 8px;
        }

        .footer {
            margin-top: 60px;
            padding-top: 20px;
            border-top: 1px solid #d0d7de;
            color: #57606a;
            text-align: center;
        }
    </style>
</head>

<body>

<h1>Automatización del proceso de empaque de mandarinas</h1>

<div class="integrantes">
    <h2 style="border: none; margin-top: 0;">Integrantes</h2>

    <ul>
        <li><strong>Santiago Martinez Rodriguez</strong></li>
        <li><strong>Esteban David Hernandez Parra</strong></li>
    </ul>
</div>

<div class="objetivo">
    <h2 style="border: none; margin-top: 0;">Objetivo del proyecto</h2>

    <p>
        Desarrollar un prototipo automatizado para representar el proceso
        de clasificación y transporte de mandarinas mediante sensores,
        motores, un ESP32, OpenPLC y un Arduino UNO encargado del
        control del servomotor.
    </p>
</div>

<div class="imagen">
    <img src="images/hmi-montaje.png"
         alt="HMI del montaje de clasificación de mandarinas">

    <p>
        Figura 1. Representación HMI del proceso de clasificación y
        transporte de las cajas.
    </p>
</div>

<h2>1. Descripción del proceso</h2>

<p>
    El proceso planteado corresponde a la automatización de una línea
    de empaquetamiento de mandarinas de la empresa Fruver 1A S.A.
    El objetivo es automatizar principalmente la clasificación de las
    mandarinas y el movimiento de las cajas mediante dos bandas
    transportadoras.
</p>

<p>
    La primera banda es utilizada para transportar las mandarinas y
    realizar la clasificación. Sobre esta banda se encuentran dos
    sensores. El primero permite identificar si la mandarina cumple con
    la condición establecida para ser considerada buena y el segundo
    detecta cuando la mandarina llega al punto donde se realiza la
    clasificación.
</p>

<p>
    Cuando se detecta una mandarina buena, esta condición se almacena
    en una variable interna para poder utilizarla posteriormente cuando
    la mandarina llegue al segundo sensor.
</p>

<p>
    El proceso real considera cajas de 50 mandarinas, pero para el
    prototipo se trabajó con 5 mandarinas buenas para poder representar
    la secuencia completa en una escala reducida.
</p>

<p>
    Después de completar las 5 mandarinas buenas, la primera banda se
    detiene. La caja de mandarinas buenas se coloca manualmente sobre
    la segunda banda y, al presionar nuevamente el botón de inicio,
    se activa esta banda para continuar con el proceso.
</p>

<pre>
CONTENEDOR DE MANDARINAS
          |
          v
    PRIMERA BANDA
          |
          v
    SENS_FRUTA
          |
     +----+----+
     |         |
   BUENA      MALA
     |         |
     v         |
  M_BUENA      |
     |         |
     +----+----+
          |
          v
      SENS_CAJA
          |
          v
     CLASIFICACIÓN
          |
          v
    CAJA DE BUENAS
          |
          | Movimiento manual
          v
    SEGUNDA BANDA
          |
          v
      ALISTAMIENTO
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Para representar de forma gráfica el proceso que ya habíamos
        definido, se utilizó ChatGPT como apoyo para organizar los
        elementos en una secuencia visual.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
con la lógica que te di del proyecto hazme un diagrama sencillo donde se
vea primero la primera banda, después el sensor de fruta, después la
clasificación y luego el segundo sensor y el servo, también muestra que
cuando se completan 5 buenas se detiene la primera banda y después con
otro start empieza la segunda banda
    </pre>

    <p>
        La representación fue revisada posteriormente para comprobar que
        correspondiera con la secuencia definida para el prototipo.
    </p>
</div>

<h2>2. Restricciones de diseño</h2>

<p>
    A partir de esto, definimos las principales restricciones del
    prototipo. Una de las primeras fue trabajar con una maqueta y no
    con una línea industrial real, por lo que fue necesario representar
    el proceso utilizando materiales y componentes disponibles.
</p>

<p>
    Para la estructura utilizamos cartón y trabajamos con motores DC
    controlados mediante un puente H. El controlador principal utilizado
    fue un ESP32 ejecutando la lógica mediante OpenPLC.
</p>

<p>
    Otra restricción fue la cantidad de mandarinas utilizadas para
    representar el proceso. Aunque el proceso real trabaja con cajas de
    50 mandarinas, en nuestro prototipo utilizamos 5 mandarinas buenas
    para poder demostrar el funcionamiento completo de la automatización.
</p>

<p>
    Para el control del servomotor utilizamos un Arduino UNO
    independiente. De esta forma, el ESP32 se encarga de la lógica
    principal del proceso y el Arduino se encarga directamente del
    movimiento del servomotor.
</p>

<p>
    También fue necesario mantener la lógica de clasificación separada
    del movimiento de las cajas, ya que la primera banda trabaja con
    las mandarinas y la segunda banda se activa posteriormente para
    transportar las cajas.
</p>

<p>
    Por último, para cada requisito definimos cómo comprobaríamos si
    realmente se cumplía mediante las pruebas realizadas sobre la
    simulación y el prototipo físico.
</p>

<h2>3. Solución propuesta</h2>

<p>
    La solución desarrollada utiliza un <strong>ESP32 con OpenPLC</strong>
    como controlador principal del proceso. En este se ejecuta la lógica
    desarrollada en lenguaje LADDER y se reciben las señales de los
    sensores y botones.
</p>

<p>
    Las salidas del ESP32 controlan los indicadores y los motores
    mediante un puente H. Para el servomotor se utiliza una salida
    específica que envía la orden al Arduino UNO.
</p>

<div class="arquitectura">
<pre>
                    +----------------------+
                    |        ESP32         |
                    |       OpenPLC        |
                    |       LADDER         |
                    +----------+-----------+
                               |
          +--------------------+--------------------+
          |                    |                    |
          v                    v                    v
      SENSORES              MOTORES          SERVO_COMPUERTA
          |                    |                    |
          |                    v                    v
          |                 PUENTE H           ARDUINO UNO
          |                                         |
          |                                         v
          |                                      SERVOMOTOR
          |
          v
     CLASIFICACIÓN
</pre>
</div>

<div class="ia">
    <strong>Uso de IA en la representación de la arquitectura:</strong>

    <p>
        Para organizar visualmente la arquitectura del sistema se utilizó
        ChatGPT como apoyo para convertir los componentes y conexiones que
        ya habíamos definido en un diagrama de bloques.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
con toda la información que te di del proyecto ayúdame a hacer un
diagrama de la arquitectura del sistema, quiero que aparezcan las
entradas, el ESP32 con OpenPLC y LADDER, los motores, el puente H,
el Arduino UNO y el servomotor, mostrando cómo se conectan entre ellos
    </pre>

    <p>
        El diagrama se revisó para comprobar que los elementos mostrados
        correspondieran con los componentes utilizados en el montaje.
    </p>
</div>

<h2>4. Arquitectura del sistema</h2>

<p>
    La arquitectura está dividida en cuatro partes principales:
    entradas, controlador, actuadores y mecanismo de clasificación.
</p>

<pre>
+------------------------------------------------------+
|                     ENTRADAS                         |
|                                                      |
| SENS_FRUTA    SENS_CAJA    START       STOP         |
+-------------------------+----------------------------+
                          |
                          v
                +-------------------+
                |       ESP32        |
                |      OpenPLC       |
                |      LADDER        |
                +---------+---------+
                          |
             +------------+------------+
             |            |            |
             v            v            v
          MOTOR         MOTOR       SERVO_COMPUERTA
          FRUTA         BANDA              |
             |            |                v
             v            v         +-------------+
       PRIMERA BANDA  SEGUNDA       | ARDUINO UNO |
                      BANDA          +------+------+
                                           |
                                           v
                                        SERVOMOTOR
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Para este diagrama se utilizó ChatGPT para organizar los elementos
        de la arquitectura que ya habían sido definidos y mostrar la
        relación entre las entradas, el controlador y las salidas.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
hazme un diagrama de bloques sencillo de este proyecto donde se vea
primero las entradas de los sensores y botones, después el ESP32 con
OpenPLC y LADDER, y desde ahí los motores y la salida del servo que va
al Arduino UNO y después al servomotor
    </pre>

    <p>
        La representación fue comparada con el montaje físico para
        comprobar que la distribución correspondiera con el sistema.
    </p>
</div>

<h2>5. Variables</h2>

<p>
    Las variables fueron definidas de acuerdo con la función que cumplen
    dentro del proceso.
</p>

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

<h2>6. Diagrama secuencial</h2>

<p>
    La secuencia desarrollada para el proceso es la siguiente:
</p>

<pre>
                         START
                           |
                           v
                  PRIMERA BANDA ON
                           |
                           v
                     SENS_FRUTA
                      /       \
                  BUENA       MALA
                    |           |
                    v           |
                 M_BUENA        |
                    |           |
                    +-----+-----+
                          |
                          v
                      SENS_CAJA
                          |
                          v
                   ¿M_BUENA = 1?
                     /       \
                   SI         NO
                   |           |
                   v           v
                SERVO 40°   CONTINÚA
                   |
                   v
                 CTU + 1
                   |
                   v
                ¿5 buenas?
                 /     \
               NO       SI
               |         |
               v         v
           Continúa   CAJA_LLENA
                          |
                          v
                  PRIMERA BANDA OFF
                          |
                          v
                        START
                          |
                          v
                  SEGUNDA BANDA ON
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Para representar la secuencia del proceso se utilizó ChatGPT como
        apoyo para convertir la lógica que ya habíamos definido en un
        diagrama paso a paso.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
hazme de manera grafica la logica completa del proyecto desde que se
presiona start hasta que se completan las 5 mandarinas buenas y luego
se presiona start otra vez para activar la segunda banda
    </pre>

    <p>
        El diagrama se revisó comparándolo con la secuencia implementada
        en OpenPLC.
    </p>
</div>

<h2>7. Programación LADDER</h2>

<p>
    La programación se desarrolló utilizando LADDER en OpenPLC.
    La lógica se divide principalmente en el inicio del sistema,
    clasificación, control del servomotor, conteo y activación de la
    segunda banda.
</p>

<h3>Inicio del proceso</h3>

<pre>
BOTON_START
     |
     v
MARCHA_SISTEMA
     |
     v
MOTOR_FRUTA
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Se utilizó ChatGPT para representar de manera sencilla la relación
        entre el botón de inicio, la memoria del sistema y la primera
        banda a partir de la lógica que ya habíamos definido.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
como debería verse en ladder la lógica para que cuando presione start
se active la primera banda y quede funcionando hasta que se complete
el contador
    </pre>

    <p>
        La representación se utilizó como referencia visual y fue
        comparada con la programación realizada en OpenPLC.
    </p>
</div>

<h3>Memoria de mandarina buena</h3>

<pre>
SENS_FRUTA
     |
     v
M_BUENA
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Se utilizó ChatGPT para comprender cómo representar la condición
        de una mandarina buena mediante una variable interna que pudiera
        conservarse hasta el segundo sensor.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
como hago en ladder para guardar que una mandarina fue buena en el
primer sensor y después usar esa información cuando llegue al segundo
sensor
    </pre>

    <p>
        La lógica obtenida se contrastó con el comportamiento esperado
        del proceso.
    </p>
</div>

<h3>Clasificación</h3>

<pre>
SENS_CAJA
    AND
M_BUENA
    |
    v
   TP0
    |
    v
SERVO_COMPUERTA
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Se utilizó ChatGPT para representar la condición necesaria para
        activar el servomotor únicamente cuando la mandarina había sido
        identificada como buena y llegaba al segundo sensor.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
si detecta las mandarinas pero no activa nunca el servomotor como
funciona directamente como debe verse el grafico el ladder del
servomotor para que funcione
    </pre>

    <p>
        La lógica fue revisada posteriormente con las variables utilizadas
        en OpenPLC.
    </p>
</div>

<h3>Contador</h3>

<pre>
Mandarina buena
       |
       v
      CTU0
       |
       v
        5
       |
       v
  CAJA_LLENA
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Para comprender y representar el funcionamiento del contador se
        utilizó ChatGPT como apoyo de aprendizaje.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
como funciona un contador CTU en ladder y como hago para que cuando
llegue a 5 active una variable de caja llena
    </pre>

    <p>
        La información se contrastó con la configuración utilizada en
        OpenPLC y con las pruebas realizadas.
    </p>
</div>

<h3>Segunda banda</h3>

<pre>
CAJA_LLENA
     +
  START
     |
     v
MARCHA_BANDA2
     |
     v
MOTOR_BANDA
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Se utilizó ChatGPT para representar la lógica de transición entre
        la primera banda y la segunda banda después de completar las
        cinco mandarinas buenas.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
como hago la lógica en ladder para que después de completar las 5
mandarinas buenas la primera banda se apague y cuando vuelva a
presionar start se active la segunda banda
    </pre>

    <p>
        La representación se comprobó con la secuencia definida para
        el prototipo.
    </p>
</div>

<h2>8. Montaje físico</h2>

<p>
    Para realizar el prototipo construimos una maqueta utilizando cartón
    para representar la estructura de las bandas y los puntos de
    clasificación.
</p>

<div class="imagen">
    <img src="images/montaje-general.jpg" alt="Montaje físico completo">
    <p>Figura 2. Montaje físico completo del prototipo.</p>
</div>

<h3>Componentes utilizados</h3>

<ul>
    <li>ESP32.</li>
    <li>Arduino UNO.</li>
    <li>Motores DC.</li>
    <li>Puente H.</li>
    <li>Sensores.</li>
    <li>Servomotor.</li>
    <li>LEDs.</li>
    <li>Botones START y STOP.</li>
    <li>Cartón.</li>
    <li>Fuente de alimentación.</li>
</ul>

<h3>Distribución del montaje</h3>

<pre>
                    PRIMERA BANDA
══════════════════════════════════════════════►

        SENS_FRUTA             SENS_CAJA
            |                       |
            v                       v
      Clasificación             Servo
                                 40°
                                  |
                                  v
                         CAJA DE BUENAS


                    SEGUNDA BANDA
══════════════════════════════════════════════►

                 CAJA DE BUENAS

             Movimiento manual
                    |
                    v
             Segunda banda
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Para representar la distribución física del montaje se utilizó
        ChatGPT como apoyo para convertir la descripción del montaje en
        un esquema sencillo.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
hazme un esquema sencillo de como debería verse el montaje teniendo
en cuenta que hay una primera banda donde están los sensores y el servo
y después una segunda banda donde se coloca manualmente la caja de
mandarinas buenas
    </pre>

    <p>
        El esquema se utilizó únicamente como representación de la
        distribución física que ya habíamos construido.
    </p>
</div>

<div class="imagen">
    <img src="images/montaje-bandas.jpg" alt="Montaje de las dos bandas">
    <p>Figura 3. Distribución de las dos bandas transportadoras.</p>
</div>

<h2>9. Control del servomotor</h2>

<p>
    El control del servomotor se divide entre el ESP32 y el Arduino UNO.
    El ESP32 determina cuándo debe realizarse la clasificación y el
    Arduino UNO controla directamente el movimiento del servomotor.
</p>

<pre>
SENS_FRUTA
     |
     v
 M_BUENA
     |
     v
 SENS_CAJA
     |
     v
M_BUENA AND SENS_CAJA
     |
     v
    TP0
     |
     v
SERVO_COMPUERTA
     |
     v
 Arduino UNO
     |
     v
 Servomotor
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Para representar la secuencia de control del servomotor se utilizó
        ChatGPT como apoyo para organizar las señales y mostrar qué ocurre
        desde los sensores hasta el movimiento del servo.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
dame de manera grafica la lógica para que el servo solo se active cuando
SENS_CAJA detecte la mandarina y M_BUENA sea verdadero y después vuelva
a cero
    </pre>

    <p>
        La representación se revisó con la lógica implementada en el
        programa.
    </p>
</div>

<h3>Conexión de control</h3>

<pre>
ESP32 GPIO25
     |
     v
Arduino UNO D7
     |
     v
Arduino UNO D9
     |
     v
Servomotor
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Para comprender cómo realizar la conexión entre el ESP32 y el
        Arduino UNO se utilizó ChatGPT como apoyo para explorar una
        alternativa al control directo del servomotor desde OpenPLC.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
como conecto el arduiono al esp32
    </pre>

    <p>
        A partir de esta consulta se revisó la posibilidad de utilizar
        una salida digital del ESP32 como señal de entrada para el Arduino
        UNO, manteniendo una tierra común.
    </p>
</div>

<h3>Funcionamiento</h3>

<pre>
SERVO_COMPUERTA = HIGH
          |
          v
       Servo 40°
          |
          v
   Tiempo de desvío
          |
          v
       Servo 0°
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Se utilizó ChatGPT para representar de manera sencilla la
        secuencia de movimiento del servomotor a partir de la señal
        enviada por el controlador.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
como debería verse la lógica del servo si cuando recibe la señal del
esp32 tiene que moverse a 40 grados durante un tiempo y después volver
a cero
    </pre>

    <p>
        La representación se comparó con el comportamiento observado
        durante las pruebas del servomotor.
    </p>
</div>

<h3>Código utilizado en Arduino UNO</h3>

<pre><code>#include &lt;Servo.h&gt;

const int PIN_ENTRADA_PLC = 7;
const int PIN_SERVO       = 9;

const int ANGULO_REPOSO   = 0;
const int ANGULO_DESVIO   = 40;

const unsigned long TIEMPO_DESVIO_MS = 6000;
const unsigned long FILTRO_MS        = 20;

Servo compuerta;

bool estadoEstable   = LOW;
bool lecturaAnterior = LOW;
unsigned long tCambioLectura = 0;

bool desviando = false;
unsigned long tInicioDesvio = 0;

void setup() {
  pinMode(PIN_ENTRADA_PLC, INPUT);

  compuerta.attach(PIN_SERVO);
  compuerta.write(ANGULO_REPOSO);

  Serial.begin(9600);

  Serial.println(F("Servo compuerta listo"));
}

void loop() {

  unsigned long ahora = millis();

  bool lectura = digitalRead(PIN_ENTRADA_PLC);

  if (lectura != lecturaAnterior) {
    tCambioLectura = ahora;
    lecturaAnterior = lectura;
  }

  if ((ahora - tCambioLectura) >= FILTRO_MS &&
      lectura != estadoEstable) {

    estadoEstable = lectura;

    if (estadoEstable == HIGH && !desviando) {

      compuerta.write(ANGULO_DESVIO);

      desviando = true;
      tInicioDesvio = ahora;

      Serial.println(
        F("Mandarina BUENA - servo a 40 grados")
      );
    }
  }

  if (desviando &&
      (ahora - tInicioDesvio) >= TIEMPO_DESVIO_MS) {

    compuerta.write(ANGULO_REPOSO);

    desviando = false;

    Serial.println(
      F("Servo de regreso a 0 grados")
    );
  }
}</code></pre>

<div class="ia">
    <strong>Uso de IA en el desarrollo del código:</strong>

    <p>
        Para realizar una prueba independiente del servomotor se utilizó
        ChatGPT como apoyo de aprendizaje para conocer los pines y la
        estructura básica de un programa de Arduino.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
dame el código para hacer la prueba de funcionamiento de un servo motor
en arduino uno y dime los pines para conectarlo
    </pre>

    <p>
        Posteriormente se utilizó el funcionamiento aprendido como
        referencia para implementar el control del servomotor utilizado
        en el montaje.
    </p>
</div>

<h2>10. HMI CODESYS</h2>

<p>
    El HMI fue desarrollado en CODESYS para representar visualmente el
    comportamiento del proceso.
</p>

<p>
    En la interfaz se muestran los estados de la primera banda, segunda
    banda, sensores, servomotor, indicadores, botón de inicio, botón de
    parada y el conteo de mandarinas buenas.
</p>

<div class="imagen">
    <img src="images/hmi-codesys.png" alt="HMI desarrollado en CODESYS">
    <p>Figura 4. HMI del proceso desarrollado en CODESYS.</p>
</div>

<h3>Secuencia representada en el HMI</h3>

<pre>
1. START
      |
      v
2. Primera banda activa
      |
      v
3. Sensor detecta mandarina
      |
      v
4. Se determina si es buena
      |
      v
5. Segundo sensor detecta llegada
      |
      v
6. Servo a 40° si es buena
      |
      v
7. Contador aumenta
      |
      v
8. Cinco mandarinas buenas
      |
      v
9. Primera banda se detiene
      |
      v
10. Caja de buenas
      |
      v
11. Movimiento manual de la caja
      |
      v
12. Caja colocada en segunda banda
      |
      v
13. Segundo START
      |
      v
14. Segunda banda activa
</pre>

<div class="ia">
    <strong>Uso de IA en la representación:</strong>

    <p>
        Para representar la secuencia que debía mostrar el HMI se utilizó
        ChatGPT como apoyo para organizar los estados del proceso en un
        flujo sencillo.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
como debería quedar la secuencia del HMI para mostrar primero la primera
banda, después la clasificación, el servo, el contador de 5 mandarinas,
la caja llena y después la segunda banda
    </pre>

    <p>
        La secuencia fue revisada con el funcionamiento definido para
        el sistema.
    </p>
</div>

<h2>11. Validación</h2>

<p>
    Para validar el funcionamiento realizamos pruebas individuales y
    posteriormente pruebas de la secuencia completa.
</p>

<table>
    <thead>
        <tr>
            <th>Prueba</th>
            <th>Resultado esperado</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Presionar START</td>
            <td>Primera banda activa</td>
        </tr>

        <tr>
            <td>Activar SENS_FRUTA</td>
            <td>Se registra mandarina buena</td>
        </tr>

        <tr>
            <td>Activar SENS_CAJA con M_BUENA</td>
            <td>Servo a 40°</td>
        </tr>

        <tr>
            <td>Activar SENS_CAJA sin M_BUENA</td>
            <td>Servo permanece en 0°</td>
        </tr>

        <tr>
            <td>Primera mandarina buena</td>
            <td>Contador = 1</td>
        </tr>

        <tr>
            <td>Segunda mandarina buena</td>
            <td>Contador = 2</td>
        </tr>

        <tr>
            <td>Tercera mandarina buena</td>
            <td>Contador = 3</td>
        </tr>

        <tr>
            <td>Cuarta mandarina buena</td>
            <td>Contador = 4</td>
        </tr>

        <tr>
            <td>Quinta mandarina buena</td>
            <td>Contador = 5</td>
        </tr>

        <tr>
            <td>Quinta buena</td>
            <td>Primera banda se detiene</td>
        </tr>

        <tr>
            <td>Movimiento manual de la caja</td>
            <td>La caja de buenas se coloca sobre la segunda banda</td>
        </tr>

        <tr>
            <td>Segundo START</td>
            <td>Segunda banda activa</td>
        </tr>

        <tr>
            <td>STOP</td>
            <td>Sistema detenido</td>
        </tr>
    </tbody>
</table>

<div class="ia">
    <strong>Uso de IA en la organización de la validación:</strong>

    <p>
        Para organizar las pruebas del sistema se utilizó ChatGPT como
        apoyo para convertir la secuencia de funcionamiento en una tabla
        de pruebas.
    </p>

    <p><strong>Instrucción utilizada:</strong></p>

    <pre>
hazme una tabla de pruebas para este proyecto donde se pruebe start,
stop, los dos sensores, el servo, el contador de 5 mandarinas buenas,
la parada de la primera banda y el inicio de la segunda banda
    </pre>

    <p>
        Las pruebas fueron realizadas posteriormente sobre el sistema
        y los resultados fueron determinados a partir del comportamiento
        observado.
    </p>
</div>

<div class="imagen">
    <img src="images/prueba-sistema.jpg" alt="Prueba física del sistema">
    <p>Figura 5. Prueba del funcionamiento del prototipo.</p>
</div>

<h2>12. Roles y contribuciones</h2>

<h3>Santiago Martinez Rodriguez</h3>

<ul>
    <li>Diseño de la lógica del proceso.</li>
    <li>Definición de la secuencia de clasificación.</li>
    <li>Definición de las condiciones para identificar las mandarinas buenas.</li>
    <li>Diseño de la lógica del contador.</li>
    <li>Diseño de la interacción entre las dos bandas.</li>
    <li>Participación en el montaje físico.</li>
    <li>Pruebas del funcionamiento.</li>
</ul>

<h3>Esteban David Hernandez Parra</h3>

<ul>
    <li>Configuración de variables.</li>
    <li>Implementación de la lógica en OpenPLC.</li>
    <li>Configuración de entradas y salidas del ESP32.</li>
    <li>Implementación del control del servomotor mediante Arduino UNO.</li>
    <li>Desarrollo de la documentación técnica.</li>
    <li>Pruebas del sistema.</li>
    <li>Implementación y documentación del HMI.</li>
</ul>

<h2>13. Uso de Inteligencia Artificial</h2>

<p>
    Durante el desarrollo se utilizó <strong>ChatGPT</strong> como apoyo
    principalmente para comprender conceptos técnicos, solucionar dudas
    puntuales y explorar alternativas para el funcionamiento del montaje.
</p>

<p>
    Las consultas se realizaron de manera directa y estuvieron relacionadas
    principalmente con Arduino, ESP32, OpenPLC, LADDER y el control del
    servomotor.
</p>

<h3>Consultas técnicas</h3>

<pre>
dame el código para hacer la prueba de funcionamiento de un servo motor
en arduino uno y dime los pines para conectarlo
</pre>

<pre>
como conecto el arduiono al esp32
</pre>

<pre>
openPLC dime como lo configuro para que funcione el servomotor con un
modulo o algo
</pre>

<pre>
y si no tengo directamene el modulo que puedo utilizar tengo un arduino
Uno aparte del esp32
</pre>

<pre>
si detecta las mandarinas pero no activa nunca el servomotor como
funciona directamente como debe verse el grafico el ladder del
servomotor para que funcione
</pre>

<p>
    También se realizaron consultas para comprender cómo conservar la
    clasificación de una mandarina desde el primer sensor hasta el
    segundo sensor, cómo utilizar un contador para las cinco mandarinas
    buenas y cómo realizar la transición entre las dos bandas.
</p>

<h3>Uso de IA para representaciones</h3>

<p>
    Además de las consultas técnicas, se utilizó ChatGPT para transformar
    información que ya había sido definida por el equipo en representaciones
    gráficas sencillas. Estas representaciones incluyen la arquitectura,
    secuencia del proceso, lógica del servomotor, distribución del montaje
    y organización de las pruebas.
</p>

<p>
    En estos casos la IA se utilizó como apoyo para organizar visualmente
    las ideas y no para definir los componentes del montaje ni reemplazar
    las pruebas realizadas por el equipo.
</p>

<h3>Uso de IA para la Wiki</h3>

<p>
    También se utilizó ChatGPT para convertir la estructura de contenido
    que ya se había construido para la Wiki en código HTML listo para
    incorporarlo al repositorio de GitHub.
</p>

<p>
    La información técnica de la Wiki fue definida a partir del trabajo
    realizado por el equipo, incluyendo el montaje físico, las variables,
    la lógica de OpenPLC, el código utilizado en Arduino UNO y las pruebas
    realizadas.
</p>

<h3>Verificación</h3>

<p>
    Las respuestas relacionadas con el funcionamiento técnico fueron
    contrastadas con el comportamiento observado en el montaje físico y
    con las pruebas realizadas sobre OpenPLC, ESP32 y Arduino UNO.
</p>

<p>
    La IA fue utilizada como herramienta de aprendizaje, exploración de
    alternativas y apoyo para organizar representaciones, mientras que
    la implementación y validación del prototipo fueron realizadas por
    el equipo.
</p>

<div class="nota">
    <strong>Nota:</strong>

    <p>
        Las instrucciones mostradas en esta sección deben corresponder a
        las consultas que realmente hayan sido utilizadas durante el
        desarrollo. En caso de que el docente solicite el enlace de las
        conversaciones, se debe agregar el enlace correspondiente.
    </p>
</div>

<h2>14. Conclusiones</h2>

<p>
    El desarrollo del prototipo permitió representar el proceso de
    clasificación y empaque de mandarinas mediante una solución
    automatizada utilizando sensores, actuadores, motores DC, un ESP32,
    OpenPLC y un Arduino UNO.
</p>

<p>
    La primera banda permite realizar la detección y clasificación de
    las mandarinas. La información obtenida en el primer sensor se
    conserva mediante <code>M_BUENA</code> para posteriormente tomar
    la decisión cuando la mandarina llega al segundo sensor.
</p>

<p>
    Cuando la mandarina es buena y llega al punto de clasificación,
    se activa el servomotor y este realiza el movimiento hasta
    <strong>40°</strong> para desviar la mandarina. Posteriormente
    regresa a su posición inicial.
</p>

<p>
    El contador permite detener la primera banda después de completar
    las cinco mandarinas buenas establecidas para el prototipo.
    Después de esto, la caja de mandarinas buenas es colocada
    manualmente sobre la segunda banda y un nuevo <code>START</code>
    permite activar dicha banda.
</p>

<p>
    La integración entre OpenPLC, ESP32 y Arduino UNO permitió separar
    la lógica de automatización del control directo del servomotor y
    comprobar el funcionamiento del proceso mediante el prototipo
    físico.
</p>

<div class="footer">
    <p>
        <strong>Fruver 1A S.A. — Automatización del proceso de
        empaque de mandarinas</strong>
    </p>

    <p>
        Santiago Martinez Rodriguez · Esteban David Hernandez Parra
    </p>
</div>

</body>
</html>