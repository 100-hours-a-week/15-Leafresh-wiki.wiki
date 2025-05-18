> RAG는 Retrieval-Augmented Generation의 줄임말로,한마디로 “검색을 활용한 생성형 AI” 방식이다. <br>
> 이를 통해 사용자에게 보다 일관성 및 근거 있는 답변을 제공할 수 있다. <br>
> 따라서 본 서비스는 사용자의 지역, 직무, 관심사에 따라 맞춤형 친환경 챌린지를 추천하기 위해 RAG(Retrieval-Augmented Generation) 구조를 도입하였다.

<br>

## 사용자 맞춤형 챌린지 추천 챗봇

### 1. 팀 서비스 개요 및 외부 지식 활용 필요성 분석
> 해당 프로젝트에서 기획한 서비스는 사용자 맞춤형 친환경 챌린지 추천 챗봇으로, 두 가지 입력 방식이 존재한다.

1. `/ai/chatbot/recommendation/base-info` -> 정형 입력 기반(환경, 직군, 카테고리)
2. `/ai/chatbot/recommendation/free-text` -> 자유 자연어 입력 기반

#### 1.1. 외부 데이터 필요성 판단
  - `/ai/chatbot/recommendation/base-info`: 사전 정의된 챌린지 카테고리로 추천이 이뤄지므로 내부 프롬프트 기반 LLM 응답으로 충분하다고 판단
  - `/ai/chatbot/recommendation/free-text`: 사용자 의도가 다양하고 모호한 경우가 많으며, 기존 프롬프트 기반 응답만으로는 정확한 매칭이 어렵다고 판단
    -  따라서 해당 경로에는 RAG 구조 도입이 필요함
<br>

### 2. RAG 전체 데이터 흐름도 

```mermaid
graph LR
  A["challenge_docs.txt → embed_init.py 임베딩"] --> B["Qdrant 저장"]
  B --> C["사용자 입력 수신"]
  C --> D["qa_chain.run() → 문서 검색 + 프롬프트 조립"]
  D --> E["Mistral LLM 호출 → JSON 응답 반환"]
```

#### 2.1. 각 노드의 의미

| 단계 | 구성요소 | 설명 |
|------|-----------|------|
| A | `embed_init.py` + `Qdrant` | 문서 임베딩 생성 및 벡터 DB(Qdrant)에 저장 |
| B | `Qdrant Vector DB` | 문서 벡터 저장 완료 (collection: challenge-collection) |
| C | FastAPI + 사용자 입력 | 사용자의 자유 텍스트 입력 수신 |
| D | `LangChain` (`qa_chain.run()`) | 사용자 질문 기반으로 문서 검색 + 프롬프트 조합 |
| E | `Mistral LLM` (자체 호스팅) | 조합된 프롬프트로 응답 생성 → JSON 반환 |

<br>

### 3. 외부 지식 소스: Qdrant 벡터 DB

항목 | 설명
-- | --
소스 | .json 또는 .txt 파일 기반의 챌린지 설명 문서
저장 구조 | title, description 필드와 함께 문서를 SentenceTransformer로 임베딩
선택 이유 | 빠른 검색 속도, 필터링 가능, Docker 기반 로컬 운영 가능, LangChain과의 호환성 뛰어남


<br>

### 4. 검색 구현 및 모델 통합

#### 4.1. 임베딩 모델 성능 비교
> "메모리 모드"QdrantDB로 실험 진행하였음 <br>
> Qdrant에서 사용하는 벡터 유사도(HNSW + cosine/dot 등)는 동일하게 동작함. 즉, 검색 결과는 서버 모드와 같음
<br>

- 실행 코드

