# Email-translation-and-summarization

This project demonstrates how to build a multilingual email translation and summarization pipeline using LangChain and Ollama with the Llama 3 model. The system detects the language of an email, translates it to English, and produces a short summary. The solution is designed to work locally using Ollama, allowing offline large language model inference.

- *The workflow includes:*

  - Detecting the email’s language using langdetect

  - Detecting file encoding using chardet

  - Running Llama 3 locally through Ollama

  - Translating the email to English

  - Summarizing the translated text in one to two sentences

  The system supports any input language and works entirely offline once the model is installed.

- *How It Works*

  1. Ollama is installed and the Llama 3 model is pulled.

  2. An Ollama server is launched in the background.

  3. File encoding is detected to safely read external text files.

  4. The language of the email is identified.

  5. LangChain is used to create a translation chain and a summarization chain.

  6. A main function runs the full process and returns:

    - Detected language

    - English translation

    - Email summary

- *Output*

  For any email, the system returns a dictionary containing the original text, detected language, translated content, and a brief summary
