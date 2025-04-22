> LangChain은 LLM을 단순한 응답 생성 도구가 아닌, <br> 복합적인 작업을 수행하는 시스템의 핵심 구성 요소로 활용할 수 있도록 돕는 프레임워크입니다. <br> LLM을 중심으로 다양한 프롬프트, 외부 도구 등을 연결하여, 멀티스텝 형태의 AI 흐름을 구성하는 것이 LangChain의 주된 역할입니다.<br><br> 본 문서에서는 Leafresh 서비스 내에 존재하는 4개의 AI 기능별로 LangChain 기반 멀티스텝 구조 도입의 타당성을 검토하고, <br>어떤 구조가 적합하며 실제로 어떻게 구현 가능한지를 분석합니다.

<br>

## 🌿 목차 
1. [챌린지 이미지 인증 모델](#1️⃣-챌린지-이미지-인증-모델)
2. [사용자 맞춤형 챌린지 추천 챗봇](#2️⃣-사용자-맞춤형-챌린지-추천-챗봇)
3. [무분별한 챌린지 생성 검열 모델](#3️⃣-무분별한-챌린지-생성-검열-모델)
4. [사용자 참여 기반 주간 피드백 생성 모델](#4️⃣-사용자-참여-기반-주간-피드백-생성-모델)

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

✅ (MVP) Vertex AI SDK - Gemini-1.5-Pro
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

✅ (자체 서빙) LLaVA-13B (vLLM) 전환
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

✅ 프롬프트 정의 + 체인 구성 + 실행 과정 예시 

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

- ✳️ 프롬프트 자동 분기 처리  
     - 개인/단체 유형에 따라 사전 정의된 프롬프트 템플릿을 자동으로 선택하여 구성  
- 🔁 프롬프트 재사용성과 구조 확장성 확보  
     - 새로운 챌린지 유형이 추가되더라도 템플릿만 추가하면 손쉽게 대응 가능  
- 🎯 답변 정확도 향상 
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

### 2.1. LangChain이나 유사 프레임워크를 활용하여 설계한 AI 추론 흐름도 (체인의 각 단계와 작동 방식 설명)

```mermaid
graph LR
    A["사용자 입력\n(거주 환경, 직군, 카테고리)"] --> B["프롬프트 템플릿 생성"]
    B --> C["LLM 호출\n(카테고리 기반 추천)"]
    C --> D["추천 결과 생성\n(3개 챌린지)"]
    D --> E["Output Guardrails 필터링"]
    E --> F["최종 응답 반환"]
```

 - 다이어그램 설명

 | **A** | 사용자가 /select-category에 요청 전송              |
 | ----- | ----------------------------------------- |
 | B     | 입력값을 기반으로 미리 설계된 프롬프트 템플릿을 구성             |
 | C     | 해당 템플릿을 LLM에게 전달하여 추천을 생성                 |
 | D     | 추천된 챌린지 리스트 (예: 텀블러 사용, 장바구니 지참 등)가 생성    |
 | E     | Output Guardrails를 통해 무의미하거나 부적절한 응답을 필터링 |
 | F     | 최종적으로 클라이언트에 JSON 형식으로 응답을 전달             |

### 2.2. 체인 내에서 사용된 도구나 외부 리소스

| 구성요소           | *도구/리소스*                                  | 사용방              | 설명                                       |
| -------------- | ----------------------------------------- | ---------------- | ---------------------------------------- |
| **프롬프트 템플릿 구** | LangChain.PromptTemplate *(또는 자체 문자열 처리)* | 사용자 입력값을 템플릿화    | 예: "사용자는 {category}에 관심이 있습니다. 추천해 주세요." |
| **LLM 호출**     | LLM API (Gemini, Mistral 등)               | LLM 모델에게 프롬프트 전달 | 카테고리에 따라 정형화된 챌린지를 자연어로 생성               |
| **출력 필터링**     | Output Guardrails *(직접 구현 또는 외부 패키지 가능)*  | 생성된 응답 후처리       | 금칙어, 무의미 답변 필터링 (예: “잘 모르겠어요” 제거)        |
| 외부 검색 및 도구      | 없음                                         | N/A              | N/A                                      |

### 2.3. 실제 구현한 코드의 일부

```python
%%writefile chatbot_app_Mistral.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from llm_model_Mistral_7B_Instruct_v3 import get_llm_response
import json

app = FastAPI()

class CategoryRequest(BaseModel):
    userId: int
    category: str
    location: str
    work_type: str

@app.post("/chatbot/select-category")
def select_category(req: CategoryRequest):
    prompt = f"""
    {req.location} 환경에 있는 {req.work_type} 사용자가 {req.category}를 실천할 때,
    절대적으로 환경에 도움되는 챌린지를 아래 JSON 형식으로 3가지 추천해줘.

    **오직 순수한 JSON만 출력하세요. 마크다운 코드블럭(````json`)이나 설명 없이, 아래 형식을 그대로 사용하세요.**

    {{
        "status": 200,
        "message": "성공!",
        "data": {{
            "recommand": "설명 텍스트",
            "challenges": [
                {{"title": "...", "description": "..."}}
            ]
        }}
    }}
    """
    return get_llm_response(prompt)
```
### 2.4. 체인을 도입하지 않은 이유
	1. 해당 LLM은 선호 카테고리에 따라 정형화된 챌린지 목록만 추천하면 되는 구조입니다.
	   • 이 Task는 복잡한 추론이 아닌 정해진 범위 내에서 생성되므로 별도 문서 검색(RAG) 또는 다단계 체인의 이점이 없음.
	   • 체인을 구성하면 부가 처리 단계가 추가되어 불필요한 지연이 발생할 수 있음.
	2.단순 프롬프트 기반 설계만으로도 충분한 성능 확보 가능.
	3.Output_Guardrails만으로도 응답 품질과 안전성 관리가 가능하다고 판단.

<br>
<br>
<br>

## 3️⃣ 무분별한 챌린지 생성 검열 모델


<br>
<br>
<br>

## 4️⃣ 사용자 참여 기반 주간 피드백 생성 모델


<br>
<br>
<br>



