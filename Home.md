## Intro
Here are the steps to build a RAG based chatbot that can
* Read a research paper from ArXiv website
* Provide accurate, context-specific answers from the paper

## Steps
1. Document ingestion and preprocessing
2. Building the knowledge base (vector database)
3. Retrieval and generation
4. Chatbot integration
5. Evaluation

## Detail Steps
### Document ingestion and preprocessing
* Download from arXiv: This canbe done using the arxiv Python library. `arxiv.Client().results(arxiv.Search(id_list=["1605.08386v1"]))` can be used to download the PDF of the paper with ID "1605.08386v1".

* Extract text from PDFs: Python libraries like PyPDF2, pdfminer.six, or PDFPlumber can extract text from the PDF file. 

* Chunk documents: Large documents are challenging for both storage and the LLM's context window. Break down the extracted text into smaller, manageable chunks (e.g., 200-500 tokens). This helps the retriever find more specific relevant pieces of information. Libraries like LangChain's RecursiveCharacterTextSplitter can assist in this process.
* Generate embeddings for each chunk: Convert each text chunk into a numerical vector representation (embedding) using a pre-trained embedding model (e.g., OpenAI embeddings, Hugging Face sentence transformers). These embeddings capture the semantic meaning of the text.
 
### Building the knowledge base (vector database)
* Create a vector database: Store the chunk embeddings in a vector database (e.g., Pinecone, FAISS, ChromaDB, Weaviate). These databases are optimized for fast similarity searches.
* Index document chunks: When the text chunks are converted to vector embeddings, 

### Retrieval and generation
* User query: The user asks a question about the research paper.
* Embed the query: Convert the user's question into an embedding using the same embedding model used for the document chunks. The query data is converted into vector format using the same embedding model used to embed the stored data.
* Retrieve relevant chunks: Perform a similarity search in the vector database to find the top 'k' (e.g., 3-5) document chunks whose embeddings are most similar to the query embedding. This step retrieves the most contextually relevant information from the research paper. The vector database is used to find the most relevant chunks based on semantic similarity to the query.
* Construct the prompt: Combine the original user query with the retrieved relevant text chunks. This forms the prompt that will be sent to the Large Language Model. After the relevant chunks are collected, the next step is to build a prompt that ensures the LLM focuses on those specific chunks.
* Generate the answer: Send the constructed prompt to a powerful LLM (e.g., OpenAI's GPT models, open-source LLMs like Llama 2). The LLM uses the provided context to generate a coherent and relevant answer to the user's question. 

### Chatbot integration
* Build the chatbot interface: Integrate the RAG pipeline into a chatbot interface (e.g., using Streamlit, Flask, or a dedicated chatbot framework) to allow users to interact with the system.
* Handle multi-turn conversations: For a more advanced chatbot, manage the conversation history to maintain context across multiple turns.
* Response formatting: Format the generated answers for clarity, potentially including citations to the original document chunks to enhance trustworthiness. 

### Evaluation
* Evaluate retrieval quality: Assess whether the retrieved chunks are relevant and sufficient to answer the query using metrics like context relevance and context sufficiency, Patronus AI notes.
* Evaluate generation quality: Measure the relevance, correctness, faithfulness, and completeness of the generated answers, and detect hallucinations using metrics and techniques like LLM-as-a-judge frameworks (e.g., RAGAS).