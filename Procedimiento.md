# Pasos a seguir:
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
11. Generar nube de palabras.

#Palabras positivas y negativas
https://www.cs.uic.edu/~liub/FBS/sentiment-analysis.html#lexicon