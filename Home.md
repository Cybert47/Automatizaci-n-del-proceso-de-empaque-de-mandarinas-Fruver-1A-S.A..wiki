# Automatización del proceso de empaque de mandarinas

## Integrantes

- **Santiago Martinez Rodriguez**
- **Esteban David Hernandez Parra**

---

## 1. Descripción del proceso

El proceso planteado corresponde a la automatización de una línea de empaquetamiento de mandarinas de la empresa Fruver 1A S.A. El objetivo es automatizar principalmente la clasificación de las mandarinas y el movimiento de las cajas mediante dos bandas transportadoras.

La primera banda es utilizada para transportar las mandarinas y realizar la clasificación. Sobre esta banda se encuentran dos sensores. El primero permite identificar si la mandarina cumple con la condición establecida para ser considerada buena y el segundo detecta cuando la mandarina llega al punto donde se realiza la clasificación.

Cuando se detecta una mandarina buena, esta condición se almacena en una variable interna para poder utilizarla posteriormente cuando la mandarina llegue al segundo sensor.

El proceso real considera cajas de 50 mandarinas, pero para el prototipo se trabajó con 5 mandarinas buenas para poder representar la secuencia completa en una escala reducida.

Después de completar las 5 mandarinas buenas, la primera banda se detiene. La caja de mandarinas buenas se coloca manualmente sobre la segunda banda y, al presionar nuevamente el botón de inicio, se activa esta banda para continuar con el proceso.

### Secuencia general

```text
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
```

### Uso de Inteligencia Artificial

Para representar de forma gráfica el proceso que ya habíamos definido, se utilizó ChatGPT como apoyo para organizar los elementos en una secuencia visual.

La instrucción utilizada fue:

> con la lógica que te di del proyecto hazme un diagrama sencillo donde se vea primero la primera banda, después el sensor de fruta, después la clasificación y luego el segundo sensor y el servo, también muestra que cuando se completan 5 buenas se detiene la primera banda y después con otro start empieza la segunda banda

La representación fue revisada posteriormente para comprobar que correspondiera con la secuencia definida para el prototipo.

---

## 2. Restricciones de diseño

A partir de esto, definimos las principales restricciones del prototipo. Una de las primeras fue trabajar con una maqueta y no con una línea industrial real, por lo que fue necesario representar el proceso utilizando materiales y componentes disponibles.

Para la estructura utilizamos cartón y trabajamos con motores DC controlados mediante un puente H. El controlador principal utilizado fue un ESP32 ejecutando la lógica mediante OpenPLC.

Otra restricción fue la cantidad de mandarinas utilizadas para representar el proceso. Aunque el proceso real trabaja con cajas de 50 mandarinas, en nuestro prototipo utilizamos 5 mandarinas buenas para poder demostrar el funcionamiento completo de la automatización.

Para el control del servomotor utilizamos un Arduino UNO independiente. De esta forma, el ESP32 se encarga de la lógica principal del proceso y el Arduino se encarga directamente del movimiento del servomotor.

También fue necesario mantener la lógica de clasificación separada del movimiento de las cajas, ya que la primera banda trabaja con las mandarinas y la segunda banda se activa posteriormente para transportar las cajas.

Por último, para cada requisito definimos cómo comprobaríamos si realmente se cumplía mediante las pruebas realizadas sobre la simulación y el prototipo físico.

---

## 3. Solución propuesta

La solución desarrollada utiliza un ESP32 con OpenPLC como controlador principal del proceso. En este se ejecuta la lógica desarrollada en lenguaje LADDER y se reciben las señales de los sensores y botones.

Las salidas del ESP32 controlan los indicadores y los motores mediante un puente H. Para el servomotor se utiliza una salida específica que envía la orden al Arduino UNO.

La distribución general del sistema es:

```text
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
```

### Uso de Inteligencia Artificial

Para organizar visualmente la arquitectura del sistema se utilizó ChatGPT como apoyo para convertir los componentes y conexiones que ya habíamos definido en un diagrama de bloques.

La instrucción utilizada fue:

