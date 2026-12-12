# Procesos estocásticos

> El azar que evoluciona en el tiempo: paseos al azar, procesos de Poisson, renovación, cadenas de Markov en tiempo discreto y continuo, martingalas y movimiento browniano, con sus teoremas demostrados y simulaciones en cada capítulo.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-procesos-estocasticos/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-procesos-estocasticos/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Trayectorias al azar

Qué es un proceso estocástico, cómo se describe su ley y el primer ejemplo que lo contiene casi todo: el paseo al azar.

### 01. Elementos teóricos de los procesos estocásticos

La definición de proceso, sus trayectorias, la ley a través de las distribuciones finito-dimensionales y los momentos que lo resumen.

- Definición: una familia de variables indexada por el tiempo, y sus trayectorias
- Tiempo discreto y continuo, estados discretos y continuos: la clasificación de los procesos
- La ley de un proceso: distribuciones finito-dimensionales y el teorema de consistencia de Kolmogorov (enunciado)
- Momentos: función de valor medio, varianza y núcleo de covarianza
- Estacionariedad estricta y débil, e independencia
- Incrementos independientes y estacionarios
- Procesos normales y procesos estacionarios en media cuadrática: continuidad, derivación e integración
- Los procesos ARMA y el análisis espectral están en Series de tiempo

**Laboratorios**

- Un proceso, muchas trayectorias: elige el tipo de proceso y mira cien trayectorias, su media y sus bandas
- El núcleo de covarianza: cambia la función de covarianza de un proceso gaussiano y mira cómo cambian la suavidad y la memoria de las trayectorias
- Distribuciones finito-dimensionales: elige dos tiempos y mira la nube de (X(t₁), X(t₂)) sobre las trayectorias y cómo cambia al separarlos
- ¿Estacionario? Desliza una ventana a lo largo de varios procesos, predice si la distribución cambia y compruébalo con el histograma de cada ventana
- Incrementos: marca dos intervalos disjuntos y mira la nube de sus incrementos, sin estructura en el paseo y en Poisson, inclinada en un proceso con memoria

**Prácticas**

- Simula en Python un proceso gaussiano estacionario con covarianza exponencial a partir de la descomposición de Cholesky y estima su media y su covarianza empíricas en el tiempo. Qué observar: las estimaciones no dependen del instante, que es lo que dice la estacionariedad.

**La idea clave:** Un proceso se describe por sus distribuciones finito-dimensionales; su media y su covarianza son el resumen de segundo orden.

### 02. Procesos de Bernoulli, paseo al azar y sumas de variables independientes

El proceso de Bernoulli, el paseo al azar simple, el principio de reflexión y la recurrencia del paseo en la recta.

- El proceso de Bernoulli: éxitos, tiempos de espera geométricos y binomiales
- Sumas de variables independientes: el paseo al azar general
- El paseo simple: distribución de la posición y número de caminos
- El principio de reflexión y el teorema del escrutinio, demostrados
- Primer tiempo de paso y retornos al origen
- Recurrencia en Z y el teorema de Pólya en Zᵈ (enunciado)
- La ley del arcoseno: por qué uno de los jugadores va ganando casi todo el tiempo

**Laboratorios**

- El jugador: mueve p y el capital inicial y mira cien trayectorias del saldo
- El espejo: elige un camino que toca el eje y mira su reflejo, camino por camino, para contar los que cruzan
- Arcoseno: simula muchas partidas y mira el histograma de la fracción del tiempo en que gana el primer jugador
- El proceso de Bernoulli: lanza la moneda con semilla y mira a la vez la sucesión de éxitos, el conteo binomial y las esperas geométricas
- Contar caminos: elige el punto final (n, k) y mira llenarse el triángulo con el número de caminos que llegan a cada punto
- ¿Vuelve a casa? Lanza paseos en una, dos y tres dimensiones y mira la fracción que regresa al origen antes de n pasos al subir n

**Prácticas**

- Simula en Python diez mil paseos simples de mil pasos y calcula la fracción del tiempo positivo de cada uno; compara el histograma con la densidad del arcoseno. Qué observar: los valores cercanos a 0 y a 1 son los más frecuentes, al revés de lo que dice la intuición.

**La idea clave:** El paseo al azar contiene casi todo: tiempos de espera, reflexión, recurrencia y, en el límite, el movimiento browniano.

