# 1. Introducció

En aquest repte presentarem un ús d'un LLMs (Large Language Model) com és ChatGPT, per a la traducció. Aquests models de llenguatge generatius són capaços de generar textos a partir d'unes preguntes fetes per l'usuari. Aquesta capacitat inclou també la possibilitat de traduir textos de qualsevol llengua a qualsevol llengua. En aquesta activitat aprendrem a fer servir aquesta funcionalitat i avaluarem la qualitat assolida, tot comparant-la amb la qualitat de sistemes de traducció automàtica neuronals convencionals, com Google Translate.

 
# 2. Abans de començar

Abans de començar aquesta activitat cal que llegeixis a fons el mòdul Intel·ligència artificial, que trobaràs a l'apartat de recursos d'aquest repte.

També cal llegir aquest article:

Amr Hendy, Mohamed Abdelrehim, Amr Sharaf, Vikas Raunak, Mohamed Gabr, Hitokazu Matsushita, Young Jin Kim, Mohamed Afify, & Hany Hassan Awadalla. (2023). How Good Are GPT Models at Machine Translation? A Comprehensive Evaluation. [https://arxiv.org/abs/2302.09210](https://arxiv.org/abs/2302.09210)

 
# 3. Eines que farem servir en aquest repte

En aquest repte farem servir les següents eines, totes accessibles des d'un navegador d'Internet sense necessita d'instal·lar res al teu ordinador:

* **ChatGPT** [https://chat.openai.com](https://chat.openai.com): Serà el sistema d'Intel·ligència artificial que farem servir. Farem servir la versió gratuïta. Per accedir-hi s'ha de fer click en el botó Log in i triar una de les opcions d'accés. Una bona opció és seleccionar Continue with Google i fer servir la vostra adreça de correu electrònic de la UOC.

* Google Translate [https://translate.google.com)](https://translate.google.com): Farem servir la interfície web, pel que no serà necessari donar-se d'alta ni cap altra acció.

* **MATEO**: MAchine Translation Evaluation Online [https://mateo.ivdnt.org/](https://mateo.ivdnt.org/) [https://arxiv.org/abs/2302.09210](https://arxiv.org/abs/2302.09210): Farem servir l'opció Evaluate de l'eina.

**IMPORTANT**: Aquestes eines estan disponibles en línia i no depenen de la UOC. Les eines poden tenir problemes d'accés o de saturació de peticions. Si passa això, haureu d'esperar uns minuts i tornar-ho a intentar. NO DEIXEU EL REPTE PEL DARRER MOMENT, en previsió de que alguna de les eines pugui no estar disponible temporalment.

 
# 4. Alguns exercicis preliminars
## 4.1. Traducció de paraules amb ChatGPT

Les peticions de l'usuari es poden fer en qualsevol llengua. En els exemples alternem anglès i català, però les podeu fer en qualsevol llengua. Observeu diferències en els resultats segons la llengua que utilitzeu? Podeu replicar les preguntes que fem o fer-ne d'altres similars.

**Usuari**: Can you translate the English word "seamlessly" into Catalan?

**ChatGPT**: The English word "seamlessly" can be translated into Catalan as "de manera fluida" or "de manera homogènia."

 

**Usuari**: Pots traduir l'expressió "has begut oli" del català al castellà?

**GhatGPT**: L'expressió "has begut oli" en català es pot traduir al castellà com "has bebido aceite". Aquesta expressió s'utilitza per indicar que algú ha estat enganyat o ha caigut en una trampa.

**Usuari**: Però "has begut oli" té un significat figurat, no literal. Com seria en castellà?

**ChatGPT**: Tens raó, em disculpo per la confusió. L'expressió "has begut oli" en català té un significat figurat que es pot traduir al castellà com "te has tragado el anzuelo" o "te has tomado el aceite". Aquestes expressions transmeten la idea que algú ha caigut en una trampa o ha estat enganyat.


És correcte, ara? Verifiqueu-ho a Diccionari de sinònims de frases fetes de [M.Teresa Espinal](https://dsff.uab.cat/) o [Paremiologia catalana comparada digital](https://pccd.dites.cat/). Proveu amb alguna altra dita o expressió catalana.

 
## 4.2. Traducció d'oracions amb ChatGPT


**Usuari**: Can you translate the following English sentence into Catalan? "The interest rate has risen the last semester."

**ChatGPT**: La taxa d'interès ha augmentat l'últim semestre.

**Usuari**: En comptes de taxa d'interès pots fer servir tipus d'interès?

**ChatGPT**: Sí, absolutament. Pots utilitzar "tipus d'interès" en lloc de "taxa d'interès" sense cap problema. La frase quedaria així: "El tipus d'interès ha augmentat l'últim semestre."

 

**Usuari**: Translate this sentence from English into Catalan: "Many girls study at the faculty. For them is more difficult to find a good job after the university."

**ChatGPT**: "Moltes noies estudien a la facultat. Per a elles és més difícil trobar una bona feina després de la universitat."

En canvi, si feu servir Google Translate obtindreu (probablement),

Moltes noies estudien a la facultat. Per a ells és més difícil trobar una bona feina després de la universitat.


**Usuari**: Tradueix aquesta oració de l'anglès al català tenint en compte que estem parlant de noies: "For them is more difficult to find a good job after the university."

**ChatGPT**: "Per a elles és més difícil trobar una bona feina després de la universitat."

**Usuari**: Tradueix aquesta oració de l'anglès al català tenint en compte que estem parlant de nois: "For them is more difficult to find a good job after the university."

**ChatGPT**: "Per a ells és més difícil trobar una bona feina després de la universitat."

Pots traduir aquesta oració de l'anglès al català però fent que el resultat sigui neutre respecte al gènere? "For them is more difficult to find a good job after the university."

"Per a ells/elles és més difícil trobar una bona feina després de la universitat."

 
## 4.3. Traducció de textos amb ChatGPT

A ChatGPT li podem demanar que ens tradueixi un determinat text. Compte, que no pot ser massa llarg, si ho és, envieu un o dos paràgrafs a cada petició:

**Usuari**: Can you translate the following English text into Catalan?

An interest rate is the amount of interest due per period, as a proportion of the amount lent, deposited, or borrowed (called the principal sum). The total interest on an amount lent or borrowed depends on the principal sum, the interest rate, the compounding frequency, and the length of time over which it is lent, deposited, or borrowed.

The annual interest rate is the rate over a period of one year. Other interest rates apply over different periods, such as a month or a day, but they are usually annualized.

The interest rate has been characterized as "an index of the preference . . . for a dollar of present income over a dollar of future income."The borrower wants, or needs, to have money sooner rather than later, and is willing to pay a fee—the interest rate—for that privilege. 

**ChatGPT**:

Una taxa d'interès és la quantitat d'interès deguda per període, com a proporció de la quantitat prestada, dipositada o demanada prestada (anomenada suma principal). El total d'interès en una quantitat prestada o demanada prestada depèn de la suma principal, la taxa d'interès, la freqüència de capitalització i la durada durant la qual es presta, diposita o demana prestada.

La taxa d'interès anual és la taxa durant un període d'un any. Altres taxes d'interès s'apliquen durant diferents períodes, com ara un mes o un dia, però generalment es redueixen a un càlcul anualitzat.

La taxa d'interès ha estat caracteritzada com "un índex de la preferència... per un dòlar d'ingrés present sobre un dòlar d'ingrés futur". El prestatari vol, o necessita, tenir diners abans que més tard i està disposat a pagar una tarifa, la taxa d'interès, per aquest privilegi.

 

També podem indicar un glossari per a que faci servir i refaci la traducció.

 

**Usuari**: Use now the following glossary:
interest rate => tipus d'interès
principal sum => quantitat principal
period of one year => anualitat

**ChatGPT**:

Un tipus d'interès és la quantitat d'interès deguda per període, com a proporció de la quantitat prestada, dipositada, o demanada prestada (anomenada quantitat principal). El total d'interès en una quantitat prestada o demanada prestada depèn de la quantitat principal, el tipus d'interès, la freqüència de capitalització, i la durada durant la qual es presta, diposita, o demana prestada.

El tipus d'interès anual és la taxa durant una anualitat. Altres taxes d'interès s'apliquen durant diferents períodes, com ara un mes o un dia, però generalment es redueixen a un càlcul anualitzat.

El tipus d'interès ha estat caracteritzat com "un índex de la preferència... per un dòlar d'ingrés present sobre un dòlar d'ingrés futur." El prestatari vol, o necessita, tenir diners abans que més tard i està disposat a pagar una tarifa, el tipus d'interès, per aquest privilegi.

**IMPORTANT**: Les respostes que obtingueu vosaltres poden ser diferents a les que trobeu aquí.

 
# 4. Part pràctica

Aquesta és la part de la que es generarà un document que es lliurarà, tal i com s'explica a l'aparta de Lliurament de l'activitat.

## 4.1. Fer els exemples de l'apartat 4 i contestar les preguntes

Heu de seguir tots els exemples que hi ha a l'apartat anterior 4. Alguns exercicis preliminars i contestar les preguntes que hi ha.

 
## 4.2. Traducció de text amb un glossari

Aquí replicarem l'apartat 4.3. Traducció de textos amb ChatGPT però amb un text que seleccionareu vosaltres mateixos de la Wikipedia en qualsevol llengua (menys el català) i el traduireu al català. Seguiu els següents passos:

1. Trieu una llengua qualsevol (menys el català) de la Wikipedia i que conegueu almenys una mica.

2. Cerqueu un article que us interessi

3. Traduïu amb ChatGPT dos o tres paràgrafs d'aquesta entrada.

4. Confeccioneu un petit glossari amb 3 o 4 entrades per forçar l'ús del glossari. Han de ser termes que hagi traduït prèviament de manera diferent a la desitjada. Si no n'hi ha cap, forceu una traducció encara que no sigui correcta.

5. Traduïu de nou l'entrada i verifiqueu si ha fet servir les traduccions del glossari.

Copieu totes les preguntes i respostes amb ChatGPT a la memòria del repte i comenteu els resultats.

 
## 4.3. Lectura d'un text literari traduït amb ChatGPT

En aquesta part avaluarem l'ús de ChatGPT i de Google Translate per a llegir un text literari en una llengua que no conegueu. Pels que no sabeu rus us proposo la següent obra: [Nos (El nas) de Gógol: Николай Васильевич Гоголь - Нос](http://az.lib.ru/g/gogolx_n_w/text_0100.shtml).  (si sabeu rus, busqueu alguna obra en una llengua que no conegueu, per exemple a [Project Gutenberg](https://www.gutenberg.org/).

Traduïu paràgraf a paràgraf (o de dos en dos) amb ChatGPT i llegiu la traducció. És en general comprensible? No cal que poseu a la memòria totes les traduccións, però sí que de 5 paràgrafs (els que vulgueu) poseu la traducció de ChatGPT i de Google Translate i comenteu les principals diferències.

I ara, compararem el primers paràgraf de la part III del conte, traduït amb ChatGPT, Google Translate i la traducció humana duta a terme per Montserrat Casabó:

---

En aquest món ocorren coses que a vegades semblen inversemblants. De vegades, sense que siguin comprensibles. De sobte, aquell mateix nas que caminava sota la figura d’un conseller d’Estat i que va causar tant d’enrenou a la ciutat va aparèixer, com si res no ho hagués passat, al seu lloc, o sigui entre les dues galtes del major Kovaliev. Això va passar el dia 7 d’abril. En despertar-se, de bon matí, Kovaliev es va emmirallar casualment, i va veure reflectit al mirall… el seu nas. El va tocar amb els dits. Sí, era el seu nas! «Vaja!», es va exclamar Kovaliev, i anava ja a ballar descalç per tota l’habitació quan l’arribada d’Ivan li ho va impedir. Va manar que de seguida li portessin aigua per rentar-se, i mentre es rentava, va tornar a emmirallar-se… Sí, allí hi havia el seu nas! Es va refregar amb la tovallola i de nou es va mirar al mirall. El nas continuava allà.

---

En la memòria del repte comenteu què us ha semblat l'ús de ChatGPT o Google Translate per a obres literàries.

 
## 4.4. Avaluació de ChatGPT i Google Translate amb MATEO

En aquest apartat farem una avaluació de ChatGPT i comparació amb Google Translate en la direcció anglès - castellà. Podeu fer qualsevol altra direcció sempre que prepareu uns arxius d'avaluació, o bé fer la direcció anglès-castellà. Els arxius d'avaluació són simplement uns arxius que contenenen oracions (segments) en una llengua i un altre que conté les oracions (segments) traduïts a una altra llengua. Podeu agafar qualsevol text no gaire llarg i la seva traducció i preparar dos arxius, tenint cura que tinguin un segment per línia i que els dos arxius estiguin alineats línia a línia (que cada línia de l'original es correspongui a la lína de la traducció). Aquests arxius, a més, han d'estar en codificació UTF-8. Jo he preparat els arxius a partir d'uns textos de la ONU. Amb 25-50 oracions serà suficient (en avaluacions reals, anem a xifres de l'ordre d'un o dos milers).

* arxiu original: [eval-eng.txt](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/eval-eng.txt)
* arxiu amb les traduccions: [eval-spa.txt](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/eval-spa.txt)(són les referències)

Ara traduïu els segments amb ChatGPT i amb Google Translate. És important mantenir el nombre de línies, per tant, a chatGPT poseu una pregunta com la següent: Can you translate the following English text into Spanish line by line? Els arxius traduïts automàticament seran les hipòtesis. Procureu fer aquesta part vosaltres mateixos, però si teniu dificultats, podeu descarregar els següents:

* traducció amb chatGPT: [traduccioGoogleTranslate-spa.txt](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/traduccioChatGPT-spa.txt) 
* traducció amb Google Translate: [traduccioChatGPT-spa.txt](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/traduccioGoogleTranslate-spa.txt)
 
Ara ja podreu fer l'avaluació amb [MATEO]((https://mateo.ivdnt.org/) )

Fixeu-vos que podeu avaluar més d'un sistema a la vegada i comparar-los, just el que necessitem per comparar ChatGPT i Google Translate. 

Fixeu-vos també que pot fer servir diverses mesures. Pel nostre objectiu tindrem prou amb BLEU, chrF i TER.

Així, en les opcions de tria de mesura, podeu fer servir les següents:

![](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/image.png)

I en la tria de fitxers (adaptant els noms si els teniu diferents):

![](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/image-1.png)

Si ara feu clic a Evaluate MT obtindreu els resultats, que tindreu en diversos formats, entre ells:

![](https://github.com/aoliverg/21.522.-Llengua-i-tecnologies/blob/main/Repte-5.-%E2%80%90-%C3%9As-de-ChatGPT-per-a-traduir-textos/image-2.png)

Exploreu els resultats que us ofereix i comenteu els resultats. Quin sistema funciona millor? Per poder comentar els resultats haureu de saber una mica més sobre les mesures emprades. Busqueu informació sobre aquestes mesures a Internet, però fixeu-vos molt bé en les fletxetes cap amunt en BLEU i chrF (indicant que quant més alta és aquesta mesura millor és la qualitat) i cap avall en TER (indicant que quant més baixa és aquesta mesura millor és la qualitat).

En la memòria copieu els valors de les mesures i les gràfiques que creieu convenient i comenteu els resultats.