```python
import time
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_community.vectorstores import Qdrant
from langchain.schema import Document
from sentence_transformers.util import cos_sim
from sentence_transformers import SentenceTransformer
import pandas as pd

# 모델 리스트
embedding_models = [
    "all-MiniLM-L6-v2",
    "multi-qa-MiniLM-L6-cos-v1",
    "multi-qa-mpnet-base-dot-v1",
    "intfloat/e5-base-v2",
    "BAAI/bge-small-en-v1.5"
]

# 테스트 문서
texts = [
    "플라스틱을 줄이기 위해 텀블러를 사용하자.",
    "걷기나 자전거를 통해 탄소중립을 실천하자.",
    "에너지 절약을 위해 전등을 끄는 습관을 들이자.",
    "제로웨이스트 실천을 위해 다회용기를 사용하자.",
    "비건 식단을 통해 기후변화에 대응하자.",
]

# 사용자 질문
query = "앉아서 일하는 사무직이 환경을 위해 실천할 수 있는 챌린지는?"

# 결과 저장
results = []

# 실험 시작
for model_name in embedding_models:
    print(f"\n[모델] {model_name}")
    
    # 1. 임베딩 객체 생성 + 속도 측정
    start_time = time.time()
    embeddings = HuggingFaceEmbeddings(model_name=model_name)
    raw_model = SentenceTransformer(model_name)
    query_vec = raw_model.encode(query, convert_to_tensor=True)
    encode_time = time.time() - start_time

    # 2. Qdrant 벡터스토어 (메모리)
    qdrant = Qdrant.from_documents(
        documents=[Document(page_content=t) for t in texts],
        embedding=embeddings,
        collection_name="test-collection",
        location=":memory:"
    )

    # 3. RAG 검색
    retriever = qdrant.as_retriever(search_kwargs={"k": 3})
    docs = retriever.invoke(query)

    # 4. 유사도 계산
    sim_score = 0
    for doc in docs:
        doc_vec = raw_model.encode(doc.page_content, convert_to_tensor=True)
        sim_score += float(cos_sim(query_vec, doc_vec)[0][0])
    avg_sim = sim_score / len(docs)

    # 5. 결과 저장
    results.append({
        "모델명": model_name,
        "평균 유사도": round(avg_sim, 4),
        "임베딩 속도 (s)": round(encode_time, 4),
        "상대 성능": ""
    })

# 결과 정리
df = pd.DataFrame(results)
df["상대 성능"] = (
    df["평균 유사도"] / df["임베딩 속도 (s)"]
).apply(lambda x: round(x, 2))
df = df.sort_values(by="상대 성능", ascending=False)

import IPython
IPython.display.display(df)
```
<br>

- 실행 결과

<img width="850" alt="Image" src="https://github.com/user-attachments/assets/fae13586-7f2a-43e4-9b40-f88e49767f79" />

<br>

| Rank | Model Name                 | Avg. Similarity | Embedding Time (s) | Efficiency Score |
|------|----------------------------|------------------|---------------------|------------------|
| 1    | multi-qa-mpnet-base-dot-v1 | 0.8174           | 5.4485              | 0.15             |
| 2    | BAAI/bge-small-en-v1.5     | 0.8659           | 5.9381              | 0.15             |
| 3    | intfloat/e5-base-v2        | 0.8858           | 6.4884              | 0.14             |
| 4    | multi-qa-MiniLM-L6-cos-v1  | 0.7737           | 6.0615              | 0.13             |
| 5    | all-MiniLM-L6-v2           | 0.6824           | 7.0033              | 0.10             |

- 결론 요약
  - intfloat/e5-base-v2: 가장 높은 유사도(0.8858)이지만, 속도가 다소 느림
  - BAAI/bge-small-en-v1.5: 유사도(0.8659)도 높고 속도(5.93초)도 상대적으로 빠르며, 정확도-속도 균형이 가장 우수
  - all-MiniLM-L6-v2: 속도는 빠르지만 유사도가 낮아, 정밀한 추천에는 부적합
  - 따라서 RAG 기반 추천 시스템의 임베딩 모델로는 BAAI/bge-small-en-v1.5 선택 
<br>

#### 4.2. 임베딩 생성 및 인덱싱

```python
from langchain.document_loaders import TextLoader
from langchain.text_splitter import CharacterTextSplitter

documents = TextLoader("challenge_docs.txt").load()
splitter = CharacterTextSplitter(chunk_size=500, chunk_overlap=50)
docs = splitter.split_documents(documents)

embedding_fn = SentenceTransformerEmbeddings(model_name="BAAI/bge-small-en-v1.5")
vectorstore = Qdrant(
  collection_name="challenge-collection",
  embedding_function=embedding_fn,
  url="http://localhost:6333"
)

```
<br>

