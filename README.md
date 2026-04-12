# **LegalRAG**  

A Retrieval-Augmented Generation (RAG) system for legal document analysis, built with **FastAPI**, **Pinecone**, and multi-provider LLM support (**Groq + Llama 3.3** / **Amazon Bedrock + Claude**).  

## **Overview**  

LegalRAG is an AI-powered system that retrieves and analyzes legal documents based on user queries. It utilizes **vector-based search** to provide relevant case law, legal statutes, and precedents in response to legal queries.  

## **Features**  

**Legal Document Retrieval** – Uses Pinecone for fast and efficient case law retrieval.  
 **Natural Language Querying** – Allows users to search legal documents using plain English.  
 **Session-Based Handling** – Supports session-based query tracking for better user experience.  
 **FastAPI Backend** – Provides a scalable and efficient REST API.  
 **Concurrency Handling** – Manages multiple legal research sessions efficiently.  
 **Multi-Provider LLM Support** – Supports Llama 3.3 via Groq Inference and Claude / Llama models via Amazon Bedrock.  

---  

## **Installation**  

### **1. Clone the repository**  
```bash
git clone https://github.com/arulkumarann/legalRAG.git
cd legalRAG
```

### **2. Create a virtual environment**  
```bash
python -m venv venv
# On Windows
venv\Scripts\activate
# On macOS/Linux
source venv/bin/activate
```

### **3. Install dependencies**  
```bash
pip install -r requirements.txt
```

---  

## **Configuration**  

Create a `.env` file and add the following variables:  

### **Common Variables**
```
PINECONE_API_KEY=your_pinecone_api_key
INDEX_NAME=your_pinecone_index_name
LLM_PROVIDER=groq
```

### **Groq Configuration** (when `LLM_PROVIDER=groq`)
```
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=llama-3.3-70b-versatile
```

### **Amazon Bedrock + Claude Configuration** (when `LLM_PROVIDER=bedrock`)
```
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_REGION=us-east-1
BEDROCK_MODEL_ID=anthropic.claude-3-sonnet-20240229
```

**Supported Claude models:**
| Model ID | Description |
|----------|-------------|
| `anthropic.claude-3-sonnet-20240229` | Claude 3 Sonnet – best balance of speed & accuracy |
| `anthropic.claude-3-haiku-20240307` | Claude 3 Haiku – fastest, lightest |
| `anthropic.claude-3-opus-20240229` | Claude 3 Opus – highest accuracy |
| `anthropic.claude-3-5-sonnet-20241022` | Claude 3.5 Sonnet – latest, enhanced reasoning |

---  

## **Running the Application**  

### **Local Development**  
```bash
uvicorn app.main:app --reload
```
API will be available at **http://localhost:8000**  

### **Running the Streamlit Interface**
```bash
streamlit run app.py
```
The Streamlit interface will be available at **http://localhost:8501**

---  

## **API Endpoints**  

### **1. Root Check**  
- **GET `/`** – Health check endpoint  

### **2. Chat with RAG**  
- **POST `/chat`** – Query legal documents with RAG  
  - **Body:**  
    ```json
    {
      "session_id": "abc123",
      "query": "What are the key points of Smith v. Johnson?"
    }
    ```
  - **Response:**  
    ```json
    {
      "response": "The key points are breach of contract and negligence...",
      "sources": ["case_smith_v_johnson.pdf"]
    }
    ```

### **3. Session Management**  
- **DELETE `/session/{session_id}`** – End a legal research session  
- **POST `/session/reset/{session_id}`** – Reset a session's state  
- **GET `/sessions/count`** – Get the total number of active sessions  

### **4. Retrieve Source Documents**  
- **GET `/sources/{session_id}`** – Fetch relevant legal documents for a session  

---  

## **LLM Provider Support**  

The system supports two LLM backends, configurable via the `LLM_PROVIDER` environment variable:

### **Groq Inference** (Default)
- **Models:** Llama 3.3 70B, Mixtral, Gemma, and more
- **Inference Speed:** <15ms per query response  
- **Token Throughput:** ~500 tokens/sec  
- **Configuration:** Set `LLM_PROVIDER=groq` with your `GROQ_API_KEY`

### **Amazon Bedrock + Claude** (Recommended)
- **Models:** Claude 3 Opus / Sonnet / Haiku, Claude 3.5 Sonnet – purpose-built for legal reasoning
- **IAM-based access** – no separate API key needed
- **Configuration:** Set `LLM_PROVIDER=bedrock` with your AWS credentials
- **VPC-compatible** for enterprise security requirements
- **Best for legal:** Claude excels at nuanced legal document analysis, clause interpretation, and long-context understanding  

---  

## **Concurrency & Session Handling**  

This RAG system supports multiple concurrent users by assigning unique `session_id` values for each session.  

- **Sessions track user queries** to improve context and accuracy.  
- **Each session has its own vector search scope** in Pinecone, ensuring faster retrieval of case-specific documents.  
- **Automatic cleanup** – Sessions can be ended manually (`DELETE /session/{session_id}`) or reset (`POST /session/reset/{session_id}`).  

---  

## **Deployment**  

### **Deploy on Render**  
1. **Build Command:**  
   ```bash
   pip install -r requirements.txt
   ```
2. **Start Command:**  
   ```bash
   gunicorn app.main:app -k uvicorn.workers.UvicornWorker --workers 1 --threads 2 --timeout 120
   ```
3. **Environment Variables:**   
   - `PINECONE_API_KEY`  
   - `INDEX_NAME`  
   - `LLM_PROVIDER` (`groq` or `bedrock`)  
   - `GROQ_API_KEY` (if using Groq)  
   - `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` (if using Bedrock)  

---  

## **Memory Optimization**  

- Uses **lazy model loading** to reduce memory usage.  
- **Batch processing** to prevent memory spikes.  
- **Garbage collection** after query execution.  

---  


## **License**  
This project is open-source under the **MIT License**.  