## Parte 2 · Llegadas y renovaciones

Eventos que ocurren al azar en el tiempo: el proceso de Poisson, sus variantes y la teoría general de los procesos que vuelven a empezar.

### 03. El proceso de Poisson homogéneo

Tres definiciones equivalentes, tiempos de llegada y entre llegadas, superposición, descomposición y estimación de la tasa.

- Procesos de conteo y la definición del proceso de Poisson
- Tres definiciones equivalentes: por incrementos, por tasas infinitesimales y por tiempos exponenciales, demostradas
- Tiempos entre llegadas exponenciales y tiempos de llegada gamma
- Dado el número de llegadas, los tiempos son uniformes ordenados
- Superposición y descomposición de procesos de Poisson
- Estimación de la tasa λ a partir de una trayectoria
- El hilo del curso: las llamadas que llegan al centro de atención

**Laboratorios**

- Llegadas en la línea del tiempo: mueve λ y mira los eventos, el conteo N(t) y el histograma de tiempos entre llegadas
- Superponer y separar: junta dos procesos de colores distintos y mira el proceso total; luego descompón uno por moneda
- Tres definiciones, un proceso: genera llegadas por exponenciales, por incrementos en una rejilla fina y por tasas infinitesimales, y compara las tres
- Uniformes ordenadas: fija N(t) = n y compara lado a lado los tiempos de llegada con n uniformes ordenadas en [0, t]
- Estima λ: mira una trayectoria crecer con el estimador N(t)/t y su intervalo; predice cuánto tiempo hace falta para un error del 10 %
- Las llamadas del centro de atención: mueve λ por hora y mira la probabilidad de más de k llamadas en un cuarto de hora junto a la simulación

**Prácticas**

- Simula en Python un proceso de Poisson con tiempos exponenciales y verifica con `scipy.stats` que N(t) tiene distribución de Poisson y que, condicionado a N(t) = n, los tiempos son uniformes. Qué observar: los dos gráficos Q-Q sobre la recta.

**La idea clave:** Llegadas independientes y sin memoria son un proceso de Poisson: tiempos exponenciales, conteos de Poisson y posiciones uniformes.

### 04. Procesos de Poisson compuestos y no homogéneos

Sumar montos aleatorios en cada llegada y dejar que la tasa cambie con el tiempo.

- El proceso de Poisson compuesto: definición, media, varianza y función generatriz
- Aplicación a reclamos de seguros; la teoría colectiva del riesgo está en Teoría del riesgo
- El proceso no homogéneo: función de intensidad y medida media
- El cambio de reloj: un proceso no homogéneo es uno homogéneo en otro tiempo
- Procesos de conteo generalizados y procesos de Poisson marcados
- Aplicaciones: tráfico que cambia en el día, fallas de equipos y llegadas a una cola (las colas están en Investigación de operaciones)

**Laboratorios**

- La intensidad del día: dibuja λ(t) con picos en la mañana y en la tarde y mira las llegadas concentrarse donde λ es alta
- El monto acumulado: mueve la tasa de reclamos y la distribución del monto y mira las trayectorias del total
- Media y varianza del compuesto: mira los pasos de E(S(t)) = λt·E(Y) y Var(S(t)) = λt·E(Y²) y compáralos con la simulación
- El cambio de reloj: dibuja la medida media m(t) y mira las llegadas homogéneas del eje vertical bajar por la curva hasta el eje del tiempo
- Llegadas marcadas: asigna a cada llegada una marca (tipo de llamada o tamaño del reclamo) y mira separarse un proceso de Poisson por cada tipo

**Prácticas**

- Simula en R o en Python un proceso de Poisson compuesto con montos lognormales y compara la media y la varianza del total al año con las fórmulas λt E(X) y λt E(X²). Qué observar: la varianza depende del segundo momento del monto, no de su varianza.

**La idea clave:** Un proceso no homogéneo es un proceso homogéneo visto con otro reloj, y uno compuesto es una suma aleatoria de montos.

### 05. Teoría de renovación y de regeneración

Procesos que vuelven a empezar: la función de renovación, los teoremas límite, recompensas y la paradoja de la inspección.

