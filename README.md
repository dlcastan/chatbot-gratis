# Chatbot con Groq y Gradio

Este proyecto contiene notebooks de ejemplo para crear chatbots con interfaces web simples. El archivo principal, `Chatbot.ipynb`, implementa un chatbot en espanol usando Groq como proveedor de modelos y Gradio para la interfaz.

## Que hace `Chatbot.ipynb`

- Instala las dependencias necesarias: `groq` y `gradio`.
- Lee la variable secreta `GROQ_API_KEY` desde Google Colab.
- Define una lista de modelos disponibles en Groq.
- Crea una funcion `chat()` que recibe el mensaje del usuario, mantiene el historial y solicita una respuesta al modelo.
- Incluye reintentos, timeout y manejo de errores para limites temporales o fallas del servicio.
- Construye una interfaz con Gradio que permite:
  - elegir el modelo,
  - enviar mensajes,
  - ver la conversacion,
  - iniciar un nuevo chat.
- Lanza la app con `share=True`, generando un enlace publico temporal util para Colab.

## Requisitos

- Google Colab o un entorno compatible con notebooks.
- Una API key de Groq guardada como secreto con el nombre `GROQ_API_KEY`.

## Uso rapido

1. Abrir `Chatbot.ipynb` en Google Colab.
2. Agregar `GROQ_API_KEY` en los secretos de Colab.
3. Ejecutar las celdas en orden.
4. Abrir el enlace publico generado por Gradio.

## Archivos incluidos

- `Chatbot.ipynb`: chatbot principal con Groq y Gradio.
- `chatbot_gemini_gradio.ipynb`: variante orientada a Gemini.
- `chatbot_haiku_gradio.ipynb`: variante orientada a Haiku.
- `duelo_de_bots_gradio.ipynb`: notebook para comparar o enfrentar bots.