> con toda la información que te di del proyecto ayúdame a hacer un diagrama de la arquitectura del sistema, quiero que aparezcan las entradas, el ESP32 con OpenPLC y LADDER, los motores, el puente H, el Arduino UNO y el servomotor, mostrando cómo se conectan entre ellos

El diagrama se revisó para comprobar que los elementos mostrados correspondieran con los componentes utilizados en el montaje.

---

## 4. Arquitectura del sistema

La arquitectura está dividida en cuatro partes principales: entradas, controlador, actuadores y mecanismo de clasificación.

```text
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
```

### Uso de Inteligencia Artificial

Para este diagrama se utilizó ChatGPT para organizar los elementos de la arquitectura que ya habían sido definidos y mostrar la relación entre las entradas, el controlador y las salidas.

La instrucción utilizada fue:

> hazme un diagrama de bloques sencillo de este proyecto donde se vea primero las entradas de los sensores y botones, después el ESP32 con OpenPLC y LADDER, y desde ahí los motores y la salida del servo que va al Arduino UNO y después al servomotor

La representación fue comparada con el montaje físico para comprobar que la distribución correspondiera con el sistema.

---

## 5. Variables

Las variables fueron definidas de acuerdo con la función que cumplen dentro del proceso.

| Variable | Tipo | Dirección | Descripción |
|---|---|---|---|
| SENS_FRUTA | BOOL | %IX0.0 | Detecta la mandarina |
| SENS_CAJA | BOOL | %IX0.1 | Detecta la llegada de la mandarina al punto de clasificación |
| BOTON_START | BOOL | %IX0.2 | Inicia el proceso |
| BOTON_STOP | BOOL | %IX0.3 | Detiene el proceso |
| LED_MARCHA | BOOL | %QX0.0 | Indica que el sistema está funcionando |
| LED_FALLA | BOOL | %QX0.1 | Indica una condición de parada |
| MOTOR_FRUTA | BOOL | %QX0.2 | Controla la primera banda transportadora |
| MOTOR_BANDA | BOOL | %QX0.3 | Controla la segunda banda transportadora |
| SERVO_COMPUERTA | BOOL | %QX0.4 | Envía la orden de accionamiento al servomotor |
| MARCHA_SISTEMA | BOOL | Interna | Indica que la primera banda está en funcionamiento |
| MARCHA_BANDA2 | BOOL | Interna | Indica que la segunda banda está en funcionamiento |
| M_BUENA | BOOL | Interna | Guarda la condición de que la mandarina fue clasificada como buena |
| CAJA_LLENA | BOOL | Interna | Indica que se completaron las 5 mandarinas buenas |
| RESET_CONT | BOOL | Interna | Reinicia el contador de mandarinas buenas |
| SISTEMA_PARADO | BOOL | Interna | Indica que el sistema se encuentra detenido |
| CONTEO_BUENAS | INT | Interna | Almacena la cantidad de mandarinas buenas contabilizadas |
| CTU0 | CTU | Interna | Realiza el conteo de mandarinas buenas |
| TP0 | TP | Interna | Controla el tiempo de accionamiento del servomotor |

---

## 6. Diagrama secuencial

El funcionamiento completo del sistema se puede representar mediante la siguiente secuencia:

```text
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
```

### Funcionamiento de la secuencia

1. Se presiona START.
2. Se activa la primera banda.
3. SENS_FRUTA detecta una mandarina.
4. Se determina si la mandarina es buena.
5. Si es buena, se activa M_BUENA.
6. La mandarina continúa hasta SENS_CAJA.
7. Si SENS_CAJA detecta la mandarina y M_BUENA está activa, se acciona el servomotor.
8. El servomotor se mueve a 40° para realizar el desvío.
9. La mandarina buena es contabilizada.
10. El proceso continúa hasta completar 5 mandarinas buenas.
11. Al llegar a 5, se activa CAJA_LLENA.
12. La primera banda se detiene.
13. La caja de buenas se mueve manualmente hacia la segunda banda.
14. Se presiona nuevamente START.
15. Se activa la segunda banda.
16. La caja continúa hacia el punto de alistamiento.

---

## 7. Programación LADDER