- Procesos de renovación: el proceso de Poisson sin la exponencial
- La función de renovación y la ecuación de renovación
- El teorema elemental de renovación, demostrado con la ley fuerte de los grandes números (que está en Probabilidades avanzadas)
- El teorema de renovación de Blackwell y el teorema clave (enunciados)
- Procesos de renovación con recompensa: costo promedio a largo plazo
- La paradoja de la inspección: por qué el intervalo que te toca es más largo
- Procesos regenerativos: ciclos independientes y la media a largo plazo

**Laboratorios**

- La paradoja de la inspección: llega a la parada en un momento al azar y mira cuánto esperas comparado con el intervalo medio entre buses
- Recompensa por ciclo: elige la distribución de vida de un equipo y la política de reemplazo y mira el costo promedio converger
- Renovación sin exponencial: elige la ley entre fallas (uniforme, gamma o lognormal) y compara el conteo N(t) con el de un Poisson de la misma media
- La función de renovación: mira m(t), estimada con muchas trayectorias, acercarse a la recta t/μ y oscilar cuando la ley es casi determinista
- Ciclos regenerativos: colorea los ciclos de una cola que se vacía y mira el promedio a largo plazo como cociente de medias por ciclo

**Prácticas**

- Simula en Python un proceso de renovación con tiempos uniformes y estima N(t)/t y E(N(t)) para t grande; compáralos con 1/μ. Qué observar: los dos convergen a 1/μ, y la función de renovación oscila al principio.

**La idea clave:** Si un proceso vuelve a empezar en tiempos aleatorios, su comportamiento a largo plazo es el de un solo ciclo: recompensa media entre duración media.

## Parte 3 · Cadenas de Markov

Procesos sin memoria más allá del presente: su matriz de transición, la clasificación de los estados y el equilibrio al que llegan.

### 06. Cadenas de Markov y la ecuación de Chapman-Kolmogorov

La propiedad de Markov, la matriz de transición, las probabilidades de orden superior y el análisis del primer paso.

- Definición de cadena de Markov y sus propiedades
- Cadenas homogéneas y la matriz de transición
- Probabilidades de transición inmediata y de orden superior: la ecuación de Chapman-Kolmogorov
- Potencias de la matriz y la ley de Xₙ (las potencias y la diagonalización están en Álgebra lineal)
- Análisis del primer paso: probabilidades de absorción y tiempos esperados
- La ruina del jugador resuelta con el primer paso
- Ejemplos: clima, inventarios, modelos de crédito y el paseo con barreras

**Laboratorios**

- El grafo de la cadena: arma los estados y las flechas con sus probabilidades y mira una trayectoria saltar entre ellos
- Potencias de la matriz: sube n y mira cómo las filas de Pⁿ se van pareciendo
- ¿Es Markov? Predice cuáles de tres procesos lo son y compruébalo comparando P(Xₙ₊₁ | Xₙ) con P(Xₙ₊₁ | Xₙ, Xₙ₋₁) estimadas
- Chapman-Kolmogorov en caminos: elige i, j y n y mira todos los caminos de i a j sumar sus productos hasta Pⁿ(i, j)
- La ruina por primer paso: mueve p y el capital objetivo y mira el sistema de ecuaciones y la curva de probabilidad de ruina
- Migración de calificaciones: mueve las probabilidades de cambio entre calificaciones y mira la proporción en incumplimiento a uno, tres y cinco años

**Prácticas**

- Calcula en Python con `numpy.linalg.matrix_power` las potencias de una matriz de transición del clima y compáralas con frecuencias de cien mil trayectorias simuladas. Qué observar: las filas de Pⁿ convergen al mismo vector, y las frecuencias simuladas también.

**La idea clave:** En una cadena de Markov el futuro depende del pasado solo a través del presente: todo está en la matriz de transición.

### 07. Clasificación de los estados

Estados que se comunican, clases, recurrencia y transitoriedad, periodo y el número de visitas a un estado fijo.

- Accesibilidad, comunicación y clases de estados
- Cadenas irreducibles y clases cerradas
- Visitas a un estado fijo: tiempo de primer retorno y número de visitas
- Recurrencia y transitoriedad, con el criterio de la serie de Pⁿ demostrado
- La matriz de potencial (de Green): número esperado de visitas
- Recurrencia positiva y nula
- Periodo de un estado y cadenas aperiódicas

**Laboratorios**

