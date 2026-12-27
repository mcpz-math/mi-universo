# Bitácora de avance — Mi Universo

## 2026-09-12 (primera versión del mapa)
- Se creó el repositorio `mcpz-math/mi-universo` y se activó GitHub Pages.
- Se armó la primera versión del mapa mental (`index.html`): el sol central
  "Carmen" conectado a 5 planetas, uno por cada interés inicial: Matemáticas,
  Música, Lectura, Salud y Zhineng Qigong.
- Se creó una página propia para cada interés (`matematicas.html`,
  `musica.html`, `lectura.html`, `salud.html`, `zhineng-qigong.html`), todas
  con la etiqueta "Próximamente" hasta que Carmen comparta contenido para
  llenarlas.
- Se definió el estilo visual "Universo" en `assets/style.css`: cielo
  nocturno, estrellas de fondo, y un color propio para cada planeta.

## 2026-09-12 (primera rama dentro de un interés: Diabetes en Salud)
- En `salud.html` se agregó un pequeño diagrama de rama que conecta el planeta
  "Salud" con un primer subtema: "Diabetes".
- Se creó su página propia `diabetes.html` (con la etiqueta "Próximamente"),
  enlazada de regreso a `salud.html`.
- Este patrón (rama dentro de la página de un interés, con su propia página)
  queda listo para repetirse cuando se agreguen más subtemas, en Salud o en
  cualquier otro interés.

## 2026-09-12 (subramas de Diabetes)
- En `diabetes.html` se agregó un diagrama con 4 subramas: Rangos y síntomas,
  Remisión de la diabetes, Cuidados y Medicamentos.
- Se creó una página propia para cada una (`rangos-sintomas.html`,
  `remision.html`, `cuidados.html`, `medicamentos.html`), todas con la
  etiqueta "Próximamente" y su enlace de regreso a Diabetes.

## 2026-09-12 (sexto planeta: Nutrición)
- Se agregó "Nutrición" como un nuevo planeta que sale directo de Carmen en
  `index.html`. Con 6 planetas el mapa se reacomodó a un hexágono parejo (antes
  eran 5 repartidos en pentágono) para que quede bien distribuido.
- Se creó su página propia `nutricion.html` con la etiqueta "Próximamente".

## 2026-09-12 (se quitó el planeta Música)
- Se eliminó el planeta "Música" del mapa (línea, planeta y `musica.html`).
- El mapa volvió a acomodarse en pentágono con los 5 planetas restantes:
  Matemáticas, Lectura, Nutrición, Salud y Zhineng Qigong.

## 2026-09-12 (toque "red neuronal")
- Carmen preguntó si convenía ver la página como una red neuronal (muchos
  nodos conectados entre sí, sin orden claro) — se le explicó que eso no
  conviene para este proyecto porque pierde la claridad jerárquica del mapa
  mental, pero que sí se podía dar ese "look" sin perder el orden.
- Se le dio un toque de red neuronal al estilo visual en `assets/style.css`:
  las líneas ahora tienen un pulso animado (como una señal viajando) y los
  planetas (y el sol "Carmen") tienen un brillo dorado alrededor, que se
  intensifica al pasar el mouse. La estructura de mapa mental (árbol con
  centro y ramas) se mantiene igual.

## 2026-09-12 (quitar el círculo que unía todos los planetas)
- Carmen notó que un círculo punteado de fondo pasaba por todos los planetas
  y daba la impresión de que estaban conectados entre sí, cuando solo están
  conectados al centro. Se quitó ese círculo de `index.html` y `diabetes.html`.
- Se anotó en CLAUDE.md que Carmen es quien decide qué nodos se conectan
  entre sí — no se deben agregar líneas, círculos u otros elementos que
  sugieran una conexión que ella no haya pedido.

## 2026-09-12 (el árbol completo de Salud en una sola imagen)
- Carmen pidió ver, en la imagen de Salud, todo lo que ya se había armado
  para ese interés. Se rehízo el diagrama de `salud.html` como un árbol de
  tres niveles en una sola imagen: Salud → Diabetes → sus 4 subtemas (Rangos
  y síntomas, Remisión, Cuidados, Medicamentos).