#### 4.3. LangChain 통합
>일부 코드를 발췌하였음

```python
%%writefile rag_chain.py

from langchain.prompts import PromptTemplate
from langchain.chains import RetrievalQA
from qdrant_client import QdrantClient
from langchain_community.vectorstores import Qdrant
from langchain.embeddings import SentenceTransformerEmbeddings
from llm_model_Mistral_7B_Instruct_v3 import get_llm_response
from langchain.llms.base import LLM
from transformers import AutoTokenizer, AutoModelForCausalLM, BitsAndBytesConfig
import torch

class MistralLLM(LLM):
    def __init__(self, model_id="mistralai/Mistral-7B-Instruct-v0.3"):
        bnb_config = BitsAndBytesConfig(
            load_in_8bit=True,
            llm_int8_enable_fp32_cpu_offload=True
        )
        self._tokenizer = AutoTokenizer.from_pretrained(model_id)
        self._model = AutoModelForCausalLM.from_pretrained(
            model_id,
            quantization_config=bnb_config,
            device_map="auto",
            trust_remote_code=True
        )
        if self._tokenizer.pad_token is None:
            self._tokenizer.pad_token = self._tokenizer.eos_token

    def _call(self, prompt, stop=None):
        inputs = self._tokenizer(prompt, return_tensors="pt", padding=True)
        inputs = {k: v.to(self._model.device) for k, v in inputs.items()}
        outputs = self._model.generate(
            **inputs,
            max_new_tokens=300,
            temperature=0.7,
            do_sample=True
        )
        return self._tokenizer.decode(outputs[0], skip_special_tokens=True)

    @property
    def _llm_type(self):
        return "mistral-local"

vectorstore = Qdrant(
    client=client,
    collection_name="challenge-collection",
    embedding_function=embedding_fn
)
retriever = vectorstore.as_retriever(search_kwargs={"k": 3}) # 참고할 문서 검색 개수

prompt = PromptTemplate(
    input_variables=["context", "question"],
    template="""
    {context}

    사용자 요청:
    {question}

    조건:
    - JSON 외 다른 설명 없이 출력
    - title과 description은 30자 이내
    - 아래 형식만 유지

    {
    "status": 200,
    "message": "성공!",
    "data": {
            "recommend": "...",
            "challenges": [
            {"title": "...", "description": "..."},
            {"title": "...", "description": "..."},
            {"title": "...", "description": "..."}
            ]
            }
    }
    """
)

llm = MistralLLM()
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    retriever=retriever,
    chain_type_kwargs={"prompt": prompt}
)

__all__ = ["qa_chain"]

```
- 프롬프트 템플릿 구성 전략
  - 입력에 따라 {context}와 {question} 변수에 값이 자동으로 삽입되는 구조
  - 해당 템플릿은 출력 형식을 강제하여 LLM이 JSON 외 다른 형식을 출력하지 않도록 유도
>LangChain의 RetrievalQA 체인은 사용자 질문을 받아 Qdrant 벡터DB로부터 의미적으로 유사한 문서(Context)를 검색한 후, 사전 정의된 PromptTemplate에 삽입하여 LLM에 전달합한다. 이 프롬프트는 JSON 형식으로만 출력되도록 강제하며, 출력 품질을 제어한다. 벡터 검색은 all-MiniLM-L6-v2 SentenceTransformer를 기반으로 하며, top-3 유사 문서를 검색하도록 설정되어 있다
- 추후 메타데이터 필터링이 필요하다면 아래와 같이 확장 가능함

```py
search_kwargs = {
    "k": 3,
    "filter": {"location": "도시", "category": "제로웨이스트"}
}
````
<br>

#### 4.4. 쿼리 예시
```markdown
사용자 입력:
"회사에서 앉아만 있으니 환경을 위해 뭘 하면 좋을까요?"