- Colorea las clases: dibuja una cadena y mira aparecer sus clases comunicantes, cerradas y abiertas
- Recurrente o transitorio: cambia p en el paseo con barrera y mira cuántas veces se vuelve al origen
- La matriz de Green: mira el número esperado de visitas a cada estado transitorio como la suma I + Q + Q² + … que se llena término a término
- Recurrencia nula frente a positiva: compara el paseo simétrico en Z con uno con deriva hacia el origen y mira el histograma de tiempos de retorno y su media
- El periodo: arma ciclos de distintas longitudes en el grafo y mira el máximo común divisor de las longitudes de retorno

**Prácticas**

- Calcula en Python la matriz de potencial de los estados transitorios de una cadena absorbente como (I − Q)⁻¹ con `numpy.linalg.inv` y compárala con visitas simuladas. Qué observar: cada entrada es el número medio de visitas, y la suma de una fila es el tiempo medio hasta la absorción.

**La idea clave:** Los estados se agrupan en clases que comparten todo: recurrencia, transitoriedad y periodo.

### 08. Distribución estacionaria y comportamiento límite

El equilibrio de una cadena, cuándo existe y es única, el teorema de convergencia y el teorema ergódico.

- Distribución estacionaria: πP = π como vector propio izquierdo
- Existencia y unicidad para cadenas irreducibles con recurrencia positiva, y π(i) = 1/mᵢ
- Cadenas regulares y el teorema de Perron-Frobenius (enunciado)
- El teorema de convergencia, demostrado por acoplamiento
- El teorema ergódico: promedios en el tiempo y promedios en el espacio
- Reversibilidad y balance detallado (la base de MCMC en Simulación)
- Aplicaciones: PageRank, cadenas de crédito y modelos de inventario

**Laboratorios**

- El equilibrio: mueve las probabilidades de transición y mira la distribución de Xₙ converger a π desde dos puntos de partida distintos
- El acoplamiento: dos cadenas que empiezan en estados distintos y se mueven juntas desde que se encuentran
- PageRank: dibuja una red de páginas, cambia el factor de amortiguación y mira la importancia de cada página
- π como vector propio: edita P, mira resolverse πP = π y compara π(i) con 1/mᵢ medido en tiempos de retorno simulados
- Promedio en el tiempo: sigue una sola trayectoria larga y mira la fracción del tiempo en cada estado acercarse a π
- Balance detallado: mira los flujos π(i)P(i, j) en cada arista; en una cadena reversible se cancelan por pares y en un ciclo con dirección no

**Prácticas**

- Calcula en Python la distribución estacionaria de una cadena con `numpy.linalg.eig`, y compárala con la fracción de tiempo de una sola trayectoria larga. Qué observar: el promedio temporal de una trayectoria coincide con π, que es lo que dice el teorema ergódico.

**La idea clave:** Una cadena irreducible, aperiódica y recurrente positiva olvida dónde empezó y converge a su distribución estacionaria.

### 09. Procesos de Markov en tiempo continuo

Tiempos de permanencia exponenciales, el generador, las ecuaciones de Kolmogorov y los procesos de nacimiento y muerte.

- De la cadena al proceso: saltos en tiempos exponenciales y la cadena de saltos
- El generador Q y las tasas de transición
- Las ecuaciones de Kolmogorov hacia atrás y hacia adelante, y P(t) = exp(tQ)
- Distribución estacionaria: πQ = 0 y el balance de flujos
- Procesos de nacimiento y muerte
- El proceso de Poisson como caso de nacimiento puro
- Las colas M/M/1 y M/M/c como aplicación están en Investigación de operaciones

**Laboratorios**

- Nacimiento y muerte: mueve las tasas de llegada y de salida y mira la población subir, bajar y estabilizarse
- La matriz exponencial: arrastra t y mira P(t) = exp(tQ) pasar de la identidad a la distribución estacionaria
- Reloj y cadena de saltos: mira una trayectoria esperar en cada estado un tiempo exponencial y saltar según la cadena de saltos
- Balance de flujos: dibuja el grafo con sus tasas y mira la entrada y la salida de cada estado igualarse cuando la distribución es estacionaria
- Nacimiento puro: pon en cero las tasas de muerte y mira aparecer el proceso de Poisson; pon tasas que crecen rápido y mira la explosión en tiempo finito

**Prácticas**