- Se agregó la clase `.tree-figure` en `assets/style.css` para este tipo de
  diagrama más ancho.
- De paso se corrigió un error: la regla de color de las etiquetas de texto
  (`.node-label-out`) solo aplicaba dentro de un planeta del mapa principal,
  así que en los diagramas de rama ("Salud", "Diabetes", etc.) el texto no
  tomaba el color correcto. Ahora aplica en todos los diagramas por igual.

## 2026-09-12 (primera imagen en Nutrición)
- Carmen subió una imagen (la pirámide de la dieta mediterránea) directamente
  a GitHub. Se guardó en `materiales/piramide-mediterranea.png` y se agregó
  a `nutricion.html` dentro de un marco a juego con el estilo del sitio.
- Se agregó la clase `.topic-image` en `assets/style.css` para mostrar
  imágenes dentro de la página de un interés.

## 2026-09-12 (arreglo real de las etiquetas de texto)
- El arreglo anterior a `.node-label-out` (para que se vieran los nombres en
  Salud y Diabetes) sin querer rompió las etiquetas del mapa principal: ahí
  compite con otra regla más específica que las pintaba oscuras. Se corrigió
  para que `.node-label-out` siempre gane y las etiquetas se vean en todas
  las páginas por igual.

## 2026-09-12 (título "Dieta Mediterránea")
- Se agregó el título "Dieta Mediterránea" justo antes de la imagen de la
  pirámide en `nutricion.html`.

## 2026-09-12 (lista de grasas antes de la pirámide)
- Se agregó, antes de la pirámide, una lista con las grasas de la dieta
  mediterránea: aceite de oliva, frutos secos y pescados.
- Se agregó estilo para listas dentro de la página de un interés en
  `assets/style.css`.
- Se agregó también la frase "Los cereales y los vegetales son la base de
  los platillos."
- Y la frase "Las carnes y similares son ahora la guarnición."
- Y la frase "Se añaden factores socioculturales y actividad física."
- Y la frase "Tomar de 1.5 a 2 litros de agua."

## 2026-09-13 (primer subtema de Nutrición: Minicurso para contar carbohidratos)
- Carmen compartió una fotografía de sus apuntes de un minicurso sobre cómo contar
  carbohidratos, y pidió que fuera un subtema de Nutrición (mismo patrón que
  Salud → Diabetes), en vez de una sección dentro de `nutricion.html`.
- Se agregó en `nutricion.html` un diagrama de rama (`.branch-figure`) que conecta
  "Nutrición" con su primer subtema, "Minicurso para contar carbohidratos", con un color
  propio (`--c-nutricion-branch` en `assets/style.css`).
- Se creó la página propia `carbohidratos.html` (enlazada de regreso a Nutrición) con el
  contenido del minicurso: qué es un carbohidrato y en qué alimentos se encuentra,
  macronutrientes y micronutrientes, y cómo medir porciones (taza medidora de 240 ml,
  media taza ≈ una porción, 15 g ≈ una porción para alimentos formados como una
  tortilla).

## 2026-09-13 (Dieta Mediterránea también como subtema)
- Carmen pidió que, al entrar a Nutrición, se vieran dos ramas: "Dieta Mediterránea" y
  "Minicurso para contar carbohidratos", cada una con su propio contenido en su página.
- Se sacó el contenido de la Dieta Mediterránea (que antes vivía directo en
  `nutricion.html`) a su propia página `dieta-mediterranea.html`, con el mismo patrón que
  `carbohidratos.html`.
- `nutricion.html` ahora solo muestra el diagrama de rama con los dos subtemas de
  Nutrición (Dieta Mediterránea y Minicurso para contar carbohidratos), igual que
  `salud.html` muestra sus subtemas.

