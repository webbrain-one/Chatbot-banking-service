

# Chatbot bancario (basado en el framework Rasa)

 <img src="http://www.netalogue.com/wp-content/uploads/2017/03/chatbot.png" width="500" height="300">

## Características
- Análisis de intenciones y capacidad para extraer y guardar todas las entidades durante la conversación con un usuario
- Comunicación sobre temas bancarios como hipotecas, cuentas de depósito y tarjetas de crédito
- Capacidad para estimar la solvencia crediticia del usuario mediante el complemento de bases de datos con la información que proporciona el usuario
- Relleno automático de los documentos oficiales necesarios para la solicitud de hipoteca
- Acciones personalizadas que pueden formar consultas a partir de los mensajes del usuario y devolver los documentos por índice y consulta utilizando ElasticSearch

## 1. Descargue el repositorio e instale todo desde requirements.txt (pip install -r requirements.txt)
*Para RASA NLU:

      git clone https://github.com/RasaHQ/rasa_nlu.git
      cd rasa_nlu
      pip install -r requirements.txt
      pip install -e .
      
Spacy:

      pip install rasa_nlu[spacy]
      python -m spacy download en_core_web_md
      python -m spacy link en_core_web_md en
      
RASA Core:

      pip install rasa_core
    
## 2. Utilice el siguiente comando para iniciar el bot en su consola:
      make launch 
*(no olvide hacerlo desde la carpeta RASA_banking_chatbot)
## 3. Aprendizaje interactivo
      make interactive
## 4. Visualización de gráficos
      make visualize
## 5. Activación de acciones
      make activate_actions

*indique su host en el código actions.py para acceder a su servidor ElasticSearch

Puede ampliar el bot agregando acciones e intenciones y formando escenarios de comunicación en el archivo stories.md.
