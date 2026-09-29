<html>
<body>
<!--StartFragment--><div class="qMYqUG_convSearchResultHighlightRoot"><div class="" data-turn-id-container="request-6abac63d-4c64-83e9-a770-9943116d66fe-4" data-is-intersecting="true"><section class="text-token-text-primary w-full focus:outline-none has-data-writing-block:pointer-events-none [&amp;:has([data-writing-block])&gt;*]:pointer-events-auto R6Vx5W_threadScrollVars scroll-mb-[calc(var(--scroll-root-safe-area-inset-bottom,0px)+var(--thread-response-height))] scroll-mt-[calc(var(--header-height)+min(200px,max(70px,20svh)))]" dir="auto" data-turn-id="request-6abac63d-4c64-83e9-a770-9943116d66fe-4" data-turn-id-container="request-6abac63d-4c64-83e9-a770-9943116d66fe-4" data-testid="conversation-turn-18" data-turn="assistant"><div class="text-base my-auto mx-auto pb-8 [--thread-content-margin:var(--thread-content-margin-xs,calc(var(--spacing)*4))] @w-sm/main:[--thread-content-margin:var(--thread-content-margin-sm,calc(var(--spacing)*6))] @w-lg/main:[--thread-content-margin:var(--thread-content-margin-lg,calc(var(--spacing)*16))] px-(--thread-content-margin)"><div data-conversation-screenshot-content="" class="[--thread-content-max-width:40rem] @w-lg/main:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 group/turn-messages focus-visible:outline-hidden relative flex w-full min-w-0 flex-col agent-turn"><div class="flex max-w-full flex-col gap-4 [&amp;&gt;div:has([data-free-thinking-preview-answer=true])+:is(.text-message,.relative:has(&gt;.text-message))]:-mt-2 grow"><div data-message-author-role="assistant" data-message-id="11db3b27-7a6e-454d-abda-cb4e1db179d1" dir="auto" data-message-model-slug="gpt-5-6" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal outline-none keyboard-focused:focus-ring [.text-message+&amp;]:mt-1" data-turn-start-message="true" tabindex="0"><div class="flex w-full flex-col gap-1 empty:hidden"><div class="LR5Y_W_content markdown prose dark:prose-invert wrap-break-word w-full dark markdown-new-styling"><h1 data-section-id="1fg6dw6" dir="auto" data-start="396" data-end="449" class="PDq2pG_selectionAnchorContainer">Automatización del proceso de empaque de mandarinas<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<h2 data-section-id="18fguvf" dir="auto" data-start="451" data-end="465">Integrantes</h2>
<ul data-start="467" data-end="536">
<li data-section-id="171kxnh" data-start="467" data-end="500">
<strong data-start="469" data-end="500">Santiago Martinez Rodriguez</strong>
</li>
<li data-section-id="1exv1l5" data-start="501" data-end="536">
<strong data-start="503" data-end="536">Esteban David Hernandez Parra</strong>
</li>
</ul>
<hr data-start="538" data-end="541">
<h1 data-section-id="uwl5im" dir="auto" data-start="543" data-end="571">1. Descripción del proceso</h1>
<p dir="auto" data-start="573" data-end="843">El proceso planteado corresponde a la automatización de una línea de empaquetamiento de mandarinas de la empresa Fruver 1A S.A. El objetivo es automatizar principalmente la clasificación de las mandarinas y el movimiento de las cajas mediante dos bandas transportadoras.</p>
<p dir="auto" data-start="845" data-end="1181">La primera banda es utilizada para transportar las mandarinas y realizar la clasificación. Sobre esta banda se encuentran dos sensores. El primero permite identificar si la mandarina cumple con la condición establecida para ser considerada buena y el segundo detecta cuando la mandarina llega al punto donde se realiza la clasificación.</p>
<p dir="auto" data-start="1183" data-end="1355">Cuando se detecta una mandarina buena, esta condición se almacena en una variable interna para poder utilizarla posteriormente cuando la mandarina llegue al segundo sensor.</p>
<p dir="auto" data-start="1357" data-end="1533">El proceso real considera cajas de 50 mandarinas, pero para el prototipo se trabajó con 5 mandarinas buenas para poder representar la secuencia completa en una escala reducida.</p>
<p dir="auto" data-start="1535" data-end="1782">Después de completar las 5 mandarinas buenas, la primera banda se detiene. La caja de mandarinas buenas se coloca manualmente sobre la segunda banda y, al presionar nuevamente el botón de inicio, se activa esta banda para continuar con el proceso.</p>
<h3 data-section-id="1ddnjww" dir="auto" data-start="1784" data-end="1805">Secuencia general</h3>
<pre class="overflow-visible! px-0!" data-start="1807" data-end="2315"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>CONTENEDOR DE MANDARINAS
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
      ALISTAMIENTO</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="qj869o" dir="auto" data-start="2317" data-end="2351">Uso de Inteligencia Artificial</h3>
