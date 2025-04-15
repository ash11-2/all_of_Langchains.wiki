# All_of_Langchains wiki!

## Core LangChain Libraries (Python)

> `langchain.chains`: Predefined chains like RetrievalQA, ConversationalRetrievalChain, etc.

> `langchain.agents`: Core logic for creating agents and tools.

> `langchain.prompts`: For building complex prompt templates.

> `langchain.vectorstores`: Interfaces for connecting to vector databases.

> `langchain.tools`: Create custom tools for agents.

> `langchain.document_loaders`: For ingesting docs from different sources.

> `langchain.embeddings`: Interfaces for generating vector embeddings.

> `langchain.callbacks`: For logging and tracing execution.

## Vector Store Integrations
`langchain.vectorstores.faiss`
* Uses FAISS (Facebook AI Similarity Search) for local vector storage and retrieval.
* Great for fast, local prototyping.

`langchain.vectorstores.pinecone`
* Interface to Pinecone – a managed vector DB for scalable deployments.
* Best for production-grade vector storage.

`langchain.vectorstores.qdrant`
* Integration with Qdrant, an open-source vector search engine.
* Useful when running your own search stack.

## Document Loading and Parsing
`langchain.document_loaders`
* Supports loading from:
* PDFs, HTML, Word files
* Notion, Confluence, Obsidian
* Web pages (via BeautifulSoup)
* GitHub repos
* Google Drive, S3
* APIs, databases, etc.

`langchain.text_splitter`
* Efficiently breaks long docs into manageable chunks for embedding.

## Embeddings
`langchain.embeddings.openai`
* Uses OpenAI’s embedding API (text-embedding-ada-002).

`langchain.embeddings.huggingface`
* Uses HuggingFace models locally or via API.

`langchain.embeddings.cohere`
* Cohere API embeddings (useful for enterprises that use non-OpenAI models).

## Agentic Framework Tools
`langchain.agents`
* Central to Agentic AI.
### Allows building agents that:
* Plan
* Use tools
* Iterate
* Handle multi-step tasks

### Key Components:
`initialize_agent()`
`AgentExecutor`, `LLMSingleActionAgent`, `PlanAndExecute`
`Tool` (wrapper around functions or APIs for agent to use)

`langchain.tools`
### Lets you create custom tools like:
* Query refiners
* Validators
* API callers
* Math solvers
* File searchers
* SQL or code runners

## Prompt Engineering
`langchain.prompts`
* Used to craft complex and dynamic prompts.

### Includes:
`PromptTemplate`
`ChatPromptTemplate`
`FewShotPromptTemplate`

## Chains (for RAG)
`langchain.chains`
### Houses prebuilt RAG workflows like:
`RetrievalQA`
`ConversationalRetrievalChain`
`VectorDBQA`

### These chains:
* Accept a query
* Retrieve relevant context
* Generate a final answer using LLM

## Callbacks & Tracing
`langchain.callbacks`
* Useful for debugging, monitoring, and logging agent behavior.

### You can connect:
* LangSmith (LangChain's monitoring platform)
* OpenTelemetry
* Weights & Biases (via custom handlers)

## Memory and State Management
`langchain.memory`
* Maintains conversation history or agent memory.

### Types:
`ConversationBufferMemory`
`ConversationSummaryMemory`
`VectorStoreRetrieverMemory`