## 2026-09-13 (ajustes al Minicurso para contar carbohidratos)
- "Macronutrientes" y "Micronutrientes" eran subtítulos dentro del texto; se cambiaron de
  párrafo normal a encabezado (`<h2>`) en `carbohidratos.html` para que se vean
  diferenciados en tamaño y en negritas.
- Se agregó al final la nota sobre las frutas: una pieza de fruta equivale a una porción
  (solo cuando no se pide medir con taza), y debe verse del tamaño del puño de la mano.

## 2026-09-20 (más contenido en el Minicurso para contar carbohidratos)
- Se agregó el título "Recomendaciones para el conteo de carbohidratos" en
  `carbohidratos.html`, justo antes de los párrafos sobre la taza medidora y las
  porciones (para separar esa parte del resto del contenido).
- Carmen pidió buscar en la red qué son los micronutrientes y agregar un resumen
  breve. Se agregó, debajo del título "Micronutrientes", un párrafo explicando que
  son las vitaminas y minerales que el cuerpo necesita en pequeñas cantidades pero
  son esenciales, y que deben obtenerse de la alimentación porque el cuerpo no los
  produce por sí solo.
- Carmen compartió, en 4 fotos, la "Tabla de raciones de hidratos de carbono" de la
  Dra. Zuraima Corona (especialista en diabetes). Se guardaron las 4 páginas en
  `materiales/` (`tabla-raciones-hidratos-carbono.png`, `-2.png`, `-3.png`, `-4.png`)
  y se agregaron a `carbohidratos.html`, al final, después del párrafo sobre la
  fruta y el puño de la mano.
- Se convirtieron en lista las notas que estaban debajo de "Recomendaciones para el
  conteo de carbohidratos" en `carbohidratos.html` (antes eran párrafos sueltos).
- Se agregó a esa misma lista la nota "Podemos preguntar a Google cuántos gramos de
  carbohidratos hay en la porción que vamos a comer."
- Se agregó, en la lista de dónde se encuentran los carbohidratos, la nota "Los
  vegetales son los alimentos que menos carbohidratos tienen", justo antes de
  "Entre otros...".
- Carmen pidió quitar las imágenes de la tabla de raciones de hidratos de carbono; se
  quitaron de `carbohidratos.html` y se borraron los 4 archivos de `materiales/`.
- Se simplificó la frase sobre dónde están los carbohidratos: "Están en todas las
  frutas, cereales, granos, tubérculos, leche y yogurt."
- Se agregó la sección "Lectura de etiquetas" con 3 notas en lista: observar la
  porción de la etiqueta, que toda la información corresponde a esa porción, y no
  olvidar que el conteo es por porción.
- Se agregó la sección "Índice glucémico" con 3 notas en lista: qué es el índice
  glucémico (capacidad de un alimento para elevar la glucosa en la sangre), que el
  mismo número de carbohidratos en diferentes alimentos no da el mismo índice
  glucémico, y que los alimentos con fibra suben la glucosa más lento (índice
  glucémico más bajo).

## 2026-09-20 (primeras 9 sesiones de Zhineng Qigong)
- Carmen pidió crear nodos llamados "sesiones" dentro de Zhineng Qigong, para irlos
  agregando poco a poco. Se armaron los primeros 9: Preparación, Qué es el Zhineng
  Qigong, Principios fundamentales, Zu Chang Fa, Método para levantar y verter el Qi,
  Método de las sentadillas de pared, Du Quian Fa, La Qi y Conclusión.
- En `zhineng-qigong.html` se agregó un diagrama de árbol con Zhineng Qigong al centro
  y las 9 sesiones en una columna a la derecha, cada una con su línea de conexión
  (mismo patrón que Salud → Diabetes, pero con 9 ramas en vez de 4).
- Se creó una página propia para cada sesión (`preparacion.html`,
  `que-es-zhineng-qigong.html`, `principios-fundamentales.html`, `zu-chang-fa.html`,
  `levantar-verter-qi.html`, `sentadillas-pared.html`, `du-quian-fa.html`, `la-qi.html`,
  `conclusion.html`), todas con la etiqueta "Próximamente" y su enlace de regreso a
  Zhineng Qigong.
