 Simple Gemini Chatbot with LlamaIndex
 
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alaarajab/llamaindex-gemini-chatbot/blob/main/Alaa_Build_a_Simple_Chatbot_with_LlamaIndex.ipynb)
 
A simple chatbot that runs in Google Colab. It uses LlamaIndex to send your questions to Google's Gemini model and print the answers.
 
## Features
 
- Answers general questions in a back-and-forth chat
- Remembers earlier messages until you end the conversation
- Shows an error message if a request fails, so you can try again
- Keeps the API key in Colab Secrets, not in the code
 
## Built with
 
- Python
- LlamaIndex
- Google Gemini (`gemini-3.5-flash-lite`)
- Google Colab
 
## How to run
 
You need a Google account and your own Gemini API key.
 
1. Click the **Open In Colab** button above.
2. Get an API key from [Google AI Studio](https://aistudio.google.com/).
3. In Colab, click the key icon (**Secrets**) in the left sidebar.
4. Add a secret named `GEMINI_API_KEY` and paste your key as the value.
5. Turn on **Notebook access** for the secret.
6. Click **Runtime > Run all**.
7. Type a question and press Enter. Type `exit`, `quit`, or `bye` to stop.
 
## Example
 
```text
You: hi
 
Chatbot: Hello! How can I help you today?
 
You: ask me about my name
 
Chatbot: What is your name?
```
 
## How it works
 
1. The notebook reads the API key from Colab Secrets.
2. Your message is added to the chat history.
3. LlamaIndex sends the whole history to Gemini, so the model can use earlier messages.
4. The reply is printed and added to the history.
 
## Limitations
 
- It does not search documents yet. Answers come only from the Gemini model.
- The chat history is cleared when the chatbot stops.
- Like any AI model, it can make mistakes, so check important answers.
 
## Next step
 
Add document retrieval (RAG) so the chatbot can answer questions about specific files.
 
## Author
 
Alaa Rajab ([@alaarajab](https://github.com/alaarajab))
