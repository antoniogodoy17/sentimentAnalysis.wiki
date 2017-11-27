# PASOS A SEGUIR:
1. Crear cuenta en Twitter (celular es necesario).
2. ingresar a apps.twitter.com.
3. Dar click en my apps y crear nueva app.
4. Llenar el formulario.
5. Dar click en la pestaña de "keys and access token" y dar click en el botón de "create my access token".
6. Copiar las 4 llaves en la aplicación:
	* __Consumer Key (API Key):__ Txy9YeSDQsmgzLBNxyguOYZPV
	* __Consumer Secret (API Secret):__ CAwh4O9oXzsWznxR0ErsGKvkGDx66Nl1jMTuuPXaBM0Hv6q090
	* __Access Token:__ 919998032938012672-kgFsvZRar2zfJjkwptVUMT1Zm9cqDYz
	* __Access Token Secret:__ 5bAsULotAzmN9Hu9yQC2SOBJUdP9Ebv0xZZ9fQshA4HDe
7. Realizar autenticación de la aplicación con la función `setup_twitter_oauth()`.
8. Obtener la credencial utilizando la función `OAuthFactory$new()`.
9. Extracción de tweets con la función `searchTwitter()`.
10. Limpieza de tweets.
11. Adjuntar conjunto de datos de palabras.
12. Función de puntuación de acuerdo a las palabras positivas y negativas.
13. Funciones de polaridad y emociones.
14. Graficación de resultados:
* Subjetividad por dispositivos (gráfica de barras)
* Subjetividad general (todos los dispositivos) (gráfica de barras)
* Distribución de emociones por dispositivo (gráfica de pastel 3D)
* Distribución general de emociones (todos los dispositivos) (gráfica de pastel 3D)
* Nube de palabra clasificada por emociones
* Frecuencia de palabras (gráfica de barras horizontal)

# LIBRERIAS UTILIZADAS:
* __ROAuth:__ Librería utilizada para realizar una autenticación con la aplicación de Twitter.
* __twitteR:__ Librería requerida para extraer los tweets.
* __base64enc:__ Librería para la codificación en base64.
* __httr:__ Librería necesaria para realizar una conexión vía URL y HTTPS.
* __devtools:__ Librería que permite instalar librerías de R desde un repositorio de GitHub, entre otras funciones.
* __tm:__ Librería enfocada en la implementación de text mining, requerida para realizar la limpieza de los tweets.
* __wordcloud:__ Librería que permite crear una nube de palabras con mayor frecuencia de aparición en un conjunto de datos
* __RColorBrewer:__ Librería que permite utilizar paletas de colores en la graficación de nubes de palabras.
* __RTextTools:__ Librería utilizada como base para la función creada _createMatrix()_ (_create_matrix_ de RTextTools)

# REQUERIMIENTOS:
* __Opinion/sentiment Lexicon:__ Obtenido de _https://www.cs.uic.edu/~liub/FBS/sentiment-analysis.html#lexicon_
* __Clasificador Bayesiano Ingenuo Multinomial (Multinomial Naive Bayesian):__ Funciones implementadas en el lenguaje de programación R, necesarias para realizar la clasificación de tweets de acuerdo a la emoción correspondiente, así como su clasificación de acuerdo a la polaridad. Obtenido de: _https://cran.rproject.org/src/contrib/Archive/sentiment/_
* __Relación de palabras con emociones y subjetividad:__ Base de datos que contiene palabras relacionadas con una emoción y subjetividad específica, requerida por las funciones bayesianas descritas anteriormente. Obtenidas de: _https://cran.rproject.org/src/contrib/Archive/sentiment/_