<p dir="auto" data-start="2353" data-end="2507">Para representar de forma gráfica el proceso que ya habíamos definido, se utilizó ChatGPT como apoyo para organizar los elementos en una secuencia visual.</p>
<p dir="auto" data-start="2509" data-end="2538">La instrucción utilizada fue:</p>
<pre class="overflow-visible! px-0!" data-start="2540" data-end="2872"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>con la lógica que te di del proyecto hazme un diagrama sencillo donde se
vea primero la primera banda, después el sensor de fruta, después la
clasificación y luego el segundo sensor y el servo, también muestra que
cuando se completan 5 buenas se detiene la primera banda y después con
otro start empieza la segunda banda</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="2874" data-end="2998">La representación fue revisada posteriormente para comprobar que correspondiera con la secuencia definida para el prototipo.</p>
<hr data-start="3000" data-end="3003">
<h1 data-section-id="1469oqz" dir="auto" data-start="3005" data-end="3033">2. Restricciones de diseño</h1>
<p dir="auto" data-start="3035" data-end="3289">A partir de esto, definimos las principales restricciones del prototipo. Una de las primeras fue trabajar con una maqueta y no con una línea industrial real, por lo que fue necesario representar el proceso utilizando materiales y componentes disponibles.</p>
<p dir="auto" data-start="3291" data-end="3476">Para la estructura utilizamos cartón y trabajamos con motores DC controlados mediante un puente H. El controlador principal utilizado fue un ESP32 ejecutando la lógica mediante OpenPLC.</p>
<p dir="auto" data-start="3478" data-end="3745">Otra restricción fue la cantidad de mandarinas utilizadas para representar el proceso. Aunque el proceso real trabaja con cajas de 50 mandarinas, en nuestro prototipo utilizamos 5 mandarinas buenas para poder demostrar el funcionamiento completo de la automatización.</p>
<p dir="auto" data-start="3747" data-end="3956">Para el control del servomotor utilizamos un Arduino UNO independiente. De esta forma, el ESP32 se encarga de la lógica principal del proceso y el Arduino se encarga directamente del movimiento del servomotor.</p>
<p dir="auto" data-start="3958" data-end="4176">También fue necesario mantener la lógica de clasificación separada del movimiento de las cajas, ya que la primera banda trabaja con las mandarinas y la segunda banda se activa posteriormente para transportar las cajas.</p>
<p dir="auto" data-start="4178" data-end="4338">Por último, para cada requisito definimos cómo comprobaríamos si realmente se cumplía mediante las pruebas realizadas sobre la simulación y el prototipo físico.</p>
<hr data-start="4340" data-end="4343">
<h1 data-section-id="mowfoi" dir="auto" data-start="4345" data-end="4368">3. Solución propuesta</h1>
<p dir="auto" data-start="4370" data-end="4580">La solución desarrollada utiliza un <strong data-start="4406" data-end="4427">ESP32 con OpenPLC</strong> como controlador principal del proceso. En este se ejecuta la lógica desarrollada en lenguaje LADDER y se reciben las señales de los sensores y botones.</p>
<p dir="auto" data-start="4582" data-end="4752">Las salidas del ESP32 controlan los indicadores y los motores mediante un puente H. Para el servomotor se utiliza una salida específica que envía la orden al Arduino UNO.</p>
<p dir="auto" data-start="4754" data-end="4793">La distribución general del sistema es:</p>
<pre class="overflow-visible! px-0!" data-start="4795" data-end="5665"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                    +----------------------+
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
     CLASIFICACIÓN</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="qj869o" dir="auto" data-start="5667" data-end="5701">Uso de Inteligencia Artificial</h3>
