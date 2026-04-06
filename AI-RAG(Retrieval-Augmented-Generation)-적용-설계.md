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
> 기존 영어 기반 모델에서 벗어나 한국어 특화 Bi-Encoder 모델들을 비교 대상으로 선정하였으며,
> 검색 결과의 품질을 객관적으로 검증하기 위해 Cross-Encoder(bongsoo/kpf-cross-encoder-v1) 모델을 '심판'으로 활용하여 시멘틱 정확도를 측정함.
<br>

- 실행 코드
상세 실험 과정 및 원본 코드는 [[Google Colab 링크](https://colab.research.google.com/drive/169mV78CB6ukCpBKgLE3Mwud-jZDlD6jj?usp=sharing)]에서 확인 가능합니다.
```python
import time
import pandas as pd
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_community.vectorstores import Qdrant
from langchain.schema import Document
from sentence_transformers import CrossEncoder

# 1. 테스트 모델 리스트 (한국어 특화 및 다국어 모델)
embedding_models = [
    "jhgan/ko-sroberta-multitask",
    "snunlp/KR-SBERT-V40K-klueNLI-augSTS",
    "BAAI/bge-m3",
    "intfloat/multilingual-e5-large"
]

# 2. '심판' 모델 설정 (검색 결과의 의미론적 정확도 측정)
cross_encoder = CrossEncoder('bongsoo/kpf-cross-encoder-v1')

# 테스트 데이터 및 질문
texts = ["플라스틱을 줄이기 위해 텀블러를 사용하자.", "걷기나 자전거를 통해 탄소중립을 실천하자.", ...]
query = "앉아서 일하는 사무직이 환경을 위해 실천할 수 있는 챌린지는?"

results = []

for model_name in embedding_models:
    # A. 임베딩 및 검색 속도 측정
    start_time = time.time()
    embeddings = HuggingFaceEmbeddings(model_name=model_name)
    
    qdrant = Qdrant.from_documents(
        [Document(page_content=t) for t in texts],
        embeddings,
        location=":memory:"
    )
    
    retriever = qdrant.as_retriever(search_kwargs={"k": 3})
    docs = retriever.invoke(query)
    elapsed_time = time.time() - start_time

    # B. Cross-Encoder를 이용한 결과 품질 검증 (Semantic Accuracy)
    # 질문과 검색된 문서 쌍을 입력하여 정밀 점수 계산
    pairs = [[query, doc.page_content] for doc in docs]
    scores = cross_encoder.predict(pairs)
    avg_semantic_score = scores.mean()

    results.append({
        "모델명": model_name,
        "시멘틱 정확도": round(avg_semantic_score, 4),
        "소요 시간(s)": round(elapsed_time, 4),
        "효율성 점수": round(avg_semantic_score / elapsed_time, 2)
    })

# 결과 출력
df = pd.DataFrame(results).sort_values(by="효율성 점수", ascending=False)
display(df)
```
<br>

- 실행 결과

<p align="center">
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/15dfd803-771d-4349-9afd-0dc7dfe8f578"/>
</p>

<br>

Rank | Model Name | Semantic Accuracy (CE) | Embedding Time (s) | Relative Performance
-- | -- | -- | -- | --
1 | jhgan/ko-sroberta-multitask | 0.3979 | 3.1393 | 12.67
2 | snunlp/KR-SBERT-V40K-klueNLI-augSTS | 0.3958 | 3.1375 | 12.62
3 | distiluse-base-multilingual-cased-v1 | 0.2627 | 3.3008 | 7.96
4 | intfloat/multilingual-e5-large | 0.3958 | 6.2952 | 6.29
5 | BAAI/bge-m3 | 0.3124 | 7.3934 | 4.23

- 결론 요약
  - 최우수 모델 선정: **jhgan/ko-sroberta-multitask**가 시멘틱 정확도(0.3979)와 임베딩 속도(3.14초) 모두에서 가장 우수한 균형을 보임.
  - 한국어 성능 우위: 기존 e5나 bge 같은 다국어 모델보다 한국어 특화 모델인 ko-sroberta와 KR-SBERT가 훨씬 빠른 속도와 높은 효율성을 기록함.
  - 속도 차이: ko-sroberta는 bge-m3 대비 약 2.3배 빠른 임베딩 속도를 보여 실시간 추천 시스템에 가장 적합함.
  - 최종 결정: RAG 기반 추천 시스템의 임베딩 모델로 **jhgan/ko-sroberta-multitask**를 채택함.

<br>

#### 4.2. 임베딩 생성 및 인덱싱

```python
from langchain.document_loaders import TextLoader
from langchain.text_splitter import CharacterTextSplitter

documents = TextLoader("challenge_docs.txt").load()
splitter = CharacterTextSplitter(chunk_size=500, chunk_overlap=50)
docs = splitter.split_documents(documents)

embedding_fn = SentenceTransformerEmbeddings(model_name="jhgan/ko-sroberta-multitask")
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






