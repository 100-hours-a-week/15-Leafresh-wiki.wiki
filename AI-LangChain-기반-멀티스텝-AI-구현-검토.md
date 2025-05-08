> LangChain은 LLM을 단순한 응답 생성 도구가 아닌, <br> 복합적인 작업을 수행하는 시스템의 핵심 구성 요소로 활용할 수 있도록 돕는 프레임워크입니다. <br> LLM을 중심으로 다양한 프롬프트, 외부 도구 등을 연결하여, 멀티스텝 형태의 AI 흐름을 구성하는 것이 LangChain의 주된 역할입니다.<br><br> 본 문서에서는 Leafresh 서비스 내에 존재하는 4개의 AI 모델 중 2개의 모델에 대해서 <br> LangChain 구조를 도입하여 타당성을 검토하고, 실제로 어떻게 구현 가능한지 분석합니다.

<br>
<br>

## 1️⃣ 챌린지 이미지 인증 모델

### 1.1. LangChain 기반 AI 추론 흐름

- Leafresh의 '챌린지 이미지 인증 모델'은 사용자가 업로드한 인증 이미지를 분석하여 해당 챌린지의 조건을 충족했는지를 판단
- 챌린지는 개인 챌린지와 단체 챌린지로 구성되며, 각각의 유형에 맞는 프롬프트 분기 처리가 필요함

     - 개인 챌린지
          - 사전에 정의된 약 14개의 챌린지로 구성 + 매일 2개씩 순차적으로 제공됨 
          - -> 고정된 프롬프트 템플릿을 통해 자동 선택
     - 단체 챌린지
          - 사용자가 생성하며, 9개의 카테고리 중 하나에 속함 
          - -> 카테고리별로 프롬프트를 적용하여 부분 맞춤형 템플릿으로 처리

- 이를 위해 LangChain의 `MultiPromptChain`을 사용하여 챌린지 유형(개인/단체) 및 카테고리에 따라 프롬프트를 자동 선택하도록 구성
- 이후, 선택된 프롬프트에 해당 챌린지의 조건과 인증 이미지를 입력하여 'LLaVA-13B 모델'을 통해 조건 충족 여부를 판단하는 응답을 생성하는 체인으로 설계

```mermaid
graph LR
    A[인증 이미지 제출] --> B[챌린지 유형 확인 : 개인 / 단체]
    B --> C[LangChain : MultiPromptChain]
    C --> D[개인 : 고정 프롬프트 중 선택, 단체 : 카테고리 기반 프롬프트 중 선택]
    D --> E[선택된 프롬프트에 챌린지 조건 삽입]
    E --> F[vLLM이 이미지 + 조건 -> 응답 생성]
```

### 1.2. 사용된 외부 리소스 및 도구

요소 | 역할 및 사용 목적
-- | --
LangChain 프레임워크 | - 챌린지 유형(개인/단체)에 따라 프롬프트를 자동 분기 처리하기 위해 사용 <br /> - `MultiPromptChain`과 `PromptTemplate`을 활용하여 프롬프트 흐름을 체계화
LLaVA-13B (vLLM) | - 이미지와 텍스트 프롬프트를 함께 입력받는 멀티모달 LLM <br /> - 사용자의 인증 이미지가 챌린지 조건을 충족하는지 판단하는 역할 수행
FastAPI | - BE로부터 이미지와 챌린지 유형 등의 입력을 받아 AI 추론을 수행 <br /> - 결과를 다시 BE로 반환하는 내부 API 서버
챌린지 메타데이터 | 사용자 ID, 챌린지 고유 ID, 챌린지 유형(개인/단체), 카테고리 정보 -> LangChain 체인 구성 시 전달하기 위해 사용
Cloud Storage (AWS S3) | - 사용자가 업로드한 인증 이미지를 저장하고, 모델이 접근 가능한 URL 형태로 변환 <br /> - 추론시 모델 입력으로 해당 이미지 URL을 사용

<br>

### 1.3. 실제 구현 코드 (예시)
<pre>
아래는 LangChain의 `MultiPromptChain`을 기반으로, 개인/단체 챌린지 유형에 따라 적절한 프롬프트를 자동으로 선택하고,
vLLM으로 응답을 생성하는 흐름을 단순화하여 나타낸 코드 예시입니다.
</pre>

1.3.1. (MVP) Vertex AI SDK - Gemini-1.5-Pro
> LangChain에서 직접 Vertex AI를 지원하지 않아서 Custom LLM Wrapper를 만들어서 사용 가능