<p dir="auto" data-start="5703" data-end="5883">Para organizar visualmente la arquitectura del sistema se utilizó ChatGPT como apoyo para convertir los componentes y conexiones que ya habíamos definido en un diagrama de bloques.</p>
<p dir="auto" data-start="5885" data-end="5914">La instrucción utilizada fue:</p>
<pre class="overflow-visible! px-0!" data-start="5916" data-end="6197"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>con toda la información que te di del proyecto ayúdame a hacer un
diagrama de la arquitectura del sistema, quiero que aparezcan las
entradas, el ESP32 con OpenPLC y LADDER, los motores, el puente H,
el Arduino UNO y el servomotor, mostrando cómo se conectan entre ellos</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="6199" data-end="6325">El diagrama se revisó para comprobar que los elementos mostrados correspondieran con los componentes utilizados en el montaje.</p>
<hr data-start="6327" data-end="6330">
<h1 data-section-id="1jm93bv" dir="auto" data-start="6332" data-end="6361">4. Arquitectura del sistema</h1>
<p dir="auto" data-start="6363" data-end="6486">La arquitectura está dividida en cuatro partes principales: entradas, controlador, actuadores y mecanismo de clasificación.</p>
<pre class="overflow-visible! px-0!" data-start="6488" data-end="7623"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>+------------------------------------------------------+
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
                                        SERVOMOTOR</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="qj869o" dir="auto" data-start="7625" data-end="7659">Uso de Inteligencia Artificial</h3>
