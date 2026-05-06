# LangChain 快速入门

## 什么是 LangChain

LangChain 是一个用于构建 LLM 应用的框架，提供了标准化的组件接口。

## 核心概念

### Model（模型）

LangChain 支持多种 LLM 提供商：

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4", temperature=0.7)
response = llm.invoke("Hello, world!")
```

### Prompt（提示词）

使用 PromptTemplate 构建动态提示：

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate.from_template(
    "请用{language}解释{concept}的概念"
)
formatted = prompt.invoke({"language": "中文", "concept": "闭包"})
```

### Chain（链）

将多个组件串联成工作流：

```python
from langchain_core.output_parsers import StrOutputParser

chain = prompt | llm | StrOutputParser()
result = chain.invoke({"language": "Python", "concept": "装饰器"})
```

## 常用组件

| 组件 | 说明 |
|------|------|
| Chat Models | 对话模型 |
| Document Loaders | 文档加载器 |
| Vector Stores | 向量存储 |
| Tools | 工具调用 |

## RAG 应用示例

```python
from langchain_community.document_loaders import TextLoader
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings

# 加载文档
loader = TextLoader("guide.txt")
documents = loader.load()

# 创建向量存储
vectorstore = Chroma.from_documents(
    documents, OpenAIEmbeddings()
)

# 检索并生成
retriever = vectorstore.as_retriever()
```