- Gemini 1.5 기준 CustomLLM 연동 예시 구조

```Python
from langchain_core.language_models import LLM
from typing import List
from vertexai.preview.generative_models import GenerativeModel

class GeminiLLM(LLM):
    def __init__(self, model_name="gemini-1.5-pro", temperature=0.2):
        self.model = GenerativeModel(model_name)
        self.temperature = temperature
        self.image_url = None  # 이미지 바인딩용

    def _call(self, prompt: str, stop: List[str] = None) -> str:
        parts = [prompt]
        if self.image_url:
            parts.append(
                Part.from_uri(self.image_url, mime_type="image/jpeg")
            )
        response = self.model.generate_content(parts)
        return response.text

    @property
    def _llm_type(self) -> str:
        return "vertex-gemini"

    def bind_image(self, image_url: str):
        self.image_url = image_url
        return self
```

1.3.2. (자체 서빙) LLaVA-13B (vLLM) 전환
> LLaVA-13B는 멀티모달 모델로 LangChain에서 직접 지원하지 않기 때문에, Custom LLM Wrapper를 구현하여 LangChain에 연동 가능

- LLaVA-13B 기준 CustomLLM 연동 예시 구조

```Python
class LLaVACustomLLM(LLM):
    def _call(self, prompt: str, stop: List[str] = None) -> str:
        import requests
        response = requests.post(
            "http://your-vllm-api/predict",
            json={"prompt": prompt, "image_url": self.image_url}
        )
        return response.json()["result"]

    @property
    def _llm_type(self) -> str:
        return "llava-custom"

    def bind_image(self, image_url: str):
        self.image_url = image_url
        return self
```

1.3.3. 프롬프트 정의 + 체인 구성 + 실행 과정 예시 

```Python
from langchain.prompts import PromptTemplate
from langchain.chains.router import MultiPromptChain

# 개인 챌린지 템플릿
personal_template = PromptTemplate.from_template("""
[개인 챌린지] {challenge_name}  
이미지 설명: {caption}  
→ 이 이미지가 해당 챌린지를 충족하는지 판단해주세요.
""")

# 단체 챌린지 템플릿
group_template = PromptTemplate.from_template("""
[단체 챌린지] 카테고리: {category}  
사용자 목표: {user_goal}  
이미지 설명: {caption}  
→ 위 조건을 만족하는지 판단하고, 간단한 이유와 함께 '적합/부적합'으로 답변해주세요.
""")

# 프롬프트 분기
prompt_infos = [
    {
        "name": "personal",
        "description": "개인 챌린지",
        "prompt_template": personal_template
    },
    {
        "name": "group",
        "description": "단체 챌린지",
        "prompt_template": group_template
    }
]

# LLM 연결
llm = GeminiLLM()       # Gemini-1.5-Pro API의 경우
llm = LLaVACustomLLM()  # LLaVA-13B 모델의 경우

# 체인 구성
multi_chain = MultiPromptChain.from_prompts(llm=llm, prompt_infos=prompt_infos)

# 실행
response = multi_chain.run({
    "challenge_name": "텀블러 사용",
    "category": "친환경 소비",
    "user_goal": "텀블러에 음료를 받아오는 사진",
    "caption": "텀블러를 손에 들고 있는 모습"
})
print(response)
```

<br>

### 1.4. 체인을 도입한 이유 및 서비스 연관성

Leafresh의 ‘챌린지 이미지 인증 모델’은 사용자가 업로드한 인증 이미지에 대해  
해당 챌린지가 요구하는 조건을 만족하는지를 자동으로 판별하는 과정을 포함한다.  
이 과정에서 챌린지 유형(개인/단체)에 따라 프롬프트 형태와 요구되는 조건이 서로 다르기 때문에,  
단순한 단일 프롬프트 호출 구조로는 이를 유연하게 처리하기 어렵다.

이를 해결하기 위해 LangChain의 `MultiPromptChain`을 기반으로 멀티스텝 체인 구조를 설계 및 도입하였다.  
해당 구조는 다음과 같은 장점을 가진다:

1) 프롬프트 자동 분기 처리  
     - 개인/단체 유형에 따라 사전 정의된 프롬프트 템플릿을 자동으로 선택하여 구성  
2) 프롬프트 재사용성과 구조 확장성 확보  
     - 새로운 챌린지 유형이 추가되더라도 템플릿만 추가하면 손쉽게 대응 가능  
3) 답변 정확도 향상 
     - 각 챌린지 유형에 최적화된 프롬프트 제공으로 모델 응답의 명확성과 정밀도 개선  