- Calcula en Python P(t) con `scipy.linalg.expm` para el generador de un proceso de nacimiento y muerte y compárala con trayectorias simuladas por el algoritmo de Gillespie. Qué observar: las dos coinciden y P(t) se acerca a una matriz de filas iguales.

**La idea clave:** En tiempo continuo la cadena se describe por tasas: el generador Q, y la matriz de transición es su exponencial.

## Parte 4 · Martingalas y movimiento browniano

Los juegos justos y su teoría, y el proceso continuo que aparece como límite del paseo al azar.

### 10. Martingalas a tiempo discreto

Juegos justos, tiempos de parada, el teorema de muestreo opcional y el teorema de convergencia de martingalas.

- Esperanza condicional dado el pasado (la definición general con σ-álgebras está en Probabilidades avanzadas)
- Martingalas, submartingalas y supermartingalas, con ejemplos: el paseo, el producto, la urna de Pólya y la martingala de Doob
- Tiempos de parada y la martingala detenida
- El teorema de muestreo opcional, demostrado, y por qué no hay sistema para ganarle a un juego justo
- La ruina del jugador resuelta con martingalas
- La desigualdad maximal de Doob
- El teorema de convergencia de martingalas: la idea de los cruces y la urna de Pólya

**Laboratorios**

- La martingala del casino: apuesta doblando tras cada pérdida y mira la distribución del resultado con un capital limitado
- La urna de Pólya: saca bolas y devuelve dos del mismo color; mira cómo cada trayectoria de la proporción converge a un valor distinto
- ¿Martingala? Mira trayectorias del paseo, del producto y del paseo al cuadrado, predice cuál lo es y compruébalo con la media condicional estimada
- ¿Tiempo de parada? Define una regla y mira si se decide con el pasado; con una regla que mira el futuro, el muestreo opcional falla
- La desigualdad de Doob: simula trayectorias y compara la fracción cuyo máximo supera λ con la cota E|Xₙ|/λ
- Los cruces: cuenta los cruces de una franja [a, b] en trayectorias de una martingala acotada y mira que son pocos

**Prácticas**

- Simula en Python la urna de Pólya mil veces hasta n = 10 000 y grafica el histograma de la proporción final. Qué observar: el límite es aleatorio y, empezando con una bola de cada color, uniforme en [0, 1].

**La idea clave:** En un juego justo, ninguna regla de parada razonable cambia la ganancia esperada: el muestreo opcional.

### 11. Movimiento browniano: definición y propiedades

El límite del paseo al azar: incrementos normales independientes, trayectorias continuas y en ninguna parte derivables.

- Del paseo al azar al browniano: el escalamiento √n y el teorema de Donsker (enunciado)
- Definición y existencia: la construcción de Lévy (idea)
- Propiedades: proceso gaussiano con covarianza min(s, t), escalamiento, simetría e inversión del tiempo
- Trayectorias continuas y no derivables, y la variación cuadrática igual a t
- El principio de reflexión y la ley del máximo
- Tiempos de primer paso y martingalas del browniano: B(t) y B(t)² − t
- Lo que viene: la integral de Itô está en Finanzas cuantitativas; simular el browniano y las ecuaciones estocásticas, en Simulación

**Laboratorios**

- Acerca la lupa: haz zoom sobre una trayectoria y mira que, reescalada, se ve igual de rugosa
- Del paseo al browniano: sube n y mira el paseo reescalado volverse una curva continua
- La variación cuadrática: afina la partición y mira la suma de cuadrados de los incrementos acercarse a t mientras la variación total crece sin límite
- La construcción de Lévy: rellena la trayectoria nivel por nivel con puntos medios gaussianos y mira aparecer los detalles
- La covarianza min(s, t): elige s y t y mira la nube de (B(s), B(t)) sobre muchas trayectorias y su correlación √(s/t)
- La reflexión: mira las trayectorias que tocan el nivel a y su reflejo desde el primer toque, y la ley del máximo como el doble de una cola

**Prácticas**

- Simula en Python trayectorias del browniano con incrementos normales y verifica la ley del máximo comparando P(máx B ≥ a) con 2P(B(t) ≥ a). Qué observar: las dos probabilidades coinciden, y el error de la simulación viene de la discretización del tiempo.

**La idea clave:** El movimiento browniano es el límite universal del paseo al azar: continuo, gaussiano, sin memoria y rugoso en todas las escalas.
