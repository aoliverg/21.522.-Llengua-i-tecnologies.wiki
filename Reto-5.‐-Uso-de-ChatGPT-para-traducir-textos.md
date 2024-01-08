# 1. Introducción

En este reto presentaremos un uso de un LLM (Large Language Model), como por ejemplo ChatGPT, para la traducción. Estos modelos de lenguaje generativos son capaces de generar texto a partir de unas preguntas hechas por los usuarios. Esta capacidad incluye también la posibilidad de traducir textos de cualquier lengua a cualquier lengua. En esta actividad aprenderemos a utilizar esta funcionalidad y evaluaremos la calidad conseguida, comparándola con la calidad de los sistemas de traducción automática neuronal convencionales, como por ejemplo Google Translate.

 
# 2. Antes de empezar

Antes de empezar esta actividad es necesario que leas con atención el módulo Inteligencia artificial, que encontrarás en el apartado de recursos de este reto.

Tambien es necesario leer este artículo:

Amr Hendy, Mohamed Abdelrehim, Amr Sharaf, Vikas Raunak, Mohamed Gabr, Hitokazu Matsushita, Young Jin Kim, Mohamed Afify, & Hany Hassan Awadalla. (2023). How Good Are GPT Models at Machine Translation? A Comprehensive Evaluation. [https://arxiv.org/abs/2302.09210](https://arxiv.org/abs/2302.09210)
 
# 3. Herramientas que utilizaremos en este reto

En este reto utilizaremos las siguientes herramientas, todas ellas accesibles desde un navegador de Internet sin necesidad de instalar nada en tu ordenador:

* **ChatGPT** (https://chat.openai.com)[https://chat.openai.com]: Será el sistema de inteligencia artificial que utilizaremos. Usaremos la versión gratuita. Para acaceder se tiene que hacer clic en el botón Log in y escoger una de las opciones de acceso. Una buena opción es selecccionar Continue with Google y utilizar vuestra dirección de correo electrónico de la UOC.
* **Google Translate** [https://translate.google.com](https://translate.google.com): Utilizaremos la interfaz web, por lo que no será necesario darse de alta ni ninguna otra opción.
* **MATEO**: MAchine Translation Evaluation Online [https://mateo.ivdnt.org/](https://mateo.ivdnt.org/): Utilizaremos la opción Evaluate de la herramienta.

**IMPORTANTE**: Estas herramientas están disponibles en línea y no dependen de la UOC. Las herramientas puede tener problemas de acceso o de saturación de peticiones. Si ocurre esto, tendréis que esperar unos minutos y volverlo a intentar. NO DEJÉIS EL RETO PARA EL ÚLTIMO MOMENTO, en previsión de que alguna de las herramientas deje de estar disponible temporalmente.
 
#4. Algunos ejercicios preliminares

## 4.1. Traducción de palabras con ChatGPT

Las peticiones del usuario se pueden hacer en cualquier lengua. En los ejemplos que mostramos alternamos inglés y español, pero las podéis hacer en cualquier lengua. ¿Observas diferencias en los resultados según la lengua que utilizas? Puedes repetir las preguntas de ejemplo u otras que se te ocurran.

**Usuario**: Can you translate the English word "seamlessly" into Spanish?

**ChatGPT**: The English word "seamlessly" can be translated into Spanish as "sin problemas" or "de manera fluida."


**Usuario**: ¿Puedes traducir la expresión "que me quiten lo vailao" del español al inglés?

[NOTA: fíjate en el error ortográfico en la pregunta]

**GhatGPT**: La expresión "que me quiten lo bailao" se podría traducir al inglés como "they can't take away what I've danced." Sin embargo, es una expresión idiomática en español que puede ser difícil de traducir de manera literal, ya que la idea general es expresar la satisfacción de haber disfrutado de algo, independientemente de lo que pueda suceder después. La traducción proporcionada intenta capturar ese sentido de satisfacción personal.

**Usuario**: ¿Puedes traducir la expresión "más vale pájaro en mano que ciento volando" del español al inglés?

**ChatGPT**: La expresión "más vale pájaro en mano que ciento volando" se traduce al inglés como "A bird in the hand is worth two in the bush."


**Usuario**: ¿Y qué quiere decir esta expresión?

**ChatGPT**: La expresión "más vale pájaro en mano que ciento volando" significa que es preferible tener algo seguro y concreto en la mano en lugar de perseguir algo más grande o mejor que aún no se ha obtenido y que podría no materializarse. En otras palabras, es una recomendación de valorar lo que ya se tiene en lugar de arriesgarse por algo incierto y potencialmente más grande. La idea es destacar la importancia de la seguridad y la certeza en comparación con la posibilidad de obtener algo más en el futuro.

 
Prueba con otras expresiones, como las que puedes encontar en [https://expresiones.info/](https://expresiones.info/)
 
## 4.2. Traducción de oraciones con ChatGPT

**Usuario**: Can you translate the following English sentence into Spanish? "The interest rate has risen the last semester."

**ChatGPT**: La tasa de interés ha subido el último semestre.

**Usuario**: ¿En lugar de tasa de interés se puede decir tipo de interés?

**ChatGPT**: Sí, es correcto. Puedes decir "El tipo de interés ha subido el último semestre" como una alternativa a "La tasa de interés ha subido el último semestre". Ambas expresiones son comunes y se utilizan de manera intercambiable en el contexto financiero y económico.


**Usuario**: Translate this sentence from English into Spanish: "Many girls study at the faculty. For them is more difficult to find a good job after the university."

**ChatGPT**: "Muchas chicas estudian en la facultad. Para ellas, es más difícil encontrar un buen trabajo después de la universidad."

En canvi, si feu servir Google Translate obtindreu (probablement),

Muchas chicas estudian en la facultad. Para ellos es más difícil encontrar un buen trabajo después de la universidad.


**Usuario**: Traduce la siguiente oración del inglés al español teniendo en cuenta que estamos hablando de chicas: "For them is more difficult to find a good job after the university."

**ChatGPT**: "Para ellas, es más difícil encontrar un buen trabajo después de la universidad."

**Usuario**: Traduce la siguiente oración del inglés al español teniendo en cuenta que estamos hablando de chicos: "For them is more difficult to find a good job after the university."

**ChatGPT**: "Para ellos, es más difícil encontrar un buen trabajo después de la universidad."

**Usuario**: ¿Puedes traducir la siguiente oración del inglés al español pero haciendo que el resultado sea neutro en cuanto al género? "For them is more difficult to find a good job after the university."

**ChatGPT**: "Para ellos es más difícil encontrar un buen trabajo después de la universidad."
Usuario: Pero esta oración no es neutra respecto al género.

**ChatGPT**: Mis disculpas por la confusión. Para hacer la oración neutral en cuanto al género, puedes decir:

"Para ellas y ellos es más difícil encontrar un buen trabajo después de la universidad."

 
## 4.3. Traducción de textos con ChatGPT

A ChatGPT le podemos pedir que nos traduzca un determinado texto. Tened en cuenta que el texto no puede ser demasiado largo. Si se trata de un texto largo, enviadlo párrafo a párrafor, o dos o tres párrafos cada vez:

**Usuario**: 

Can you translate the following English text into Spanish?

 An interest rate is the amount of interest due per period, as a proportion of the amount lent, deposited, or borrowed (called the principal sum). The total interest on an amount lent or borrowed depends on the principal sum, the interest rate, the compounding frequency, and the length of time over which it is lent, deposited, or borrowed.

The annual interest rate is the rate over a period of one year. Other interest rates apply over different periods, such as a month or a day, but they are usually annualized.

The interest rate has been characterized as "an index of the preference . . . for a dollar of present income over a dollar of future income."The borrower wants, or needs, to have money sooner rather than later, and is willing to pay a fee—the interest rate—for that privilege. 

**ChatGPT**:

Una tasa de interés es la cantidad de interés debida por período, como proporción de la suma prestada, depositada o tomada en préstamo (llamada suma principal). El interés total en una cantidad prestada o tomada en préstamo depende de la suma principal, la tasa de interés, la frecuencia de capitalización y la duración durante la cual se presta, deposita o toma en préstamo.

La tasa de interés anual es la tasa durante un período de un año. Otras tasas de interés se aplican durante diferentes períodos, como un mes o un día, pero generalmente se expresan anualmente.

La tasa de interés se ha caracterizado como "un índice de la preferencia... por un dólar de ingreso presente sobre un dólar de ingreso futuro". El prestatario quiere o necesita tener dinero más pronto que tarde y está dispuesto a pagar una tarifa, la tasa de interés, por ese privilegio.

Tabién le podemos indicar un glosario para que rehaga la traducción:


Usuario: Use now the following glossary:
interest rate => tipo de interés
principal sum => cantidad principal
period of one year => anualidad

**ChatGPT**:

Un tipo de interés es la cantidad de interés adeudada por período, como proporción de la cantidad prestada, depositada o tomada prestada (llamada cantidad principal). El interés total en una cantidad prestada o tomada prestada depende de la cantidad principal, el tipo de interés, la frecuencia de capitalización y la duración durante la cual se presta, deposita o toma prestado.

El tipo de interés anual es la tasa durante una anualidad. Otras tasas de interés se aplican durante diferentes períodos, como un mes o un día, pero generalmente se anualizan.

El tipo de interés se ha caracterizado como "un índice de la preferencia... por un dólar de ingreso actual sobre un dólar de ingreso futuro". El prestatario quiere o necesita tener dinero más pronto que tarde y está dispuesto a pagar una tarifa, el tipo de interés, por ese privilegio.

**IMPORTANTE**: No siempre ChatGPT va a contestar exactamente igual a la misma pregunta. Es posible que las respuestas que recibas sean diferentes a las obtenidas aquí.

 
# 4. Parte práctica

Esta es la parte práctica de la que se generará un documento que se entregará, tal y como se explica en el apartado Entrega de la actividad.

## 4.1. Realizar los ejemplos del apartado 4 y contestar las preguntas

Tienes que seguir todos los ejemplos del apartado 4. Algunos ejercicios preliminares y contestar a las preguntas que hay.

## 4.2. Traducción de texto con un glosario

Aquí replicaremos el apartado 4.3. Traducción de textos con ChatGPT pero con un texto que seleccionaras de la WIkipedia en cualquier lengua (menos el español) y traducirás al español. Sigue los siguientes pasos:

1. Escoje una lengua cualquiera (menos el español) de la WIkipedia y que conozcas un poco.

2. Busca un artículo que te interese.

3. Traduce con ChatGPT dos o tres párrafos de esta entrada.

4. Confecciona un pequeño glosario con 3 o 4 entradas para forzar el uso del glosario. Tienen que ser temas que haya traducido previamente de manera diferente a la deseada. Si no hay ninguno, fuerza una traducción aunque no sea correcta.

5. Traduce de nuevo la entrada y verifica si ha utilizado las traducciones del glosario.

Copia todas las preguntas y respuestas con ChatGPT en la memoria del reto y comenta los resultados.

 
## 4.3. Lectura de un texto literario traducido con ChatGPT

En esta parte evaluaremos el uso de ChatGPT y de Google Translate para leer un texto literario en una lengua que no conozcas. Para los que no sepáis ruso, os propongo la siguiente obra: [Nos (La nariz) de Gógol: Николай Васильевич Гоголь - Нос](http://az.lib.ru/g/gogolx_n_w/text_0100.shtml) (si sabes ruso, busca otra obra en una lengua que no conozcas, por ejemplo en [Project Gutenberg](https://www.gutenberg.org/)

Traduce párrafo a párrafo (o de dos en dos) con ChatGPT y lee la traducción. ¿Es en general comprensible? No es necesario que pongas en la memoria todas las traducciones, pero sí que de 5 párrafos (los que quieras) pon la traducción de ChatGPT y de Google Translate y comenta las diferencias más notables.

Y ahora compararemos el primer párrafo de la parte III del cuento, traducido con ChatGPT, Google Translate y una traducción humana publicada:

---

En el mundo ocurren verdaderos disparates. A veces, sin la menor verosimilitud; súbitamente, la misma nariz que andaba de un lado para otro con uniforme de consejero de Estado y que tanto alboroto había armado en la ciudad volvió a encontrarse como si tal cosa en su sitio, es decir, exactamente entre las dos mejillas del mayor Kovaliov. Esto sucedió ya en el mes de abril, el día 7. Al despertarse y lanzar una mirada fortuita al espejo, descubrió el mayor que allí estaba la nariz. Echó mano de ella, y allí estaba, sí! «¡Al fin!», exclamó Kovaliov y, de la alegría, estuvo a punto de ponerse a bailar, tal y como estaba, descalzo, por toda la habitación; pero la entrada de Iván se lo impidió. Enseguida pidió agua para lavarse y, mientras se aseaba, lanzó otra mirada al espejo. ¡Allí estaba la nariz! Cuando se secaba con la toalla, miró una vez más: ¡allí estaba la nariz!

---


En la memoria del reto comenta qué te ha parecido el uso de ChatGPT o Google Translate para obras literarias.

## 4.4. Evaluación de ChatGPT y Google Translate con MATEO

En este apartado haremos una evaluación de ChatGPT y una comparación con Google Translate en la dirección inglés-español. Puedes hacer cualquier otra dirección siempre que prepares previamente unos archivos de evaluación, o bien hacer la dirección inglés-español con los archivos que te proporcionamos. Los archivos de evaluación son simplemente unos archivos que contienen oraciones (segmentos) en una lengua y otro que contiene las oraciones (segmentos) traducidas a otra lengua. Puedes tomar cualquier texto no muy largo y su traducción y preparar dos archivos, teniendo cuidando que tengan un segmento por línea y que los dos archivos estén alineados línea a línea (que cada línea del original se corresponda a la lína de la traducción ). Estos archivos, además, deben estar en codificación UTF-8. Hemos preparado los archivos a partir de unos textos de la ONU. Con 25-50 oraciones será suficiente (en evaluaciones reales, utilizaremos cifras del orden de uno o dos miles).

* archivo original: [eval-eng.txt](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/eval-eng.txt)
* archivo con las traducciones: [eval-spa.txt](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/eval-spa.txt) (son las referencias)

Ahora traduce los segmentos con ChatGPT y con Google Translate. Es importante mantener el número de líneas, por lo tanto, en ChatGPT pon una pregunta como por ejemplo: Can you translate the following English text into Spanish line by line? Los archivos traducidos automáticamente serán las hipótesisi. Procura hacer esta parte, pero si tienes difucultades, puedes descargar los archivos ya traducidos:

* traducción con chatGPT: [traduccioGoogleTranslate-spa.txt](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/traduccioChatGPT-spa.txt) 
* traducción con Google Translate: [traduccioChatGPT-spa.txt](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/traduccioGoogleTranslate-spa.txt)

Ara ya puedes hacer la evaluación con [MATEO]((https://mateo.ivdnt.org/) )

Fíjate que puedes evaluar más de un sistema a la vez y compararlos, justo lo que necesitamos para comparar ChatGPT y Google Translate. 

Fíjate también que puedes utilizar diversas métrica. Para nuestro objetivo será suficiente con utilizar BLEU, chrF y TER.

Así, en las opciones para escoger las métricas puedes poner:

![](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/image.png)

Y en las opciones para escoger los archivos puedes poner (adaptando los nombres si los tienes diferentes):

![](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/image-1.png)

Si ahora haces clic en Evaluate MT obtendrás los resultados, que los tendrás disponibles en diversos formatos, entre ellos:

![](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/image-2.png)

Explora los resultados que te ofrece y comenta los resultados. ¿Qué sistema funciona mejor? Para poder comentar los resultados tendrás que saber un poco más sobre las métricas utilizadas. Busca información sobre estas métricas en Internet, pero fíjate muy bien en las flechas hacia arriba en BLEU y chrF (indicando que cuanto más alta es esta medida mejor es la calidad) y hacia abajo en TER (indicando que cuanto más baja es esta medida mejor es la calidad).

En la memoria copia los valores de las medidas y las gráficas que creaa convenientes y comenta los resultados.