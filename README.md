```markdown
# Chat with Multiple PDFs

This project is a **Streamlit application** that allows you to upload multiple PDF files and **chat with them in natural language**.  
Behind the scenes, it handles text extraction, text chunking, embedding generation, and interaction with large language models (LLMs) via **LangChain**.

## Features

- Upload multiple PDF files  
- Extract text from PDFs (text-based only, no OCR)  
- Split text into chunks (chunking)  
- Convert text chunks into a vector database using **FAISS**  
- Enable document-based Q&A using **LangChain ConversationalRetrievalChain**  
- Maintain conversation history (memory)  
- Simple and modern **Streamlit** interface  

## Technologies & Libraries Used

| Technology / Library | Description |
|-----------------------|-----------|
| **Streamlit** | Used to build the web interface. |
| **PyPDF (pypdf)** | Extracts text from PDF files. |
| **LangChain** | Enables document-based interaction with LLMs. |
| **FAISS** | Provides fast similarity search for text vectors. |
| **HuggingFace Instruct Embeddings** | Generates vector embeddings from text. |
| **OpenAI / ChatOpenAI** | Powers chat responses using a GPT-like model. |
| **dotenv** | Loads environment variables from a `.env` file. |
| **io.BytesIO** | Processes PDF files in memory without writing to disk. |

## Project Structure

```
├── app.py                    # Main Streamlit application
├── htmlTemplates.py          # HTML templates for bot and user messages
├── requirements.txt          # Required Python dependencies
├── .env                      # Environment file for API keys
└── README.md                 # This file
```

## Setup and Running

### 1. Clone the Repository
```bash
git clone https://github.com/username/chat-with-pdfs.git
cd chat-with-pdfs
```

### 2. Create and Activate Virtual Environment
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Create `.env` File
Create a `.env` file in the project root and add your OpenAI API key:

```ini
OPENAI_API_KEY=your_openai_api_key_here
```

### 5. Run the Application
```bash
streamlit run app.py
```

## How the Application Works

1. **PDF Upload**  
   Users upload one or more PDF files via the sidebar.

2. **Text Extraction**  
   The `get_pdf_text()` function extracts text from uploaded PDFs.  
   PDFs are read in memory using `BytesIO`, avoiding disk writes.

3. **Text Chunking**  
   The `get_text_chunks()` function splits large text into 1000-character chunks with 200-character overlap.  
   This improves embedding and retrieval efficiency.

4. **Embedding and Vector Database**  
   The `get_vectorstore()` function converts each chunk into embeddings using `HuggingFaceInstructEmbeddings` and  
   creates a searchable vector database with **FAISS**.

5. **Conversation Chain (Conversational Chain)**  
   The `get_conversation_chain()` function creates a **LangChain ConversationalRetrievalChain** using the FAISS database.  
   This chain answers user questions based on document content.

6. **User Interaction**  
   Users type a question in the input box.  
   The `handle_userinput()` function sends it to the conversation chain, and the response is displayed.

## Example Usage

- Upload a few PDFs from the sidebar  
- Click the **"Process"** button  
- In the **"Ask a question about your documents"** field, type:  

> “When is the project delivery date mentioned in these documents?”

The model will generate a response based on relevant sections from the uploaded PDFs.

## Developer Notes

- `HuggingFaceInstructEmbeddings` is a large model — it may take time to download on first run.  
- GPU support significantly speeds up embedding generation.  
- `ChatOpenAI()` requires a valid OpenAI API key.  

## Interface Screenshot (Optional)

```
![Application Screenshot](assets/screenshot.png)
```

## Acknowledgments

Thanks to [Alejandro AO - Software & AI](https://www.youtube.com/@alejandro_ao) (YouTube) for the inspiration and guidance that led to the creation of this project.

## License

This project is licensed under the **MIT License**.  
You are free to use, modify, and distribute it as you wish.
```