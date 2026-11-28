# 🎓 AI Student Support Assistant

An AI-powered student support assistant built using **Python, LangChain, Ollama, and Retrieval-Augmented Generation (RAG)**. The application uses a locally running Llama 3.2 model to answer student queries based on college-specific information.

Instead of relying entirely on the LLM's pretrained knowledge, the application retrieves relevant information from a college knowledge base and provides context-aware answers.

The primary goal is to provide students with quick and reliable access to information about college facilities, academic departments, attendance policies, examinations, placements, transportation, and other campus services.

---

## ✨ Features

- **Retrieval-Augmented Generation (RAG):** Retrieves relevant information from the college knowledge base before generating responses.
- **Local LLM Integration:** Uses Llama 3.2 through Ollama for locally hosted inference.
- **Semantic Search:** Uses vector embeddings to identify relevant information based on the meaning of student queries.
- **Document Chunking:** Splits large documents into smaller, overlapping chunks for efficient retrieval.
- **Vector Search:** Uses FAISS for similarity-based document retrieval.
- **Context-Aware Responses:** Provides answers using retrieved college information.
- **Hallucination Reduction:** Uses prompt instructions to restrict responses to the provided knowledge base.
- **Privacy-Friendly Architecture:** Runs the LLM and embedding models locally through Ollama.

---

## 🛠️ Tech Stack

| Technology                     | Purpose                                 |
| ------------------------------ | --------------------------------------- |
| Python                         | Core application development            |
| LangChain                      | RAG pipeline orchestration              |
| Ollama                         | Local LLM and embedding model execution |
| Llama 3.2                      | Natural language response generation    |
| Nomic Embed Text               | Text embedding generation               |
| FAISS                          | Vector storage and similarity search    |
| RecursiveCharacterTextSplitter | Document chunking                       |

---

## 🏗️ Architecture

The application follows a basic Retrieval-Augmented Generation architecture.

```text
                 STUDENT
                    |
                    v
             User Question
                    |
                    v
              RETRIEVER
                    |
                    v
             FAISS Vector Store
                    |
                    v
          Semantic Similarity Search
                    |
                    v
          Retrieve Top 3 Chunks
                    |
                    v
              Context Builder
                    |
                    v
             Prompt Template
                    |
                    v
              Llama 3.2
                 (Ollama)
                    |
                    v
             Generated Answer
                    |
                    v
                 STUDENT
```

### Knowledge Base Processing

The college knowledge base is processed before answering questions.

```text
        college_info.txt
                |
                v
           Text Loader
                |
                v
       Document Chunking
       (500 characters)
                |
                v
       Generate Embeddings
       (Nomic Embed Text)
                |
                v
          FAISS Index
                |
                v
           Retriever
```

### How It Works

1. **Document Loading:** Loads college-related information from `college_info.txt` using LangChain's `TextLoader`.
2. **Document Splitting:** Splits the loaded document into smaller chunks using `RecursiveCharacterTextSplitter`, with a chunk size of 500 characters and an overlap of 50 characters.
3. **Embedding Generation:** Converts document chunks into numerical vector representations using the `nomic-embed-text` model.
4. **Vector Storage:** Stores the generated embeddings in a FAISS vector store.
5. **Question Retrieval:** When a student asks a question, the retriever searches for the three most relevant document chunks.
6. **Context Construction:** Combines the retrieved document contents into a context.
7. **Response Generation:** Passes the context and student question to the Llama 3.2 model through a prompt template.
8. **Answer Delivery:** Returns the generated response to the student.

---

## 📂 Project Structure

```text
AI-Student-Support-Assistant/
├── college_info.txt
├── main.py
├── requirements.txt
├── README.md
└── LICENSE

```

---

## ⚙️ Prerequisites

Make sure you have the following installed:

- Python 3.10+
- Ollama
- Git
- An internet connection for initially installing Python dependencies and downloading models.

---

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/allcodebreaker/AI-Student-Support-Assistant.git