La programación en OpenPLC se realizó mediante lógica LADDER. La lógica se dividió en diferentes partes para controlar el inicio, la clasificación, el conteo, el servomotor y la segunda banda.

### 7.1 Inicio de la primera banda

```text
BOTON_START
     |
     v
MARCHA_SISTEMA
     |
     v
MOTOR_FRUTA
```

Cuando se presiona BOTON_START, se activa la variable interna MARCHA_SISTEMA, permitiendo activar MOTOR_FRUTA.

### 7.2 Memoria de clasificación

```text
SENS_FRUTA
     |
     v
M_BUENA
```

Cuando el sensor identifica una mandarina buena, se almacena esta condición en M_BUENA.

Esta memoria permite conservar la clasificación hasta que la mandarina llegue al segundo sensor.

### 7.3 Activación del servomotor

```text
SENS_CAJA
    AND
M_BUENA
    |
    v
   TP0
    |
    v
SERVO_COMPUERTA
```

El servomotor solamente recibe la orden cuando se cumplen simultáneamente las dos condiciones:

```text
SENS_CAJA = 1
M_BUENA = 1
```

El temporizador TP0 mantiene activa la salida durante el tiempo establecido.

### 7.4 Conteo de mandarinas buenas

```text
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
```

Cada mandarina buena que llega al punto de clasificación incrementa el contador.

Cuando CTU0 alcanza el valor de 5, se activa CAJA_LLENA.

### 7.5 Activación de la segunda banda

```text
CAJA_LLENA
     +
  START
     |
     v
MARCHA_BANDA2
     |
     v
MOTOR_BANDA
```

Cuando la caja está completa, la primera banda se detiene.

Después de realizar manualmente el traslado de la caja a la segunda banda, se presiona nuevamente START para activar MARCHA_BANDA2 y posteriormente MOTOR_BANDA.

### 7.6 Parada de la primera banda

La primera banda depende de MARCHA_SISTEMA y de que la caja todavía no haya sido completada.

La condición general es:

```text
MARCHA_SISTEMA
      |
      +------ NOT CAJA_LLENA
      |
      v
MOTOR_FRUTA
```

Por lo tanto, cuando CAJA_LLENA = 1, la primera banda deja de recibir la orden de funcionamiento.

---

## 8. Montaje físico

El prototipo fue construido utilizando una estructura de maqueta, motores DC, sensores, ESP32, Arduino UNO, puente H y un servomotor.

La primera banda se utiliza para transportar las mandarinas y realizar la clasificación.

La segunda banda se utiliza posteriormente para transportar la caja de mandarinas buenas.

El movimiento de la caja entre las dos bandas se realiza manualmente.

```text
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
```

### Distribución de los componentes

```text
+--------------------+
|       ESP32        |
|      OpenPLC       |
+---------+----------+
          |
          +--------------------+
          |                    |
          v                    v
     Sensores              Puente H
                               |
                         +-----+-----+
                         |           |
                         v           v
                    Motor banda   Motor banda
                       1              2

          ESP32 GPIO25
                |
                v
          Arduino UNO
                |
                v
           Servomotor
```

---

## 9. Control del servomotor

El servomotor se utiliza para realizar el desvío de las mandarinas clasificadas como buenas.

Debido a que el ESP32 no realiza directamente el control del servomotor en el prototipo, se utilizó un Arduino UNO independiente.

El ESP32 genera la señal SERVO_COMPUERTA, que es recibida por el Arduino UNO.

La secuencia de control es:

```text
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
```

Cuando se cumplen las condiciones, el Arduino mueve el servomotor hasta 40°.

Después del tiempo establecido, el servomotor regresa a su posición inicial de 0°.

### Conexión ESP32 - Arduino UNO

```text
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
```

La alimentación del servomotor se realiza mediante una fuente externa de 5 V.

El GND de la fuente, el Arduino UNO y el ESP32 deben compartir referencia común.

### Funcionamiento

```text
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
```

### Código utilizado en Arduino UNO

```cpp
#include <Servo.h>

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
}
```

---

## 10. HMI CODESYS

El HMI permite representar visualmente el funcionamiento del proceso y mostrar el estado de los principales elementos del sistema.