- Se agregó el color `--c-qigong-branch` en `assets/style.css` para estas 9 ramas.

## 2026-09-20 (primer contenido de Zhineng Qigong: Preparación)
- Carmen compartió 6 fotos de sus apuntes a mano del curso de Zhineng Qigong
  (módulo "Bienvenida e introducción", 1/11).
- Se llenó `preparacion.html` con todo el contenido de esas fotos, organizado en
  secciones: la lista de indicaciones de Preparación, sobre la instrucción que se
  va a recibir, aprender a acomodar el cuerpo, cuerpo/postura/emociones, cómo
  sentarnos en una silla, el Ming Men, los tres aspectos de la instrucción (Xing
  Chuan, Kou Chuan, Xin Chuan), sobre sanar y recibir la instrucción, cómo recibir
  adecuadamente la instrucción, no comparar/no interpretar, sensaciones y
  reacciones, atención en nosotros mismos y el Qi, y bibliografía.
- Se quitó la etiqueta "Próximamente" de `preparacion.html` ya que ahora tiene
  contenido.
- Quedaron pendientes dos frases que se cortaban en el borde de las fotos, y el
  inicio de un tema nuevo ("Testimonio 2/11") del que solo se veía el título sin
  notas — para completar cuando Carmen tenga esa información.

## 2026-10-03 (primer contenido de "Qué es el Zhineng Qigong")
- Se agregó en `que-es-zhineng-qigong.html` la frase: "El Zhineng Qigong es una
  ciencia avalada por el Buró Nacional de Ciencias, el gobierno chino y el
  Ministerio de Salud Pública."
- Se quitó la etiqueta "Próximamente" de esa página, ya que ahora tiene contenido.
- Se agregó el párrafo: "Es una ciencia milenaria y es una práctica que nos enseña
  a manejar el Qi. Todos sus movimientos tienen por objetivo ayudar a que el Qi se
  mueva de manera más eficiente en nuestro cuerpo."
- Se agregó el párrafo: "El entrenamiento está diseñado para mejorar la salud
  física, mental y emocional, pues todo lo que hacemos desequilibra el Qi. La única
  práctica correcta para equilibrar el Qi es el Qigong."
- Carmen pidió poner lo escrito como lista: los tres párrafos de
  `que-es-zhineng-qigong.html` se convirtieron en una lista con viñetas.
- Carmen compartió una foto de sus apuntes (dos columnas). Se agregó a la lista la
  nota "Todos los deportes desequilibran nuestro Qi." y una sección nueva,
  "Zhi 智 (Sabiduría)", con sus notas en lista: sabiduría ≠ inteligencia, la
  sabiduría se despierta (no se aprende), la sabiduría del cuerpo, las emociones y
  la mente, el cuerpo como mecanismo de frecuencias, y por qué los medicamentos
  tienen efectos secundarios. Las frases que Carmen resaltó en verde en sus
  apuntes se pusieron en negritas.
- Carmen compartió otra foto de sus apuntes. Se agregaron 4 notas más a la sección
  "Zhi 智 (Sabiduría)" (el cultivo del silencio, desde la paz todo puede florecer, y
  Zhi como despertar de la sabiduría) y tres secciones nuevas, una por cada parte
  del nombre: "Neng 能 (Talento)", "Qi 气" (qué es el Qi, por qué practicamos, los
  dos aspectos del Qi) y "Gong 功" (trabajo y esfuerzo realizado con el corazón).
  Lo resaltado en verde va en negritas.
- Carmen compartió una tercera foto. Se agregaron dos secciones más: "Qi Gong"
  (trabajar con nuestro Qi; cómo las posturas, los movimientos, los sonidos y la
  mente influyen en el Qi; buscar respuestas en el silencio) y "Zhi Neng Qi Gong"
  ("Trabajar con nuestro Qi para despertar nuestra sabiduría").