이처럼 멀티스텝 체인 구조는 Leafresh의 핵심 서비스 기능인 이미지 인증 자동화에 있어 일관된 품질과 관리 효율성을 제공하며,  
챌린지 추천 챗봇, 주간 피드백 생성 모델 등 향후 확장될 AI 기능들과도  
프롬프트 중심의 체인 설계 방식을 공유함으로써 기술 일관성과 확장성을 동시에 확보할 수 있다.

결론적으로, LangChain 기반의 멀티스텝 체인 도입은 단순한 구조적 편의성을 넘어, <br />
서비스의 자동화 품질·확장성·일관성을 함께 강화하는 핵심적인 AI 설계 전략으로 작용하고 있다.

<br>
<br>
<br>

## 2️⃣ 사용자 맞춤형 챌린지 추천 챗봇

### 2.1. /ai/chatbot/recommendation/free-text

2.1.1. LangChain 기반 AI 추론 흐름

```mermaid
graph LR
    A["사용자 입력 (자연어 챌린지 희망 내용 + 지역/직군)"] --> B["임베딩 수행 (SentenceTransformer 등)"]
    B --> C["Qdrant 벡터 DB 검색 (임베딩 유사도 기반 검색)"]
    C --> D["LangChain 프롬프트 템플릿 적용"]
    D --> E["LLM 입력 생성 (Context + 사용자 질문 포함)"]
    E --> F["Mistral LLM 응답 생성 (챌린지 추천 JSON 생성)"]
    F --> G["Output Guardrails 필터링 (비속어/형식 오류 제거 등)"]
```

2.1.2. 다이어그램 설명

| 단계 | 설명 |
|------|------|
| **사용자 입력** | 사용자가 자연어로 챌린지 요청을 입력합니다.<br>예: “플라스틱을 줄이는 생활습관을 실천하고 싶어요” |
| **임베딩 수행** | 입력 문장을 SentenceTransformer 등을 사용해 벡터로 변환합니다. |
| **Qdrant 벡터 검색** | 변환된 벡터를 Qdrant에 쿼리하여 유사한 챌린지 문서를 검색합니다. |
| **LangChain 프롬프트 구성** | LangChain의 PromptTemplate을 사용해 context와 질문을 통합 프롬프트로 구성합니다. |
| **LLM 입력 생성** | 사용자 입력과 검색된 context를 하나의 LLM 입력 프롬프트로 완성합니다. |
| **LLM 응답 생성** | Mistral LLM이 context 기반으로 챌린지를 추천하고 JSON 형식으로 응답을 생성합니다. |
| **Output Guardrails** | 비속어, 형식 오류 등 부적절한 응답을 필터링하거나 수정합니다. |

<br>

### 2.2. 사용된 외부 리소스 및 도구

| **구성 요소**           | **도구 / 리소스**                                | **사용 방식**                                  | **설명**                                              |
|------------------------|--------------------------------------------------|------------------------------------------------|-------------------------------------------------------|
| **프롬프트 템플릿 구성** | `LangChain.PromptTemplate`                       | 사용자 입력을 프롬프트 템플릿으로 구성                   | LLM에 전달할 형식화된 질의 생성                                    |
| **문서 검색 (벡터 검색)** | `Qdrant`                | 사용자 입력 → 임베딩 → 벡터 유사도 기반 문서 검색        | 사용자의 맥락과 가장 유사한 챌린지 문서 검색                          |
| **임베딩 모델**          | `SentenceTransformerEmbeddings`               | 텍스트 → 벡터로 변환 (Vector DB 저장용)            | HuggingFace 기반 또는 사용자 정의 모델 사용 가능                     |
| **LLM (자체 모델)**     | `Mistral 7B`              | 사용자 입력 + 검색 Context를 기반으로 응답 생성        | FastAPI 등으로 서빙되는 자체 모델 활용                               |
| **LangChain 체인 구성** | `RetrievalQA`, `ConversationalRetrievalChain` 등 | 검색(Retriever) + 생성(LLM) 단계를 연결             | 문서 검색부터 LLM 호출까지 체이닝 구조 구성                          |
| **응답 검증 (출력 필터)**| `Guardrails`                       | JSON 구조 검증, 금칙어 필터링, 형식 오류 제거           | 프론트로 반환되는 응답의 안정성 확보 (title/description 보장)       |

<br>

