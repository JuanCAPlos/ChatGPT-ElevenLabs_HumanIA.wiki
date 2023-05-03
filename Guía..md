# ¿Qué es?
Sencillo, este código utiliza de manera combinada las APIs de ChatGPT-3.5 y ElevenLabs para generar un prompt de ChatGPT cuyas respuestas serán narradas por una síntesis de voz generada a tiempo real, no soy ni mucho menos programador de python, este es mi primer encontronazo con este lenguaje asi que esta guía es _absolute beginer_, se explicará paso a paso y de forma poco técnica cómo hacer funcionar este script.


# Requisitos

* Un Notebook Jupyter o cualquier entorno de ejecución python, puedes usar de manera gratuita uno de los Notebooks que ofrece [Google Colab](https://colab.research.google.com/?hl=es).

* Una clave API de OpenAI, una vez [creada la cuenta](https://chat.openai.com/auth/login?next=%2Fchat), puede encontrar su API [aquí](https://platform.openai.com/account/api-keys). Tenga en cuenta que este servicio NO es gratuito y está sujeto a un sistema de pago por el uso de la API, el precio aproximado son 5€ por 1000 Tokens, lo cual representa unas 750 palabras, para más información visite la página de [precios de OpenAI](https://openai.com/pricing).

* Una clave API de ElevenLabs, una vez [creada la cuenta](https://www.google.es/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwisiIK__Nn-AhVggf0HHeA1A4cQjBB6BAgZEAE&url=https%3A%2F%2Fbeta.elevenlabs.io%2Fsign-up&usg=AOvVaw21GIjJVaqfsQJTIfaBaxCP)
puede encontrar su API mirando en su perfil:
![text](https://i.gyazo.com/ef121afaedaa695f3f3e3c25d1744b5a.png) <br><br> ![text](https://i.gyazo.com/a0577fd18cf066f3d0eb272f0b9d8751.png)

<br><br>


# 