cd AI-Student-Support-Assistant
```

### 2. Create a Virtual Environment

```bash
python3 -m venv venv
```

Activate the virtual environment.

**Linux / macOS**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

Install the required Python packages listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

### 4. Install and Configure Ollama

Download and install Ollama from:

[https://ollama.com/](https://ollama.com/)

Pull the required models:

```bash
ollama pull llama3.2:3b
ollama pull nomic-embed-text
```

> **Note:** I have named the `llama3.2` model into `llama32-local` in my local system and this name is configured in the application.
> Make sure this model exists in your local Ollama installation.
> If you use the standard Llama 3.2 model, update the `LLM_MODEL` variable accordingly.

Verify the installed models:

```bash
ollama list
```

Make sure the Ollama service is running before starting the application. 
If not then start the service:

```bash
ollama serve
```

### 5. Configure the Knowledge Base

I have a sample college information file `college_info.txt` if you want to add yours then replace the content with yours.
If you have a separate file then make sure to update the file name in the code as well.

Place your college information in:

```text
college_info.txt
```

The knowledge base can contain information about:

- College overview
- Academic departments
- Campus facilities
- Attendance policies
- Examination procedures
- Library services
- Transportation
- Placement opportunities
- Student support services
- Frequently asked questions

The application uses this document as its primary information source.

### 6. Run the Application

```bash
python main.py
```

---

## 💬 Example Interaction

```text
AI Student Support Assistant
Type 'exit' to stop.

Student: What are the college working hours?

Assistant: The college working hours are 9:00 AM to 4:00 PM,
Monday to Friday.

Student: What is the minimum attendance requirement?

Assistant: Students are required to maintain a minimum
attendance of 75%, subject to applicable university
regulations.

Student: What are the library working hours?

Assistant: The library operates from 9:00 AM to 4:00 PM,
Monday to Friday.

Student: exit
```

---

## ⚡ Configuration

The following parameters can be modified in `main.py`:

| Parameter        | Current Value    | Description                   |
| ---------------- | ---------------- | ----------------------------- |
| LLM_MODEL        | llama32-local    | Ollama chat model             |
| EMBEDDINGS_MODEL | nomic-embed-text | Embedding model               |
| chunk_size       | 500              | Maximum chunk size            |
| chunk_overlap    | 50               | Overlap between chunks        |
| k                | 3                | Number of documents retrieved |
| temperature      | 0                | Controls response randomness  |

---

## 🔒 Limitations

This is an initial implementation intended to demonstrate a basic RAG-based question-answering system.

Current limitations include:

- Supports a text-based knowledge source.
- FAISS vector storage is created in memory each time the application starts.
- No persistent conversation history or conversational memory.
- No user authentication or authorization.
- No web-based user interface.
- Answer accuracy depends on the quality and completeness of the knowledge base.
- Prompt instructions alone cannot guarantee complete elimination of LLM hallucinations.
- Retrieval may return irrelevant information for ambiguous or unsupported questions.

---
<!-- 

## 🔮 Future Improvements

Potential improvements include:

- [ ] Persistent FAISS vector storage.
- [ ] Support for PDF and DOCX knowledge sources.
- [ ] Multiple document and knowledge-base support.
- [ ] Conversational memory for follow-up questions.
- [ ] Source attribution and document references in answers.
- [ ] Improved retrieval using metadata filtering.
- [ ] Reranking for better retrieval accuracy.
- [ ] FastAPI backend integration.
- [ ] Web-based student interface.
- [ ] Streaming responses.
- [ ] Query validation and improved hallucination handling.
- [ ] Automated evaluation of retrieval and answer quality.

---

-->


## 🎯 Learning Objectives

This project was developed to explore and understand:

- Fundamentals of Large Language Models (LLMs).
- Retrieval-Augmented Generation (RAG).
- Text embeddings and semantic similarity.
- Document loading and text splitting.
- Vector stores and similarity search.
- LangChain components and pipeline orchestration.
- Local LLM deployment using Ollama.
- Context-based prompt engineering.

---

## 👨‍💻 Author

**Allwin**

- GitHub: [@allcodebreaker](https://github.com/allcodebreaker)
- Portfolio: [allcodebreaker.github.io](https://allcodebreaker.github.io)
- LinkedIn: [Allwin](https://www.linkedin.com/in/allwin-allcodebreaker/)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
