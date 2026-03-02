# FDA API 통신을 Pinecone 조회로 대체 구현 계획

현재 LangGraph 워크플로우 상에서 미국 FDA 자료를 실시간으로 `httpx`를 통해 가져오는 과정(`FdaClient`)에서 발생하는 심각한 시간 지연(Latency) 문제를 해결합니다. FDA 원본 및 전처리된 데이터가 임베딩 벡터와 함께 Pinecone 인덱스(`fda-drug-labels`)에 적재되어 있으므로, 이를 직접 조회(Vector Search 및 Metadata Filtering)하는 방식으로 아키텍처를 변경합니다.

## User Review Required

> [!WARNING]
> **Pinecone 및 임베딩 설정 확인 필요**
> 코드를 작성하기 전에 다음 사항이 준비되어 있는지 확인해 주세요.
> 1. `.env` 파일에 `PINECONE_API_KEY` (필요시 환경명) 가 설정되어 있는지 확인이 필요합니다.
> 2. 사용자 질문이나 증상 키워드를 벡터로 변환하여 Pinecone에 검색하기 위한 **임베딩 모델**(예: `text-embedding-3-small` 혹은 1024차원 모델)의 환경변수(`OPENAI_API_KEY`)가 준비되어 있는지 확인이 필요합니다. 
> 3. Pinecone index(`fda-drug-labels`) 내에 저장된 데이터의 **메타데이터 스키마**(예: `brand_name`, `generic_name`, `indications_and_usage` 등)가 어떻게 구성되어 있는지 명확해야 합니다.

---

## Proposed Changes

### 1. 의존성 추가
#### [MODIFY] [requirements.txt](file:///Users/eom/내%20드라이브/workspaces/drug_information/requirements.txt)
- `pinecone-client` 또는 `pinecone` 패키지 추가.
- `langchain-pinecone` (선택적: LangChain Pinecone 통합 객체를 사용할 경우) 패키지 추가.

### 2. Pinecone Client / Repository 추가 및 FdaClient 수정
Pinecone을 담당하는 클라이언트를 추가하고 기존 모듈을 대체합니다.

#### [NEW] [pinecone_client.py](file:///Users/eom/내%20드라이브/workspaces/drug_information/api_fastapi/infrastructure/pinecone_db/pinecone_client.py)
- Pinecone 연결 초기화 로직 구현.
- 주어진 텍스트(증상/성분명)를 OpenAI 임베딩을 이용해 벡터로 변환(`1024` 차원).
- 텍스트 검색을 대체할 Pinecone `query` 및 `metadata` 필터(`$or`, `$and` 형태) 로직 래핑 함수 구현.

#### [MODIFY] [fda_client.py](file:///Users/eom/내%20드라이브/workspaces/drug_information/api_fastapi/infrastructure/external_api/fda_client.py)
기존 HTTP 기반 `fda.gov/drug/label.json` 호출을 Pinecone 쿼리로 재작성합니다.
- `search_by_name`: 제품명 기반 메타데이터 필터링으로 Pinecone에서 데이터 fetch.
- `get_ingredients_by_symptoms`: 증상 키워드를 임베딩하여 벡터 유사도 검색 수행 후, 메타데이터에 있는 성분명 반환 및 빈도 집계.
- `get_warnings_by_ingredient`, `get_otc_products_by_ingredient` 등: 성분명(메타데이터) 필터를 이용한 조회 쿼리로 변환.

### 3. Use Case 및 LangGraph Node 조정
#### [MODIFY] [symptom_recommend.py](file:///Users/eom/내%20드라이브/workspaces/drug_information/api_fastapi/application/use_cases/symptom_recommend.py)
- 비동기 Http 호출(`asyncio.gather`)에 맞춰져 있던 파이프라인을 Pinecone 쿼리 응답 형태로 가공 로직 수정.
- Pinecone에서 받아오는 데이터 모델이 기존 FDA Json 스키마와 다를 경우, 도메인/유스케이스 로직 내 키값 매핑 적용.

#### [MODIFY] [nodes_v2.py](file:///Users/eom/내%20드라이브/workspaces/drug_information/api_fastapi/interfaces/agent/nodes_v2.py)
- FDA 클라이언트 인스턴스 초기화 변경 및 응답 데이터 핸들링 부 수정.

---

## Verification Plan

### Automated Tests / Local Execution
1. 프로젝트 폴더 내 터미널에서 `uvicorn api_fastapi.main2:app --reload` 명령으로 FastAPI 서버 구동.
2. 아래 엔드포인트를 호출하며 로그에 찍히는 **[⏱ TIMING]** 소요 시간을 비교.
   - 제품 검색 테스트: GET `http://localhost:8001/web-search/Tylenol`
   - 증상 검색 테스트(스마트 서치): GET `http://localhost:8001/smart-search?q=두통과 미열이 있어`
3. 기존에는 수십 초 걸리던(FDA API 한계) `retrieve_fda_node` 실행 시간이 Pinecone 검색을 통해 1~2초 내외로 단축되었는지 터미널에서 확인.

### Manual Verification
- 웹 브라우저 또는 CLI에서 테스트 후 결과 내용의 누락이 없는지(기존 FDA에서 주던 Active ingredient, Warnings, Indications 등의 텍스트가 정확히 노출되는지) 확인합니다.