La interfaz debe representar principalmente:

- Estado de la primera banda.
- Estado de la segunda banda.
- Estado de SENS_FRUTA.
- Estado de SENS_CAJA.
- Estado del servomotor.
- Contador de mandarinas buenas.
- Estado de CAJA_LLENA.
- Botón START.
- Botón STOP.
- Estado general del sistema.

### Representación del proceso

```text
+--------------------------------------------------+
|             SISTEMA DE EMPAQUE                   |
+--------------------------------------------------+

        [ START ]       [ STOP ]

              ESTADO: MARCHA
                   |
                   v

       +-----------------------+
       |    PRIMERA BANDA      |
       |       [ ON ]          |
       +-----------------------+
                   |
                   v
             SENS_FRUTA
                   |
                   v
            CLASIFICACIÓN
                   |
                   v
              SENS_CAJA
                   |
                   v
             SERVO 40°

       CONTADOR: 3 / 5

       ESTADO CAJA: EN PROCESO

                   |
                   v

       +-----------------------+
       |     CAJA DE BUENAS    |
       +-----------------------+
                   |
          Movimiento manual
                   |
                   v

       +-----------------------+
       |     SEGUNDA BANDA     |
       |       [ OFF ]         |
       +-----------------------+
```

Cuando el contador llega a 5:

```text
CONTADOR: 5 / 5

CAJA_LLENA = TRUE

PRIMERA BANDA = OFF

        |
        v

CAJA DE BUENAS

Movimiento manual

        |
        v

SEGUNDA BANDA

Nuevo START

        |
        v

SEGUNDA BANDA = ON
```

### Secuencia representada en el HMI

```text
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
```

---

## 11. Validación

La validación se realizó mediante pruebas sobre la lógica de OpenPLC y el montaje físico.

| Prueba | Condición | Resultado esperado |
|---|---|---|
| START | Presionar START | Se activa la primera banda |
| STOP | Presionar STOP | Se detiene el proceso |
| SENS_FRUTA | Detectar mandarina buena | Se activa M_BUENA |
| SENS_FRUTA | Detectar mandarina mala | No se activa M_BUENA |
| SENS_CAJA | Mandarina buena llega al punto | Se activa el control del servo |
| Servomotor | SERVO_COMPUERTA = 1 | Servo se mueve a 40° |
| Servomotor | Finaliza el tiempo | Servo regresa a 0° |
| Contador | Llega una mandarina buena | El contador aumenta |
| Contador | Se completan 5 buenas | Se activa CAJA_LLENA |
| Primera banda | CAJA_LLENA = 1 | Primera banda se detiene |
| Movimiento de caja | Caja completa | Caja se coloca manualmente en segunda banda |
| Segunda banda | Nuevo START | Segunda banda se activa |

### Criterio de funcionamiento

El sistema se considera funcionando correctamente cuando se cumple la secuencia completa:

```text
START
  |
  v
Primera banda
  |
  v
Detección de mandarina
  |
  v
Clasificación
  |
  v
Memoria de mandarina buena
  |
  v
Segundo sensor
  |
  v
Servo a 40°
  |
  v
Conteo
  |
  v
5 mandarinas buenas
  |
  v
Primera banda OFF
  |
  v
Movimiento manual de caja
  |
  v
Nuevo START
  |
  v
Segunda banda ON
```

### Uso de Inteligencia Artificial

Para organizar las pruebas del sistema se utilizó ChatGPT como apoyo para convertir la secuencia de funcionamiento en una tabla de pruebas.

La instrucción utilizada fue:

> hazme una tabla de pruebas para este proyecto donde se pruebe start, stop, los dos sensores, el servo, el contador de 5 mandarinas buenas, la parada de la primera banda y el inicio de la segunda banda

Las pruebas fueron realizadas posteriormente sobre el sistema y los resultados fueron determinados a partir del comportamiento observado.

---

## 12. Roles y contribuciones

### Santiago Martinez Rodriguez

- Diseño de la lógica del proceso.
- Definición de la secuencia de clasificación.
- Definición de las condiciones para identificar las mandarinas buenas.
- Diseño de la lógica del contador.
- Diseño de la interacción entre las dos bandas.
- Participación en el montaje físico.
- Pruebas del funcionamiento.

