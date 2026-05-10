# Reference Implementation

Copy-pasteable end-to-end Simple RAG. Layer additional techniques (HyPE, reranking, hierarchical chunking, citation verification) on top of this scaffold.

```python
# pip install langchain langchain-openai langchain-community faiss-cpu pypdf
from langchain_community.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_community.vectorstores import FAISS
from langchain.prompts import ChatPromptTemplate
from langchain.schema.runnable import RunnablePassthrough
from langchain.schema.output_parser import StrOutputParser
import uuid

# 1. Load
docs = PyPDFLoader("annual_report.pdf").load()

# 2. Chunk — attach stable IDs and rich metadata for citation
splitter = RecursiveCharacterTextSplitter(chunk_size=800, chunk_overlap=120)
chunks = splitter.split_documents(docs)
for c in chunks:
    c.metadata["chunk_id"] = str(uuid.uuid4())[:8]
    # PyPDFLoader already populates `source` and `page`

# 3. Embed + store
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vectorstore = FAISS.from_documents(chunks, embeddings)
retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

# 4. Generate with a citation-enforcing prompt
prompt = ChatPromptTemplate.from_template("""
Answer the question using ONLY the context below. Cite each claim with [chunk_id].
If the context does not contain the answer, say "I don't know."

Context:
{context}

Question: {question}
""")

def format_context(docs):
    return "\n\n".join(f"[{d.metadata['chunk_id']}] {d.page_content}" for d in docs)

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
chain = (
    {"context": retriever | format_context, "question": RunnablePassthrough()}
    | prompt | llm | StrOutputParser()
)

print(chain.invoke("What was the revenue in Q3 2024?"))
```

This scaffold gives you stable chunk IDs and inline citation from day one — both prerequisites for everything in [citation.md](citation.md).