### 2.3. 실제 구현 코드 (예시)
 - 설정된 구조는 LangChain의 RetrievalQA 체인 기반이며 “문서 검색(Retrieval) → 응답 생성(LLM)“을 연결한 구조입니다.

2.3.1. (자체서빙) Mistral-7B-Instruct-v0.3 전환

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from rag_chain import qa_chain
from llm_model_Mistral_7B_Instruct_v3 import get_llm_response
import json

app = FastAPI()

class CategoryRequest(BaseModel):
    location: Optional[str] = None
    workType: Optional[str] = None
    category: Optional[str] = None
class FreeTextRequest(BaseModel):
    location: Optional[str] = None
    workType: Optional[str] = None
    userMessage: Optional[str] = None

# 비-RAG 방식 챌린지 추천
@router.post("/ai/chatbot/recommendation/base-info")
def select_category(req: CategoryRequest):
    missing_fields = []
    # 필수 필드 검사
    if not req.location:
        missing_fields.append("location")
    if not req.workType:
        missing_fields.append("workType")
    if not req.category:
        missing_fields.append("category")

    if missing_fields:
        return JSONResponse(
            status_code=400,
            content={
                "status": 400,
                "message": "필수 입력값이 누락되었습니다.",
                "data": {
                    "invalidFields": missing_fields
                }
            }
        )

    # LLM 호출을 위한 prompt 구성
    prompt = base_prompt.format(
        location=req.location,
        workType=req.workType,
        category=req.category
    )
    try:
        response = get_llm_response(prompt)
        return response
    except HTTPException as http_err:
        raise http_err # 내부 HTTPException을 먼저 처리
    except Exception as e:
        return JSONResponse(
            status_code=502,
            content={
                "status": 502,
                "message": "AI 서버로부터 추천 결과를 받아오는 데 실패했습니다.",
                "data": None
            }
        )
```

<br> 

2.3.2. 프롬프트 정의 + 체인 구성 

```python
@router.post("/ai/chatbot/recommendation/free-text")
def freetext_rag(req: FreeTextRequest):
    missing_fields = []
    if not req.location:
        missing_fields.append("location")
    if not req.workType:
        missing_fields.append("workType")
    if not req.userMessage:
        missing_fields.append("userMessage")
    if missing_fields:
        return JSONResponse(
            status_code=400,
            content={
                "status": 400,
                "message": "필수 입력값이 누락되었습니다.",
                "data": {
                    "invalidFields": missing_fields
                }
            }
        )
    if len(req.userMessage.strip()) < 5:
        return JSONResponse(
            status_code=422,
            content={
                "status": 422,
                "message": "userMessage는 문자열이어야 하며, 최소 5자 이상의 문자열이어야 합니다.",
                "data": None
            }
        )
        
    message_lower = req.userMessage.lower()
    if not any(k in req.userMessage for k in ENV_KEYWORDS) or any(b in message_lower for b in BAD_WORDS):
        return {
            "status": 403,
            "message": "저는 친환경 챌린지를 추천해드리는 Leafresh 챗봇이에요! 환경 관련 질문을 해주시면 더 잘 도와드릴 수 있어요.",
            "data": None
        }
    # 필수 필드 검사
    try:
        docs = retriever.invoke(req.userMessage)
        print(f" 검색된 문서 수: {len(docs)}")
        for i, doc in enumerate(docs):
            print(f" [문서 {i+1}] {doc.page_content}")

        context_text = "\n".join([doc.page_content for doc in docs])

        # PromptTemplate의 input_variables에 맞춰 context와 query를 전달
        variables = {
            "context": context_text,
            "query": req.userMessage
        }
        
        # LLM 응답 결과
        rag_result = qa_chain.invoke(variables)

        raw_result = rag_result.get("text", "")
        match = re.search(r'{.*}', raw_result, re.DOTALL)
        if match:
            try:
                parsed = json.loads(match.group())
                if isinstance(parsed.get("challenges"), str):
                    parsed["challenges"] = json.loads(parsed["challenges"])
                return {
                    "status": 200,
                    "message": "성공!",
                    "data": parsed
                }
            except Exception as parse_err:
                return JSONResponse(
                    status_code=500,
                    content={
                        "status": 500,
                        "message": f"챌린지 추천 중 내부 오류가 발생했습니다. 잠시 후 다시 시도해주세요.{str(parse_err)}",
                        "data": None
                    }
                )
    except HTTPException as http_err:
        raise http_err  # 내부 HTTPException을 먼저 처리
    except Exception as e:
        return JSONResponse(
            status_code=502,
            content={
                "status": 502,
                "message": f"AI 서버로부터 추천 결과를 받아오는 데 실패했습니다.\n{str(e)}",
                "data": None
                }
        )