### Esteban David Hernandez Parra

- Configuración de variables.
- Implementación de la lógica en OpenPLC.
- Configuración de entradas y salidas del ESP32.
- Implementación del control del servomotor mediante Arduino UNO.
- Desarrollo de la documentación técnica.
- Pruebas del sistema.
- Implementación y documentación del HMI.

---

## 13. Uso de Inteligencia Artificial

Durante el desarrollo se utilizó ChatGPT como apoyo principalmente para comprender conceptos técnicos, solucionar dudas puntuales y explorar alternativas para el funcionamiento del montaje.

Las consultas se realizaron de manera directa y estuvieron relacionadas principalmente con Arduino, ESP32, OpenPLC, LADDER y el control del servomotor.

### Consultas técnicas

Algunas de las consultas realizadas fueron:

> dame el código para hacer la prueba de funcionamiento de un servo motor en arduino uno y dime los pines para conectarlo

> como conecto el arduiono al esp32

> openPLC dime como lo configuro para que funcione el servomotor con un modulo o algo

> y si no tengo directamene el modulo que puedo utilizar tengo un arduino Uno aparte del esp32

> si detecta las mandarinas pero no activa nunca el servomotor como funciona directamente como debe verse el grafico el ladder del servomotor para que funcione

También se realizaron consultas para comprender cómo conservar la clasificación de una mandarina desde el primer sensor hasta el segundo sensor, cómo utilizar un contador para las cinco mandarinas buenas y cómo realizar la transición entre las dos bandas.

### Uso de IA para representaciones

Además de las consultas técnicas, se utilizó ChatGPT para transformar información que ya había sido definida por el equipo en representaciones gráficas sencillas.

Estas representaciones incluyen:

- Diagrama de la secuencia del proceso.
- Diagrama de arquitectura.
- Diagrama de bloques de las conexiones.
- Diagrama secuencial.
- Representación de la lógica LADDER.
- Representación del control del servomotor.
- Distribución del montaje.
- Organización de las pruebas.

En estos casos la IA se utilizó como apoyo para organizar visualmente las ideas y no para definir los componentes del montaje ni reemplazar las pruebas realizadas por el equipo.

### Uso de IA para la Wiki

También se utilizó ChatGPT para convertir la estructura de contenido que ya se había construido para la Wiki en un formato compatible con GitHub Wiki.

La información técnica de la Wiki fue definida a partir del trabajo realizado por el equipo, incluyendo el montaje físico, las variables, la lógica de OpenPLC, el código utilizado en Arduino UNO y las pruebas realizadas.

### Verificación

Las respuestas relacionadas con el funcionamiento técnico fueron contrastadas con el comportamiento observado en el montaje físico y con las pruebas realizadas sobre OpenPLC, ESP32 y Arduino UNO.

La IA fue utilizada como herramienta de aprendizaje, exploración de alternativas y apoyo para organizar representaciones, mientras que la implementación y validación del prototipo fueron realizadas por el equipo.

---

## 14. Conclusiones

El desarrollo del prototipo permitió representar el proceso de clasificación y empaque de mandarinas mediante una solución automatizada utilizando sensores, actuadores, motores DC, un ESP32, OpenPLC y un Arduino UNO.

La primera banda permite realizar la detección y clasificación de las mandarinas. La información obtenida en el primer sensor se conserva mediante M_BUENA para posteriormente tomar la decisión cuando la mandarina llega al segundo sensor.

Cuando la mandarina es buena y llega al punto de clasificación, se activa el servomotor y este realiza el movimiento hasta 40° para desviar la mandarina. Posteriormente regresa a su posición inicial.

El contador permite detener la primera banda después de completar las cinco mandarinas buenas establecidas para el prototipo. Después de esto, la caja de mandarinas buenas es colocada manualmente sobre la segunda banda y un nuevo START permite activar dicha banda.

La integración entre OpenPLC, ESP32 y Arduino UNO permitió separar la lógica de automatización del control directo del servomotor y comprobar el funcionamiento del proceso mediante el prototipo físico.