- Carmen compartió la foto de sus apuntes del módulo "Antecedentes históricos y
  anatomía sutil" (4/11) y eligió que fueran en esta misma página (no como sesión
  nueva). Se agregaron dos secciones: "Antecedentes históricos y anatomía sutil" y
  "Diferencias con otras formas de Qi Gong".
- Carmen compartió otra foto. Se agregaron 6 notas más a "Diferencias con otras
  formas de Qi Gong" (seguridad, profundidad, Pang Ming como creador, impacto
  económico, sinergia, no requiere diagnóstico) y tres secciones nuevas:
  "Anatomía del Qi" (los dos sistemas, interno y externo), "Sistema interno de Qi"
  (canales o meridianos) y "Dan Tian" (qué son, sus funciones, y el primero de los
  tres: el Dan Tian bajo). Los otros dos Dan Tian quedan pendientes para la
  siguiente foto.
- Carmen compartió otra foto. Se completaron los tres Dan Tian (medio y alto), se
  agregaron 4 notas más a "Dan Tian" (el ser humano: cuerpo, emociones y mente;
  arraigarnos hacia abajo; el Qi tiende a subir; verterlo en el Dan Tian bajo) y una
  sección nueva, "Sistema externo" (el campo, la entrada y salida del Qi, la
  sustitución celular).
- Con la siguiente foto se completó la frase "Todo cuerpo tiene un campo…", se
  agregaron las notas sobre renovar el Qi en el campo de un órgano, y una sección
  nueva, "Los puntos" (Bai Hui, Yin Tang, Yu Zhen, Shen Zhu, Qi Hu, Da Bao, Du Qi,
  Ming Men, Hui Yin y Zhong Kui).
- Pendientes: confirmar con Carmen si el Dan Tian alto se relaciona con el aspecto
  "emocional" (como se leyó en sus apuntes) o con otro aspecto; y la frase "Cuando
  nos digan Dan Tian vamos a pensar en un lugar…", que se corta al final de la foto.
- Carmen compartió la lámina "Los Puntos" (con sus notas a mano). Se recortó la
  orilla de la foto, se guardó en `materiales/los-puntos.png` y se agregó debajo de
  la lista de "Los puntos", con el crédito del ilustrador.
- Carmen pidió que la lámina "Los Puntos" no pareciera fotografía. Se enderezó la
  hoja, se quitaron las sombras y el fondo gris, se blanqueó el papel y se
  oscureció un poco la letra a mano, para que se vea como una hoja escaneada.
- Carmen pidió cambiar las notas a mano de la lámina "Los Puntos" por letra de
  computadora. Se borraron sus notas escritas a mano y se volvieron a escribir con
  la tipografía Karla (la del sitio), en el mismo lugar: los nombres de los puntos,
  los tres Dan Tian con lo que alimenta cada uno, y "Dirección en la que tenemos que
  pensar".
- Se cambió el Dan Tian alto de "aspecto emocional" a "aspecto mental" (Carmen lo
  confirmó; la lámina dice que alimenta al cerebro y al sistema nervioso).

## 2026-10-03 (el nombre se escribe "ZhiNeng Qigong")
- Carmen pidió que el nombre se escriba siempre "ZhiNeng Qigong". Se cambió en todo
  el sitio (mapa principal, página de ZhiNeng Qigong, las 9 sesiones, y los títulos
  de las pestañas), y "Qi Gong" suelto se cambió a "Qigong". Se anotó la regla en
  CLAUDE.md para que se respete siempre. (Las entradas anteriores de esta bitácora
  se dejaron como estaban.)

## 2026-10-03 (lámina propia de Los puntos)
- Carmen preguntó si existía en internet una lámina como la del curso. Se buscó: hay
  explicaciones en texto y mapas generales de acupuntura, pero ninguna lámina libre
  igual. Carmen pidió hacer una lámina propia.