→ LangChain 내부 흐름:
1. 입력 문장 임베딩 수행 (SentenceTransformer)
2. Qdrant에서 의미 유사 문서 검색 (Top-3)
3. 검색된 문서 예시:
    - "실내에서 할 수 있는 친환경 활동 목록"
    - "사무직 직군을 위한 탄소 줄이기 습관"
    - "자전거 및 대중교통 출퇴근 장려 캠페인"

→ PromptTemplate 조합:
context = 검색된 문서 요약
question = "회사에서 앉아만 있으니 환경을 위해 뭘 하면 좋을까요?"
```

<br>

### 5. RAG 적용 전후의 예상 효과


#### 5.1. RAG 적용 전후 비교표

| 항목              | RAG 적용 전 (LLM 단독 응답)                             | RAG 적용 후 (검색 기반 응답)                                          |
|-------------------|----------------------------------------------------------|------------------------------------------------------------------------|
| **정확도**         | 일반적인 친환경 답변만 반복<br>→ "텀블러 사용" 등            | 문맥과 상황에 맞춘 정밀한 추천<br>→ "사무직 실내 스트레칭 챌린지" 등      |
| **정보 다양성**     | 학습 데이터 내 범위에 한정                                | 문서 기반으로 다양한 사례 제공 가능                                    |
| **업데이트 용이성** | 재학습 필요 → 비용/시간 소모                              | 문서만 교체/추가하면 즉시 반영 가능                                     |
| **응답 일관성**     | 동일 요청에도 응답이 자주 변동                             | 프롬프트에 context 삽입으로 일관성↑                                      |
| **유지보수**       | 모델 튜닝 및 재배포 필요                                   | 문서 관리 위주 유지보수 가능                                           |
| **설명 가능성**     | 왜 추천했는지 출처 불분명                                  | 참조한 문서(context)를 통해 출처 기반 응답 가능                           |
| **확장성**         | 서비스 확장 시 모델 업데이트 필요                         | 문서만 추가하면 새로운 상황도 대응 가능                                 |

#### 5.2. 실제 질문 예시 응답 비교

| 사용자 질문                           | 기존 방식 응답                          | RAG 방식 응답                                     |
|----------------------------------------|-----------------------------------------|---------------------------------------------------|
| "회사에서 환경을 위해 뭘 할 수 있을까?" | "텀블러 사용해 보세요"                   | "회사내 보내는 시간이 길다면 실내 일회용 컵 미사용을 추천드립니다" |
| "플라스틱 줄이는 방법 있을까요?"         | "플라스틱 줄이세요"                      | "일회용 컵 대신 텀블러 사용, 포장 간소화 제품 구매"        |


<br>

### 6. 서비스 목적과의 정합성
> 본 서비스는 사용자의 지역, 직무, 관심사에 따라 맞춤형 친환경 챌린지를 추천하는 것을 핵심 목표로 한다. 이를 위해 RAG(Retrieval-Augmented Generation) 구조를 도입함으로써 다음과 같은 이점을 달성할 수 있다.

| 요소             | 설명                                                                 |
|------------------|----------------------------------------------------------------------|
| **정확도 향상**     | 단순 프롬프트 추론보다 문서 기반으로 유사도 높은 챌린지를 추천하므로 상황 적합도가 높음         |
| **최신 챌린지 반영** | 문서만 교체하거나 추가하면 벡터 재임베딩만으로 최신 정보 반영 가능 (모델 재학습 불필요)          |
| **사용자 상황 반영** | 입력된 지역, 직무, 관심사 등을 바탕으로 가장 관련성 높은 문서가 선택되므로 개인화된 추천 가능   |
| **프롬프트 단순화** | 프롬프트에서 모든 로직을 처리하지 않아도 되며, context 기반 생성으로 LLM 부담이 줄어듦         |
| **설명 가능성 향상** | 추천 결과에 대한 근거(참조 문서 context)를 함께 제공할 수 있어 사용자 설득력/신뢰도 상승         |
| **운영 효율성**     | 문서 중심 업데이트만으로 시스템 유지보수가 가능하므로 반복적인 모델 튜닝 비용 감소               |
| **확장성**         | 새로운 챌린지나 도메인 추가 시 문서만 임베딩하면 되므로 서비스 확장에 유리     

 
<br>