<p dir="auto" data-start="7661" data-end="7847">Para este diagrama se utilizó ChatGPT para organizar los elementos de la arquitectura que ya habían sido definidos y mostrar la relación entre las entradas, el controlador y las salidas.</p>
<p dir="auto" data-start="7849" data-end="7878">La instrucción utilizada fue:</p>
<pre class="overflow-visible! px-0!" data-start="7880" data-end="8138"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>hazme un diagrama de bloques sencillo de este proyecto donde se vea
primero las entradas de los sensores y botones, después el ESP32 con
OpenPLC y LADDER, y desde ahí los motores y la salida del servo que va
al Arduino UNO y después al servomotor</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="8140" data-end="8259">La representación fue comparada con el montaje físico para comprobar que la distribución correspondiera con el sistema.</p>
<hr data-start="8261" data-end="8264">
<h1 data-section-id="1sieyw" dir="auto" data-start="8266" data-end="8280">5. Variables</h1>
<p dir="auto" data-start="8282" data-end="8370">Las variables fueron definidas de acuerdo con la función que cumplen dentro del proceso.</p>
<div dir="auto" class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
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
</div></div>
<h3 data-section-id="qj869o" dir="auto" data-start="22977" data-end="23011">Uso de Inteligencia Artificial</h3>
<p dir="auto" data-start="23013" data-end="23152">Para organizar las pruebas del sistema se utilizó ChatGPT como apoyo para convertir la secuencia de funcionamiento en una tabla de pruebas.</p>
<p dir="auto" data-start="23154" data-end="23183">La instrucción utilizada fue:</p>
<pre class="overflow-visible! px-0!" data-start="23185" data-end="23397"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>hazme una tabla de pruebas para este proyecto donde se pruebe start,
stop, los dos sensores, el servo, el contador de 5 mandarinas buenas,
la parada de la primera banda y el inicio de la segunda banda</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="23399" data-end="23536">Las pruebas fueron realizadas posteriormente sobre el sistema y los resultados fueron determinados a partir del comportamiento observado.</p>
<hr data-start="23538" data-end="23541">
<h1 data-section-id="165rsxe" dir="auto" data-start="23543" data-end="23571">12. Roles y contribuciones</h1>
<h2 data-section-id="xww8a8" dir="auto" data-start="23573" data-end="23603">Santiago Martinez Rodriguez</h2>
<ul data-start="23605" data-end="23911">
<li data-section-id="3aex0m" data-start="23605" data-end="23639">
Diseño de la lógica del proceso.
</li>
<li data-section-id="lfrzuj" data-start="23640" data-end="23686">
Definición de la secuencia de clasificación.
</li>
<li data-section-id="azo9fn" data-start="23687" data-end="23758">
Definición de las condiciones para identificar las mandarinas buenas.
</li>
<li data-section-id="7i316n" data-start="23759" data-end="23794">
Diseño de la lógica del contador.
</li>
<li data-section-id="px0kyz" data-start="23795" data-end="23843">
Diseño de la interacción entre las dos bandas.
</li>
<li data-section-id="qe30m5" data-start="23844" data-end="23881">
Participación en el montaje físico.
</li>
<li data-section-id="yhalqi" data-start="23882" data-end="23911">
Pruebas del funcionamiento.
</li>
</ul>
<h2 data-section-id="3utdpg" dir="auto" data-start="23913" data-end="23945">Esteban David Hernandez Parra</h2>
<ul data-start="23947" data-end="24240">
<li data-section-id="1nf4095" data-start="23947" data-end="23976">
Configuración de variables.
</li>
<li data-section-id="cjjts" data-start="23977" data-end="24018">
Implementación de la lógica en OpenPLC.
</li>
<li data-section-id="1nic7n8" data-start="24019" data-end="24067">
Configuración de entradas y salidas del ESP32.
</li>
<li data-section-id="18odrez" data-start="24068" data-end="24133">
Implementación del control del servomotor mediante Arduino UNO.
</li>
<li data-section-id="nh0a6z" data-start="24134" data-end="24175">
Desarrollo de la documentación técnica.
</li>
<li data-section-id="1teg3q5" data-start="24176" data-end="24198">
Pruebas del sistema.
</li>
<li data-section-id="1lujj8e" data-start="24199" data-end="24240">
Implementación y documentación del HMI.
</li>
</ul>
<hr data-start="24242" data-end="24245">
<h1 data-section-id="tyijg0" dir="auto" data-start="24247" data-end="24283">13. Uso de Inteligencia Artificial</h1>
<p dir="auto" data-start="24285" data-end="24478">Durante el desarrollo se utilizó <strong data-start="24318" data-end="24329">ChatGPT</strong> como apoyo principalmente para comprender conceptos técnicos, solucionar dudas puntuales y explorar alternativas para el funcionamiento del montaje.</p>
<p dir="auto" data-start="24480" data-end="24631">Las consultas se realizaron de manera directa y estuvieron relacionadas principalmente con Arduino, ESP32, OpenPLC, LADDER y el control del servomotor.</p>
<h2 data-section-id="ptsp37" dir="auto" data-start="24633" data-end="24654">Consultas técnicas</h2>
<pre class="overflow-visible! px-0!" data-start="24656" data-end="24787"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>dame el código para hacer la prueba de funcionamiento de un servo motor
en arduino uno y dime los pines para conectarlo</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<pre class="overflow-visible! px-0!" data-start="24789" data-end="24834"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>como conecto el arduiono al esp32</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<pre class="overflow-visible! px-0!" data-start="24836" data-end="24931"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>openPLC dime como lo configuro para que funcione el servomotor con un
modulo o algo</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<pre class="overflow-visible! px-0!" data-start="24933" data-end="25037"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>y si no tengo directamene el modulo que puedo utilizar tengo un arduino
Uno aparte del esp32</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<pre class="overflow-visible! px-0!" data-start="25039" data-end="25208"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>si detecta las mandarinas pero no activa nunca el servomotor como
funciona directamente como debe verse el grafico el ladder del
servomotor para que funcione</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="25210" data-end="25465">También se realizaron consultas para comprender cómo conservar la clasificación de una mandarina desde el primer sensor hasta el segundo sensor, cómo utilizar un contador para las cinco mandarinas buenas y cómo realizar la transición entre las dos bandas.</p>
<h2 data-section-id="p72y6f" dir="auto" data-start="25467" data-end="25501">Uso de IA para representaciones</h2>
<p dir="auto" data-start="25503" data-end="25665">Además de las consultas técnicas, se utilizó ChatGPT para transformar información que ya había sido definida por el equipo en representaciones gráficas sencillas.</p>
<p dir="auto" data-start="25667" data-end="25699">Estas representaciones incluyen:</p>
<ul data-start="25701" data-end="25974">
<li data-section-id="1uawjwk" data-start="25701" data-end="25740">
Diagrama de la secuencia del proceso.
</li>
<li data-section-id="28kq5" data-start="25741" data-end="25768">
Diagrama de arquitectura.
</li>
<li data-section-id="1gdruta" data-start="25769" data-end="25809">
Diagrama de bloques de las conexiones.
</li>
<li data-section-id="dij48u" data-start="25810" data-end="25832">
Diagrama secuencial.
</li>
<li data-section-id="1thvbvt" data-start="25833" data-end="25870">
Representación de la lógica LADDER.
</li>
<li data-section-id="s5g6xp" data-start="25871" data-end="25915">
Representación del control del servomotor.
</li>
<li data-section-id="18wckng" data-start="25916" data-end="25943">
Distribución del montaje.
</li>
<li data-section-id="1br02x7" data-start="25944" data-end="25974">
Organización de las pruebas.
</li>
</ul>
<p dir="auto" data-start="25976" data-end="26153">En estos casos la IA se utilizó como apoyo para organizar visualmente las ideas y no para definir los componentes del montaje ni reemplazar las pruebas realizadas por el equipo.</p>
<h2 data-section-id="1edow1i" dir="auto" data-start="26155" data-end="26180">Uso de IA para la Wiki</h2>
<p dir="auto" data-start="26182" data-end="26332">También se utilizó ChatGPT para convertir la estructura de contenido que ya se había construido para la Wiki en un formato compatible con GitHub Wiki.</p>
<p dir="auto" data-start="26334" data-end="26554">La información técnica de la Wiki fue definida a partir del trabajo realizado por el equipo, incluyendo el montaje físico, las variables, la lógica de OpenPLC, el código utilizado en Arduino UNO y las pruebas realizadas.</p>
<h2 data-section-id="we28hj" dir="auto" data-start="26556" data-end="26571">Verificación</h2>
<p dir="auto" data-start="26573" data-end="26768">Las respuestas relacionadas con el funcionamiento técnico fueron contrastadas con el comportamiento observado en el montaje físico y con las pruebas realizadas sobre OpenPLC, ESP32 y Arduino UNO.</p>
<p dir="auto" data-start="26770" data-end="26982">La IA fue utilizada como herramienta de aprendizaje, exploración de alternativas y apoyo para organizar representaciones, mientras que la implementación y validación del prototipo fueron realizadas por el equipo.</p>
<hr data-start="26984" data-end="26987">
<h1 data-section-id="9vsks8" dir="auto" data-start="26989" data-end="27007">14. Conclusiones</h1>
<p dir="auto" data-start="27009" data-end="27225">El desarrollo del prototipo permitió representar el proceso de clasificación y empaque de mandarinas mediante una solución automatizada utilizando sensores, actuadores, motores DC, un ESP32, OpenPLC y un Arduino UNO.</p>
<p dir="auto" data-start="27227" data-end="27466">La primera banda permite realizar la detección y clasificación de las mandarinas. La información obtenida en el primer sensor se conserva mediante <code data-start="27374" data-end="27383">M_BUENA</code> para posteriormente tomar la decisión cuando la mandarina llega al segundo sensor.</p>
<p dir="auto" data-start="27468" data-end="27671">Cuando la mandarina es buena y llega al punto de clasificación, se activa el servomotor y este realiza el movimiento hasta <strong data-start="27591" data-end="27598">40°</strong> para desviar la mandarina. Posteriormente regresa a su posición inicial.</p>
<p dir="auto" data-start="27673" data-end="27939">El contador permite detener la primera banda después de completar las cinco mandarinas buenas establecidas para el prototipo. Después de esto, la caja de mandarinas buenas es colocada manualmente sobre la segunda banda y un nuevo <code data-start="27903" data-end="27910">START</code> permite activar dicha banda.</p>
<p dir="auto" data-start="27941" data-end="28142" data-is-last-node="" data-is-only-node="">La integración entre OpenPLC, ESP32 y Arduino UNO permitió separar la lógica de automatización del control directo del servomotor y comprobar el funcionamiento del proceso mediante el prototipo físico.</p></div></div></div></div><div class="z-0 flex min-h-[46px] justify-start"></div><div class="mt-3 w-full empty:hidden has-[&gt;_:empty]:hidden"><div class="text-center"></div></div></div><div data-conversation-screenshot-content="" class="[--thread-content-max-width:40rem] @w-lg/main:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1"><div></div></div></div></section></div></div><div aria-hidden="true" class="pointer-events-none -mt-px h-px translate-y-(--scroll-root-safe-area-inset-bottom)"></div><!--EndFragment-->
</body>
</html>