- Se dibujó una lámina nueva en `que-es-zhineng-qigong.html`, con el estilo
  "Universo": dos siluetas (de espalda y de frente) con los 10 puntos marcados en
  dorado y los tres Dan Tian como brillos, cada uno con lo que alimenta. Va justo
  antes de la lámina del curso, que por ahora se dejó también. Sus estilos están en
  `assets/style.css` (clase `.puntos-figure`).
- Carmen decidió dejar las dos láminas en la página: la propia y la del curso.

## 2026-10-14 (Cuidados: cómo medir la glucosa)
- Carmen compartió cómo medir la glucosa y se agregó a `cuidados.html` (dentro de
  Diabetes): las tres mediciones (basal, a la hora de comer y a las dos horas) y
  qué esperar en cada una. Se quitó la etiqueta "Próximamente" de esa página.
- Se agregó en `cuidados.html` una sección nueva: de dónde viene la energía que
  necesita el cuerpo (oxígeno, vitaminas, minerales, proteínas, grasas y
  carbohidratos).
- Se agregó en `cuidados.html` el subtítulo "Salud metabólica", al final de la
  página, con lo que significa: buenos niveles de azúcar, triglicéridos y presión
  arterial, no tomar medicamento, no tener el abdomen globoso, tener energía, buen
  peso y buena tonificación muscular.
- Carmen pidió que los cambios se publiquen siempre, sin preguntar, a menos que
  ella diga lo contrario. Se anotó en CLAUDE.md.

## 2026-10-14 (tres nodos nuevos en Nutrición)
- En el mapa de Nutrición se agregaron tres nodos nuevos: Carbohidratos
  (`carbohidratos-nutriente.html`), Proteínas (`proteinas.html`) y Grasas
  saludables (`grasas-saludables.html`). Cada uno tiene su página con la etiqueta
  "Próximamente". El "Minicurso para contar carbohidratos" sigue igual.
- Carmen pidió mover el "Minicurso para contar carbohidratos" a la página de
  Carbohidratos. Ahora todo el minicurso está dentro de `carbohidratos-nutriente.html`
  (con el subtítulo "Minicurso para contar carbohidratos") y esa página ya no dice
  "Próximamente". En el mapa de Nutrición se quitó el nodo del minicurso (quedan 4
  ramas). La página vieja `carbohidratos.html` ahora solo redirige a la nueva.

## 2026-10-14 (cerebro digital en Obsidian)
- Carmen quiere tener lo que escribe aquí también en Obsidian, como un cerebro
  digital. Se creó la carpeta `cerebro/`: una bóveda de Obsidian con 24 notas, una por
  cada página del sitio, con el mismo contenido. Cada nota enlaza a la página de la
  que depende y a sus ramas, así que el grafo de Obsidian se ve como el mapa. Las
  imágenes están en `cerebro/adjuntos/`.
- Las notas se generan con `herramientas/crear_cerebro.py` y se actualizan cada vez
  que cambia el sitio. Ambas carpetas quedan fuera de la página publicada
  (`_config.yml`).
- Para que Obsidian se actualice solo en la computadora de Carmen (Windows), se va a
  usar el complemento Obsidian Git, que sólo descarga los cambios. Se agregó
  `.gitignore` para que la configuración propia de Obsidian (`cerebro/.obsidian/`)
  no se suba al repositorio.
- Carmen ya tiene la bóveda en su computadora (Windows): se descargó el proyecto con
  `git clone` en `C:\Users\Carmen Pérez\mi-universo`, abrió la carpeta `cerebro` en
  Obsidian e instaló el complemento Git, configurado para sólo traer cambios
  (Auto pull interval = 10 min, Pull on startup encendido, Auto commit-and-sync = 0).
- Acordamos que Carmen sigue mandando su contenido por el chat; Obsidian es para
  leer y ver el mapa (no escribir ahí, porque las notas se vuelven a generar).