```

<br>

2.3.3. RetrievalQA 체인설정: Qdrant 검색기 + LangChain 프롬프트 + LLM 연결

```python
# LLM_chatbot_free_text_model.py
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate
from langchain_qdrant import Qdrant
from langchain_community.embeddings import SentenceTransformerEmbeddings
from qdrant_client import QdrantClient
from langchain_google_vertexai import VertexAI
from dotenv import load_dotenv
from langchain.output_parsers import StructuredOutputParser, ResponseSchema
import os

load_dotenv()

QDRANT_URL = os.getenv("QDRANT_URL")
QDRANT_API_KEY = os.getenv("QDRANT_API_KEY")
COLLECTION_NAME = os.getenv("QDRANT_COLLECTION_NAME")

qdrant_client = QdrantClient(url=QDRANT_URL, api_key=QDRANT_API_KEY)
embedding_model = SentenceTransformerEmbeddings(model_name="BAAI/bge-small-en-v1.5")

vectorstore = Qdrant(
    client=qdrant_client,
    collection_name=COLLECTION_NAME,
    embeddings=embedding_model
)

retriever = vectorstore.as_retriever(search_kwargs={"k": 3}) # 사용자 질문으로 부터 가장 유사한 3개 문서 검색

# RAG 방식 챌린지 추천을 위한 Output Parser 정의
rag_response_schemas = [
    ResponseSchema(name="recommend", description="추천 텍스트(예: '이런 챌린지를 추천합니다.')"),
    ResponseSchema(name="challenges", description="추천 챌린지 리스트, 각 항목은 title, description 포함")
]

# LangChain의 StructuredOutputParser를 사용하여 JSON 포맷을 정의
rag_parser = StructuredOutputParser.from_response_schemas(rag_response_schemas)

# JSON 포맷을 이스케이프 처리
escaped_format = rag_parser.get_format_instructions().replace("{", "{{").replace("}", "}}")

# RAG 방식 챌린지 추천을 위한 PromptTemplate 정의
custom_prompt = PromptTemplate(
    input_variables=["context", "query"],
    template=f"""
다음 문서를 반드시 참고하여 사용자에게 적절한 친환경 챌린지를 3개 추천해주세요.

문서:
{{context}}

요청:
{{query}}

JSON 포맷:
{escaped_format}
- challenges는 반드시 리스트([]) 형태로 출력하세요.
- 문자열 형태로 묶지 말고, 리스트 그대로 출력하세요.
"""
)

# LLM 초기화 (VertexAI)
llm = VertexAI(model_name="gemini-2.0-flash", temperature=0.7)

# LLMChain 체인 생성 (retriever는 app_router에서 별도 사용)
qa_chain = LLMChain(
    llm=llm,
    prompt=custom_prompt
)
```

<br>

### 2.4. LangChain을 도입한 이유 

1. 자유 입력에 대한 이해력 강화(Query Rewriting + Context Construction)
   - 사용자의 입력은 자연어 형태로 다양하게 들어오며, 키워드만으로는 정확한 의도 파악이 어려움
   - LangChain의 PromptTemplate, LLMChain, ConversationChain 등을 활용하여 입력을 재구성(Query Rewriting) 하거나 문맥(Context)을 명확히 구성함으로써 더 정밀한 LLM 추론 가능

2. RAG 구조에서 Retreival 단계 자동화
   - VectorDB에서 유사 챙인지를 검색하는 RAG(Retrieval-Augmented Generation) 패턴은 단순한 LLM 호출만으로는 불가능함
   - LangChain의 Retrieval1QA, VectorStoreRetriever, load_aq_chain 등을 활용해 사용자의 요청과 가장 관련 높은 챌린지 문서를 VectorDB에서 찾아냄

3. 멀티스텝 체인 구성으로 확장성 확보
    - LangChain을 사용하면, 챌린지 추천 외에도 인증사진 해석 결과 보정 등 다른 모듈과 체인 방식으로 확장 가능
    - 체인 기반 설계로 기능 추가 시 **모듈 간 의존도 낮고**, 유지보수 용이
4. LLM결과 일관성 확보 및 Guardrails 통합 용이
    - LLM 응답이 편향되거나 무관할 수 있는 경우를 대비 LangChain에 Guardrails 로직을 포함시켜 불건전 & 무의미 & 반복 추천 방지 가능  




<br>
<br>
<br>