## 2026-12-27 (Remisión de la diabetes)
- Carmen compartió qué es la remisión, con qué herramientas se consigue (alimentación,
  manejo del estrés, ejercicio y buena calidad del sueño) y cómo se mantiene. Se agregó
  a `remision.html` y se quitó la etiqueta "Próximamente" de esa página.
- Se actualizó la nota "Remisión de la diabetes" del cerebro. Se escribió a mano con el
  mismo formato, porque en esta computadora no están Python ni pandoc para correr
  `herramientas/crear_cerebro.py`.
- Carmen pidió agregar cómo se sabe que hay remisión: hemoglobina glucosilada por debajo
  de 6.5 % al menos tres meses después de dejar los medicamentos. Se agregó a la página y
  a la nota del cerebro.

## 2026-12-27 (conexión entre Remisión de la diabetes y Nutrición)
- Carmen pidió conectar Remisión de la diabetes con Nutrición. La línea se ve en los
  mapas de `salud.html`, `nutricion.html` y `remision.html`, y cada planeta abre la otra
  página.
- En el cerebro, las dos notas se enlazan en una sección "Conexiones". Se agregó esa
  sección a `herramientas/crear_cerebro.py` (enlaces con la clase `conexion`); falta
  probarlo, porque en esta computadora no hay Python.

## 2026-12-27 (Guía de reemplazos en Nutrición)
- Carmen pidió un planeta "Guía de reemplazos" en Nutrición. Abre en otra pestaña su
  archivo de Google Drive (el archivo no se copió al repositorio; quién puede verlo se
  decide en Drive). En el cerebro, la nota Nutrición tiene el mismo enlace.

## 2026-12-27 (Alimentos poderosos en Nutrición)
- Carmen pidió agregar "Alimentos poderosos" en Nutrición. Se creó
  `alimentos-poderosos.html` con un resumen propio y el crédito a la guía de Be Welly
  (el PDF es material con derechos, así que no se copió completo ni se subió al
  repositorio), y su planeta en el mapa. El cerebro tiene la nota nueva.

## 2026-12-27 (Diabetes unida con Nutrición)
- Carmen pidió unir Diabetes con Nutrición. La línea está en los mapas de
  `diabetes.html`, `salud.html` y `nutricion.html`, y en "Conexiones" de las dos notas
  del cerebro. La conexión entre Remisión y Nutrición se conserva.

## 2026-12-27 (Rangos y síntomas)
- Carmen pidió buscar en internet los rangos de glucosa y los síntomas. Se consultaron
  los CDC, la Asociación Americana de la Diabetes y Mayo Clinic; ella revisó el borrador
  y pidió publicarlo. Está en `rangos-sintomas.html`, con una tabla, las fuentes al
  final y sin la etiqueta "Próximamente". Se actualizó la nota del cerebro.
- Se agregó en Rangos y síntomas un aviso general: con algunos medicamentos (como
  dapagliflozina y empagliflozina) puede haber cetoacidosis con glucosa normal.

## 2026-12-27 (Medición de glucosa)
- Carmen pidió un planeta "Medición de glucosa" en Rangos y síntomas. Se agregó el mapa
  al inicio de `rangos-sintomas.html` y la página `medicion-glucosa.html`, con la
  etiqueta "Próximamente" y un enlace a Cuidados, donde ya está cómo medir la glucosa.
- Carmen compartió los pasos para medir la glucosa y las tres mediciones del primer mes.
  Se agregaron a `medicion-glucosa.html` y se quitaron la etiqueta "Próximamente" y el
  enlace a Cuidados, porque ahí la segunda medición es distinta (después de comer).
- Carmen agregó que la segunda y la tercera medición se hacen en la comida más importante.
- Carmen explicó para qué se mide: ver cómo responde el cuerpo a la glucosa al comer
  (resistencia a la insulina), comparando antes de comer y dos horas después.

## 2026-12-27 (Fenómeno del alba en Diabetes)
- Carmen pidió un planeta "Fenómeno del alba" en Diabetes. Se agregó a los mapas de
  `diabetes.html` y `salud.html`, con su página `fenomeno-del-alba.html` (con la
  etiqueta "Próximamente") y su nota en el cerebro.
- Carmen pidió un borrador, lo revisó y pidió publicarlo. Se llenó la página con datos de
  Mayo Clinic y Cleveland Clinic (fuentes al final) y se quitó "Próximamente".

## 2026-12-27 (Alimentos que no debemos consumir)
- Carmen compartió la lista de alimentos que no debemos consumir. Se creó
  `alimentos-a-evitar.html`, ordenada por grupos, con su planeta en el mapa de Nutrición
  y su nota en el cerebro. Se añadió la excepción de la glucosa baja, para que no
  contradiga lo que dice Rangos y síntomas.

## 2026-12-27 (Proteínas en Nutrición)
- Carmen compartió por qué es importante la proteína, cómo calcular la cantidad con el
  peso ideal (2 g por kg) y qué hacer en caso de enfermedad renal. Se agregó a
  `proteinas.html` y a la nota del cerebro, y se quitó "Próximamente".

## 2026-12-27 (Endulzantes)
- Carmen indicó que el aspartame no se debe consumir (se agregó a
  `alimentos-a-evitar.html`) y que la alulosa y el fruto del monje sí. Para éstos se creó
  `endulzantes-permitidos.html`, con su planeta en Nutrición y su nota en el cerebro.

## 2026-12-27 (Orden de los alimentos)
- Carmen indicó el orden para comer los alimentos: proteína, vegetales y grasas
  saludables. Se creó `orden-de-los-alimentos.html`, con su planeta en Nutrición y su
  nota en el cerebro.

## 2026-12-27 (Grasas saludables)
- Carmen revisó y aprobó el contenido de `grasas-saludables.html`: por qué se necesitan,
  tabla de las saludables, las que hay que limitar y evitar, y cómo usarlas. Fuentes: OMS,
  Asociación Americana de la Diabetes y MedlinePlus. Se actualizó su nota en el cerebro.

## 2026-12-27 (Orden de los alimentos: aclaración)
- Carmen aclaró que los carbohidratos vienen con los vegetales; se anotó en ese renglón
  de la página y de la nota.

## 2026-12-27 (Cuidados: mediciones)
- Se corrigió `cuidados.html` para que coincida con Medición de glucosa: la segunda
  medición es justo antes de comer y la tercera, dos horas después del primer bocado.
  Carmen pidió conservar el límite de 30 mg/dl; ahora compara la tercera con la segunda.

## 2026-12-27 (Vinagre de manzana)
- Se agregó en `orden-de-los-alimentos.html` y en su nota la observación de Carmen sobre
  el vinagre de manzana: cómo actúa, cómo tomarlo y que sólo tiene sentido antes de comer.

## 2026-12-27 (Descanso)
- Nuevo planeta Descanso dentro de Cuidados (`descanso.html`), con la lista de Carmen:
  cenar temprano y dormir a la misma hora. También su nota en el cerebro.

## 2026-12-27 (Descanso: dormir poco)
- Se agregó en `descanso.html` y en su nota lo que provoca dormir poco: resistencia a la
  insulina, inflamación en los órganos y estrés.

## 2026-12-27 (Bebidas)
- Nuevo planeta Bebidas dentro de Cuidados (`bebidas.html`): agua natural, té y café;
  evitar el alcohol; tomar agua al despertar y cuánta. El cálculo de Carmen (350 ml por el
  peso ideal, entre 10) da la cantidad de todo el día; para saber la de cada hora se divide
  entre las horas despiertos.

## 2026-12-27 (Ejercicio)
- Nuevo planeta Ejercicio dentro de Cuidados (`ejercicio.html`, «Próximamente») y su nota
  en el cerebro. Falta que Carmen comparta el contenido.

## 2026-12-27 (Ejercicio: primeras notas)
- Primeras notas de Carmen en `ejercicio.html` y en el cerebro: moverse de 10 a 15 minutos
  después de comer, todos los días, y hacer sentadillas cada hora.
