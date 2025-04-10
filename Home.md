네, 알겠습니다. 해당 GitHub 페이지의 내용을 한국어 실습 매뉴얼 형식으로 만들어 드리겠습니다. (C# 및 Python 관련 내용 포함)

---

## **Azure AI 검색 솔루션 만들기**

모든 조직은 의사 결정, 질문 답변, 효율적인 기능 수행을 위해 정보에 의존합니다. 대부분 조직의 문제는 정보 부족이 아니라, 정보가 저장된 방대한 양의 문서, 데이터베이스 및 기타 원본에서 정보를 찾고 추출하는 어려움입니다.

예를 들어, Margie's Travel은 전 세계 도시 여행 조직을 전문으로 하는 여행사라고 가정해 보겠습니다. 시간이 지남에 따라 이 회사는 브로셔와 같은 문서뿐만 아니라 고객이 제출한 호텔 리뷰 등 방대한 양의 정보를 축적했습니다. 이 데이터는 여행사 직원과 고객이 여행을 계획할 때 유용한 통찰력의 원천이지만, 데이터의 양이 방대하여 특정 고객 질문에 대한 관련 정보를 찾기 어려울 수 있습니다.

이 문제를 해결하기 위해 Margie's Travel은 Azure AI Search를 사용하여 문서를 인덱싱하고 AI 기술을 사용하여 강화함으로써 검색을 더 쉽게 만드는 솔루션을 구현할 수 있습니다.

### **이 과정의 리포지토리 복제**

이 실습을 진행하는 환경에 AI-102-AIEngineer 코드 리포지토리를 아직 복제하지 않았다면, 다음 단계에 따라 복제하십시오. 그렇지 않다면, 복제된 폴더를 Visual Studio Code에서 엽니다.

1.  Visual Studio Code를 시작합니다.
2.  팔레트(SHIFT+CTRL+P)를 열고 `Git: Clone` 명령을 실행하여 `https://github.com/MicrosoftLearning/AI-102-AIEngineer` 리포지토리를 로컬 폴더(어떤 폴더든 상관없음)에 복제합니다.
3.  리포지토리가 복제되면 Visual Studio Code에서 해당 폴더를 엽니다.
4.  리포지토리의 C# 코드 프로젝트를 지원하기 위한 추가 파일이 설치될 때까지 기다립니다.
    *   **참고:** 빌드 및 디버그에 필요한 자산을 추가하라는 메시지가 표시되면 **지금 안 함(Not Now)**을 선택합니다.

### **Azure 리소스 만들기**

Margie's Travel을 위해 만들 솔루션에는 Azure 구독에 다음 리소스가 필요합니다.

*   인덱싱 및 쿼리를 관리할 **Azure AI 검색(Azure AI Search)** 리소스.
*   검색 솔루션이 데이터 원본의 데이터를 AI 생성 인사이트로 강화하는 데 사용할 수 있는 기술을 제공하는 **Azure AI 서비스(Azure AI Services)** 리소스.
*   검색할 문서가 저장될 Blob 컨테이너가 있는 **스토리지 계정(Storage account)**.

**중요: Azure AI 검색 리소스와 Azure AI 서비스 리소스는 반드시 동일한 위치에 있어야 합니다!**

#### **Azure AI 검색 리소스 만들기**

1.  웹 브라우저에서 [https://portal.azure.com](https://portal.azure.com)의 Azure 포털을 열고, 구독과 연결된 Microsoft 계정으로 로그인합니다.
2.  **＋리소스 만들기(＋Create a resource)** 버튼을 선택하고, **search**를 검색한 다음, 다음 설정을 사용하여 **Azure AI 검색(Azure AI Search)** 리소스를 만듭니다.
    *   **구독(Subscription):** 사용 중인 Azure 구독
    *   **리소스 그룹(Resource group):** 새 리소스 그룹 만들기 (제한된 구독을 사용하는 경우 새 리소스 그룹을 만들 권한이 없을 수 있으므로 제공된 그룹 사용)
    *   **서비스 이름(Service name):** 고유한 이름 입력
    *   **위치(Location):** 위치 선택 - Azure AI 검색 리소스와 Azure AI 서비스 리소스는 동일한 위치에 있어야 함을 유의하세요.
    *   **가격 책정 계층(Pricing tier):** 기본(Basic)
3.  배포가 완료될 때까지 기다린 다음, 배포된 리소스로 이동합니다.
4.  Azure 포털에서 Azure AI 검색 리소스 블레이드의 **개요(Overview)** 페이지를 검토합니다. 여기서는 시각적 인터페이스를 사용하여 데이터 원본, 인덱스, 인덱서 및 기술 세트(skillsets)를 포함한 검색 솔루션의 다양한 구성 요소를 생성, 테스트, 관리 및 모니터링할 수 있습니다.

#### **Azure AI 서비스 리소스 만들기**

구독에 아직 없는 경우 Azure AI 서비스 리소스를 프로비저닝해야 합니다. 검색 솔루션은 이를 사용하여 데이터 저장소의 데이터를 AI 생성 인사이트로 강화합니다.

1.  Azure 포털의 홈 페이지로 돌아가서 **＋리소스 만들기(＋Create a resource)** 버튼을 선택하고, **Azure AI Services**를 검색한 다음, 다음 설정으로 **Azure AI 서비스(Azure AI Services)** 리소스를 만듭니다.
    *   **구독(Subscription):** 사용 중인 Azure 구독
    *   **리소스 그룹(Resource group):** Azure AI 검색 리소스와 동일한 리소스 그룹
    *   **지역(Region):** Azure AI 검색 리소스와 동일한 위치
    *   **이름(Name):** 고유한 이름 입력
    *   **가격 책정 계층(Pricing tier):** 표준 S0(Standard S0)
2.  필수 확인란을 선택하고 리소스를 만듭니다.
3.  배포가 완료될 때까지 기다린 다음 배포 세부 정보를 확인합니다.

#### **스토리지 계정 만들기**

1.  Azure 포털의 홈 페이지로 돌아가서 **＋리소스 만들기(＋Create a resource)** 버튼을 선택하고, **storage account**를 검색한 다음, 다음 설정으로 **스토리지 계정(Storage account)** 리소스를 만듭니다.
    *   **구독(Subscription):** 사용 중인 Azure 구독
    *   **리소스 그룹(Resource group):** *Azure AI 검색 및 Azure AI 서비스 리소스와 동일한 리소스 그룹*
    *   **스토리지 계정 이름(Storage account name):** 고유한 이름 입력
    *   **지역(Region):** 사용 가능한 지역 선택
    *   **성능(Performance):** 표준(Standard)
    *   **복제(Replication):** 로컬 중복 스토리지(LRS)
    *   **고급(Advanced)** 탭에서 **개별 컨테이너에 대한 익명 액세스 허용(Allow enabling anonymous access on individual containers)** 옆의 확인란을 선택합니다.
2.  배포가 완료될 때까지 기다린 다음, 배포된 리소스로 이동합니다.
3.  **개요(Overview)** 페이지에서 **구독 ID(Subscription ID)**를 확인합니다. 이는 스토리지 계정이 프로비저닝된 구독을 식별합니다.
4.  **액세스 키(Access keys)** 페이지에서 스토리지 계정에 대해 두 개의 키가 생성되었음을 확인합니다. 그런 다음 **키 표시(Show keys)**를 선택하여 키를 봅니다.
    *   **팁:** 스토리지 계정 블레이드를 열어 두십시오. 다음 절차에서 구독 ID와 키 중 하나가 필요합니다.

### **Azure Storage에 문서 업로드**

필요한 리소스가 준비되었으므로 이제 Azure Storage 계정에 일부 문서를 업로드할 수 있습니다.

1.  Visual Studio Code의 탐색기 창에서 `22-create-a-search-solution` 폴더를 확장하고 `UploadDocs.cmd`를 선택합니다.
2.  배치 파일을 편집하여 `YOUR_SUBSCRIPTION_ID`, `YOUR_AZURE_STORAGE_ACCOUNT_NAME`, `YOUR_AZURE_STORAGE_KEY` 자리 표시자를 이전에 만든 스토리지 계정에 해당하는 **구독 ID**, **Azure 스토리지 계정 이름**, **Azure 스토리지 계정 키** 값으로 바꿉니다.
3.  변경 사항을 저장한 다음, `22-create-a-search-solution` 폴더를 마우스 오른쪽 버튼으로 클릭하고 통합 터미널을 엽니다.
4.  다음 명령을 입력하여 Azure CLI를 사용하여 Azure 구독에 로그인합니다.

    ```bash
    az login
    ```

    웹 브라우저 탭이 열리고 Azure에 로그인하라는 메시지가 표시됩니다. 로그인한 다음 브라우저 탭을 닫고 Visual Studio Code로 돌아갑니다.

5.  다음 명령을 입력하여 배치 파일을 실행합니다. 이 명령은 스토리지 계정에 Blob 컨테이너를 만들고 `data` 폴더의 문서를 해당 컨테이너에 업로드합니다.

    ```bash
    UploadDocs
    ```

### **문서 인덱싱**

이제 문서가 준비되었으므로 인덱싱하여 검색 솔루션을 만들 수 있습니다.

1.  Azure 포털에서 Azure AI 검색 리소스로 이동합니다. 그런 다음 개요 페이지에서 **데이터 가져오기(Import data)**를 선택합니다.
2.  **데이터에 연결(Connect to your data)** 페이지의 **데이터 원본(Data Source)** 목록에서 **Azure Blob Storage**를 선택합니다. 그런 다음 다음 값으로 데이터 저장소 세부 정보를 완료합니다.
    *   **데이터 원본(Data Source):** Azure Blob Storage
    *   **데이터 원본 이름(Data source name):** `margies-data`
    *   **추출할 데이터(Data to extract):** 콘텐츠 및 메타데이터(Content and metadata)
    *   **구문 분석 모드(Parsing mode):** 기본값(Default)
    *   **연결 문자열(Connection string):** **기존 연결 선택(Choose an existing connection)**을 선택합니다. 그런 다음 스토리지 계정을 선택하고 마지막으로 `UploadDocs.cmd` 스크립트에 의해 생성된 `margies` 컨테이너를 선택합니다.
    *   **관리 ID 인증(Managed identity authentication):** 없음(None)
    *   **컨테이너 이름(Container name):** `margies`
    *   **Blob 폴더(Blob folder):** 비워 둡니다.
    *   **설명(Description):** Margie's Travel 웹 사이트의 브로셔 및 리뷰(Brochures and reviews in Margie's Travel web site.)
3.  다음 단계(인지 기술 추가)로 진행합니다.
4.  **Azure AI 서비스 연결(Attach Azure AI Services)** 섹션에서 Azure AI 서비스 리소스를 선택합니다.
5.  **강화 추가(Add enrichments)** 섹션에서:
    *   **기술 세트 이름(Skillset name)**을 `margies-skillset`으로 변경합니다.
    *   **OCR 사용 및 모든 텍스트를 merged_content 필드로 병합(Enable OCR and merge all text into merged_content field)** 옵션을 선택합니다.
    *   **원본 데이터 필드(Source data field)**가 `merged_content`로 설정되어 있는지 확인합니다.
    *   **강화 세분성 수준(Enrichment granularity level)**을 인덱싱되는 문서의 전체 내용으로 설정된 **원본 필드(Source field)**로 둡니다. 하지만 페이지나 문장과 같이 더 세분화된 수준에서 정보를 추출하도록 변경할 수 있음을 유의하십시오.
    *   다음과 같이 강화된 필드를 선택합니다.

        | 인지 기술(Cognitive Skill)           | 매개변수(Parameter) | 필드 이름(Field name) |
        | :--------------------------------- | :------------------ | :-------------------- |
        | 위치 이름 추출(Extract location names) |                     | `locations`           |
        | 핵심 구 추출(Extract key phrases)    |                     | `keyphrases`          |
        | 언어 감지(Detect language)          |                     | `language`            |
        | 이미지에서 태그 생성(Generate tags from images) |                     | `imageTags`           |
        | 이미지에서 캡션 생성(Generate captions from images) |                     | `imageCaption`        |
    *   선택 사항을 다시 확인합니다(나중에 변경하기 어려울 수 있음). 그런 다음 다음 단계(대상 인덱스 사용자 지정)로 진행합니다.
6.  **인덱스 이름(Index name)**을 `margies-index`로 변경합니다.
7.  **키(Key)**가 `metadata_storage_path`로 설정되어 있는지 확인하고 **제안자 이름(Suggester name)**은 비워두고 **검색 모드(Search mode)**는 기본값으로 둡니다.
8.  다른 모든 필드는 기본 설정으로 두고 인덱스 필드를 다음과 같이 변경합니다(**중요:** 전체 테이블을 보려면 오른쪽으로 스크롤해야 할 수 있음):

    | 필드 이름(Field name)             | 검색 가능(Retrievable) | 필터링 가능(Filterable) | 정렬 가능(Sortable) | 패싯 가능(Facetable) | 검색 가능(Searchable) |
    | :-------------------------------- | :--------------------- | :---------------------- | :------------------ | :------------------- | :-------------------- |
    | `metadata_storage_size`           | ✔                      | ✔                       | ✔                   |                      |                       |
    | `metadata_storage_last_modified`  | ✔                      | ✔                       | ✔                   |                      |                       |
    | `metadata_storage_name`           | ✔                      | ✔                       | ✔                   |                      | ✔                     |
    | `metadata_author`                 | ✔                      | ✔                       | ✔                   | ✔                    | ✔                     |
    | `locations`                       | ✔                      | ✔                       |                     |                      | ✔                     |
    | `keyphrases`                      | ✔                      | ✔                       |                     |                      | ✔                     |
    | `language`                        | ✔                      | ✔                       |                     |                      |                       |
    *(참고: imageTags, imageCaption 필드는 기본 설정 유지)*
    *   선택 사항을 다시 확인하고, 특히 각 필드에 대해 올바른 검색 가능, 필터링 가능, 정렬 가능, 패싯 가능, 검색 가능 옵션이 선택되었는지 주의 깊게 확인합니다(나중에 변경하기 어려울 수 있음). 그런 다음 다음 단계(인덱서 만들기)로 진행합니다.
9.  **인덱서 이름(Indexer name)**을 `margies-indexer`로 변경합니다.
10. **일정(Schedule)**을 **한 번(Once)**으로 둡니다.
11. **고급 옵션(Advanced options)**을 확장하고 **Base-64 인코딩 키(Base-64 encode keys)** 옵션이 선택되어 있는지 확인합니다(일반적으로 키를 인코딩하면 인덱스가 더 효율적임).
12. **제출(Submit)**을 선택하여 데이터 원본, 기술 세트, 인덱스 및 인덱서를 만듭니다. 인덱서는 자동으로 실행되며 다음을 수행하는 인덱싱 파이프라인을 실행합니다.
    *   데이터 원본에서 문서 메타데이터 필드 및 콘텐츠 추출
    *   추가 강화된 필드를 생성하기 위한 인지 기술 세트 실행
    *   추출된 필드를 인덱스에 매핑
13. Azure AI 검색 리소스의 개요 페이지 하단에서 **인덱서(Indexers)** 탭을 확인합니다. 새로 생성된 `margies-indexer`가 표시되어야 합니다. 몇 분 정도 기다린 후 **↻ 새로 고침(Refresh)**을 클릭하여 상태가 **성공(success)**으로 표시될 때까지 확인합니다.

### **인덱스 검색**

이제 인덱스가 있으므로 검색할 수 있습니다.

1.  Azure AI 검색 리소스의 개요 페이지 상단에서 **검색 탐색기(Search explorer)**를 선택합니다.
2.  검색 탐색기의 **쿼리 문자열(Query string)** 상자에 `*` (별표 하나)를 입력한 다음 **검색(Search)**을 선택합니다.
    *   이 쿼리는 인덱스의 모든 문서를 JSON 형식으로 검색합니다. 결과를 검토하고 각 문서의 필드를 확인합니다. 여기에는 문서 내용, 메타데이터 및 선택한 인지 기술에 의해 추출된 강화된 데이터가 포함됩니다.
3.  **보기(View)** 메뉴에서 **JSON 보기(JSON view)**를 선택하고 검색에 대한 JSON 요청이 다음과 같이 표시되는지 확인합니다.

    ```json
    {
      "search": "*"
    }
    ```

4.  JSON 요청을 수정하여 다음과 같이 `count` 매개변수를 포함합니다.

    ```json
    {
      "search": "*",
      "count": true
    }
    ```

    수정된 검색을 제출합니다. 이번에는 결과 상단에 검색에서 반환된 문서 수를 나타내는 `@odata.count` 필드가 포함됩니다.

5.  다음 쿼리를 시도해 보십시오.

    ```json
    {
      "search": "*",
      "count": true,
      "select": "metadata_storage_name,metadata_author,locations"
    }
    ```

    이번에는 결과에 파일 이름, 작성자 및 문서 내용에 언급된 모든 위치만 포함됩니다. 파일 이름과 작성자는 원본 문서에서 추출된 `metadata_storage_name` 및 `metadata_author` 필드에 있습니다. `locations` 필드는 인지 기술에 의해 생성되었습니다.

6.  이제 다음 쿼리 문자열을 시도해 보십시오.

    ```json
    {
      "search": "New York",
      "count": true,
      "select": "metadata_storage_name,keyphrases"
    }
    ```

    이 검색은 검색 가능한 필드 중 하나에서 "New York"을 언급하는 문서를 찾고 문서의 파일 이름과 핵심 구를 반환합니다.

7.  마지막으로 한 번 더 쿼리해 보겠습니다.

    ```json
    {
      "search": "New York",
      "count": true,
      "select": "metadata_storage_name",
      "filter": "metadata_author eq 'Reviewer'"
    }
    ```

    이 쿼리는 "New York"을 언급하는 `Reviewer`가 작성한 모든 문서의 파일 이름을 반환합니다.

### **검색 구성 요소 정의 탐색 및 수정**

검색 솔루션의 구성 요소는 JSON 정의를 기반으로 하며, Azure 포털에서 보고 편집할 수 있습니다.

포털을 사용하여 검색 솔루션을 만들고 수정할 수 있지만, 검색 개체를 JSON으로 정의하고 Azure AI 서비스 REST 인터페이스를 사용하여 만들고 수정하는 것이 종종 바람직합니다.

#### **Azure AI 검색 리소스의 엔드포인트 및 키 가져오기**

1.  Azure 포털에서 Azure AI 검색 리소스의 **개요(Overview)** 페이지로 돌아갑니다. 페이지 상단 섹션에서 리소스의 **Url**(예: `https://resource_name.search.windows.net`)을 찾아 클립보드에 복사합니다.
2.  Visual Studio Code의 탐색기 창에서 `22-create-a-search-solution` 폴더와 해당 하위 폴더인 `modify-search`를 확장하고 `modify-search.cmd`를 선택하여 엽니다. 이 스크립트 파일을 사용하여 Azure AI 서비스 REST 인터페이스에 JSON을 제출하는 cURL 명령을 실행합니다.
3.  `modify-search.cmd`에서 `YOUR_SEARCH_URL` 자리 표시자를 클립보드에 복사한 URL로 바꿉니다.
4.  Azure 포털에서 Azure AI 검색 리소스의 **키(Keys)** 페이지를 확인하고 **기본 관리자 키(Primary admin key)**를 클립보드에 복사합니다.
5.  Visual Studio Code에서 `YOUR_ADMIN_KEY` 자리 표시자를 클립보드에 복사한 키로 바꿉니다.
6.  `modify-search.cmd`에 변경 사항을 저장합니다(아직 실행하지 마십시오!).

#### **기술 세트 검토 및 수정**

1.  Visual Studio Code의 `modify-search` 폴더에서 `skillset.json`을 엽니다. 이는 `margies-skillset`에 대한 JSON 정의를 보여줍니다.
2.  기술 세트 정의 상단에서 Azure AI 서비스 리소스를 기술 세트에 연결하는 데 사용되는 `cognitiveServices` 개체를 확인합니다.
3.  Azure 포털에서 Azure AI **서비스** 리소스(Azure AI 검색 리소스 아님!)를 열고 해당 **키(Keys)** 페이지를 봅니다. 그런 다음 **키 1(Key 1)**을 클립보드에 복사합니다.
4.  Visual Studio Code의 `skillset.json`에서 `YOUR_COGNITIVE_SERVICES_KEY` 자리 표시자를 클립보드에 복사한 Azure AI 서비스 키로 바꿉니다.
5.  JSON 파일을 스크롤하여 Azure 포털의 Azure AI 검색 사용자 인터페이스를 사용하여 만든 기술에 대한 정의가 포함되어 있는지 확인합니다. 기술 목록 하단에 다음 정의를 가진 추가 기술이 추가되었습니다.

    ```json
    {
        "@odata.type": "#Microsoft.Skills.Text.V3.SentimentSkill",
        "defaultLanguageCode": "en",
        "name": "get-sentiment",
        "description": "New skill to evaluate sentiment",
        "context": "/document",
        "inputs": [
            {
                "name": "text",
                "source": "/document/merged_content"
            },
            {
                "name": "languageCode",
                "source": "/document/language"
            }
        ],
        "outputs": [
            {
                "name": "sentiment",
                "targetName": "sentimentLabel"
            }
        ]
    }
    ```

    새 기술의 이름은 `get-sentiment`이며, 문서의 각 문서 수준에 대해 인덱싱되는 문서의 `merged_content` 필드(원본 콘텐츠 및 콘텐츠의 이미지에서 추출된 텍스트 포함)에서 찾은 텍스트를 평가합니다. 문서의 추출된 언어(기본값은 영어)를 사용하고 콘텐츠의 감성에 대한 레이블을 평가합니다. 감성 레이블 값은 "positive", "negative", "neutral" 또는 "mixed"일 수 있습니다. 이 레이블은 `sentimentLabel`이라는 새 필드로 출력됩니다.

6.  `skillset.json`에 변경한 내용을 저장합니다.

#### **인덱스 검토 및 수정**

1.  Visual Studio Code의 `modify-search` 폴더에서 `index.json`을 엽니다. 이는 `margies-index`에 대한 JSON 정의를 보여줍니다.
2.  인덱스를 스크롤하여 필드 정의를 봅니다. 일부 필드는 원본 문서의 메타데이터 및 콘텐츠를 기반으로 하고, 다른 필드는 기술 세트의 기술 결과입니다.
3.  Azure 포털에서 정의한 필드 목록 끝에 다음 두 개의 추가 필드가 추가되었음을 확인합니다.

    ```json
    {
        "name": "sentiment",
        "type": "Edm.String",
        "facetable": false,
        "filterable": true,
        "retrievable": true,
        "sortable": true
    },
    {
        "name": "url",
        "type": "Edm.String",
        "facetable": false,
        "filterable": true,
        "retrievable": true,
        "searchable": false,
        "sortable": false
    }
    ```

    `sentiment` 필드는 기술 세트에 추가된 `get-sentiment` 기술의 출력을 추가하는 데 사용됩니다. `url` 필드는 데이터 원본에서 추출된 `metadata_storage_path` 값을 기반으로 각 인덱싱된 문서의 URL을 인덱스에 추가하는 데 사용됩니다. 인덱스에는 이미 `metadata_storage_path` 필드가 포함되어 있지만 인덱스 키로 사용되고 Base-64로 인코딩되어 키로서는 효율적이지만 클라이언트 애플리케이션이 실제 URL 값을 필드로 사용하려면 디코딩해야 합니다. 인코딩되지 않은 값에 대한 두 번째 필드를 추가하면 이 문제가 해결됩니다.

#### **인덱서 검토 및 수정**

1.  Visual Studio Code의 `modify-search` 폴더에서 `indexer.json`을 엽니다. 이는 `margies-indexer`에 대한 JSON 정의를 보여줍니다. 이는 문서 내용 및 메타데이터에서 추출된 필드(`fieldMappings` 섹션)와 기술 세트의 기술에 의해 추출된 값(`outputFieldMappings` 섹션)을 인덱스의 필드에 매핑합니다.
2.  `fieldMappings` 목록에서 `metadata_storage_path` 값을 Base-64 인코딩된 키 필드에 매핑하는 것을 확인합니다. 이는 Azure 포털에서 `metadata_storage_path`를 키로 할당하고 키 인코딩 옵션을 선택했을 때 생성되었습니다. 또한 새 매핑은 동일한 값을 Base-64 인코딩 없이 `url` 필드에 명시적으로 매핑합니다.

    ```json
    {
        "sourceFieldName" : "metadata_storage_path",
        "targetFieldName" : "url"
    }
    ```

    원본 문서의 다른 모든 메타데이터 및 콘텐츠 필드는 인덱스의 동일한 이름의 필드에 암시적으로 매핑됩니다.

3.  기술 세트의 기술 출력을 인덱스 필드에 매핑하는 `ouputFieldMappings` 섹션을 검토합니다. 대부분은 사용자 인터페이스에서 선택한 내용을 반영하지만, 감성 기술에 의해 추출된 `sentimentLabel` 값을 인덱스에 추가한 `sentiment` 필드에 매핑하기 위해 다음 매핑이 추가되었습니다.

    ```json
    {
        "sourceFieldName": "/document/sentimentLabel",
        "targetFieldName": "sentiment"
    }
    ```

#### **REST API를 사용하여 검색 솔루션 업데이트**

1.  `modify-search` 폴더를 마우스 오른쪽 버튼으로 클릭하고 통합 터미널을 엽니다.
2.  `modify-search` 폴더의 터미널 창에서 다음 명령을 입력하여 `modify-search.cmd` 스크립트를 실행합니다. 이 스크립트는 JSON 정의를 REST 인터페이스에 제출하고 인덱싱을 시작합니다.

    ```bash
    modify-search
    ```

3.  스크립트가 완료되면 Azure 포털에서 Azure AI 검색 리소스의 개요 페이지로 돌아가 **인덱서(Indexers)** 페이지를 봅니다. 주기적으로 **새로 고침(Refresh)**을 선택하여 인덱싱 작업의 진행 상황을 추적합니다. 완료하는 데 1분 정도 걸릴 수 있습니다.
    *   감성을 평가하기에는 너무 큰 일부 문서에 대한 경고가 있을 수 있습니다. 감성 분석은 종종 전체 문서보다는 페이지 또는 문장 수준에서 수행되지만, 이 시나리오에서는 대부분의 문서, 특히 호텔 리뷰는 유용한 문서 수준 감성 점수를 평가하기에 충분히 짧습니다.

#### **수정된 인덱스 쿼리**

1.  Azure AI 검색 리소스 블레이드 상단에서 **검색 탐색기(Search explorer)**를 선택합니다.
2.  검색 탐색기의 **쿼리 문자열(Query string)** 상자에 다음 JSON 쿼리를 제출합니다.

    ```json
    {
      "search": "London",
      "select": "url,sentiment,keyphrases",
      "filter": "metadata_author eq 'Reviewer' and sentiment eq 'positive'"
    }
    ```

    이 쿼리는 긍정적인 감성 레이블을 가진 `Reviewer`가 작성한 `London`을 언급하는 모든 문서의 `url`, `sentiment`, `keyphrases`를 검색합니다(즉, 런던을 언급하는 긍정적인 리뷰).

3.  검색 탐색기 페이지를 닫아 개요 페이지로 돌아갑니다.

### **검색 클라이언트 애플리케이션 만들기**

이제 유용한 인덱스가 있으므로 클라이언트 애플리케이션에서 사용할 수 있습니다. HTTP를 통해 JSON 형식으로 요청을 제출하고 응답을 수신하는 REST 인터페이스를 사용하거나, 선호하는 프로그래밍 언어용 소프트웨어 개발 키트(SDK)를 사용할 수 있습니다. 이 연습에서는 SDK를 사용합니다.

**참고:** C# 또는 Python용 SDK를 사용할 수 있습니다. 아래 단계에서 선호하는 언어에 맞는 작업을 수행하십시오.

#### **검색 리소스의 엔드포인트 및 키 가져오기**

1.  Azure 포털에서 Azure AI 검색 리소스의 **개요(Overview)** 페이지에서 `https://your_resource_name.search.windows.net`과 유사한 **Url** 값을 확인합니다. 이것이 검색 리소스의 엔드포인트입니다.
2.  **키(Keys)** 페이지에서 두 개의 관리자 키와 단일 쿼리 키가 있음을 확인합니다. 관리자 키는 검색 리소스를 만들고 관리하는 데 사용됩니다. 쿼리 키는 검색 쿼리만 수행해야 하는 클라이언트 애플리케이션에서 사용됩니다.
    *   클라이언트 애플리케이션에는 **엔드포인트**와 **쿼리 키**가 필요합니다.

#### **Azure AI 검색 SDK 사용 준비**

1.  Visual Studio Code의 탐색기 창에서 `22-create-a-search-solution` 폴더로 이동하고 언어 기본 설정에 따라 `C-Sharp` 또는 `Python` 폴더를 확장합니다.
2.  `margies-travel` 폴더를 마우스 오른쪽 버튼으로 클릭하고 통합 터미널을 엽니다. 그런 다음 언어 기본 설정에 맞는 명령을 실행하여 Azure AI 검색 SDK 패키지를 설치합니다.

    **C#**
    ```bash
    dotnet add package Azure.Search.Documents --version 11.1.1
    ```

    **Python**
    ```bash
    pip install azure-search-documents==11.0.0
    ```

3.  `margies-travel` 폴더의 내용을 확인하고 구성 설정 파일이 포함되어 있는지 확인합니다.
    *   **C#:** `appsettings.json`
    *   **Python:** `.env`
4.  구성 파일을 열고 포함된 구성 값을 Azure AI 검색 리소스의 **엔드포인트** 및 **쿼리 키**를 반영하도록 업데이트합니다. 변경 사항을 저장합니다.

#### **인덱스 검색 코드 탐색**

`margies-travel` 폴더에는 검색 기능이 포함된 웹 애플리케이션(Microsoft C# ASP.NET Razor 웹 애플리케이션 또는 Python Flask 애플리케이션)용 코드 파일이 포함되어 있습니다.

1.  선택한 프로그래밍 언어에 따라 웹 애플리케이션에서 다음 코드 파일을 엽니다.
    *   **C#:** `Pages/Index.cshtml.cs`
    *   **Python:** `app.py`
2.  코드 파일 상단 근처에서 `Import search namespaces` 주석을 찾아 Azure AI 검색 SDK 작업을 위해 가져온 네임스페이스를 확인합니다.
3.  `search_query` 함수에서 `Create a search client` 주석을 찾아 코드가 Azure AI 검색 리소스의 엔드포인트 및 쿼리 키를 사용하여 `SearchClient` 개체를 만드는 것을 확인합니다.
4.  `search_query` 함수에서 `Submit search query` 주석을 찾아 다음 옵션으로 지정된 텍스트에 대한 검색을 제출하는 코드를 검토합니다.
    *   검색 텍스트의 모든 개별 단어를 찾아야 하는 검색 모드.
    *   검색에서 찾은 총 문서 수가 결과에 포함됩니다.
    *   결과는 제공된 필터 표현식과 일치하는 문서만 포함하도록 필터링됩니다.
    *   결과는 지정된 정렬 순서로 정렬됩니다.
    *   `metadata_author` 필드의 각 개별 값은 필터링을 위한 사전 정의된 값으로 표시하는 데 사용할 수 있는 패싯으로 반환됩니다.
    *   검색어가 강조 표시된 `merged_content` 및 `imageCaption` 필드의 추출물 최대 3개가 결과에 포함됩니다.
    *   결과에는 지정된 필드만 포함됩니다.

#### **검색 결과 렌더링 코드 탐색**

웹 앱에는 이미 검색 결과를 처리하고 렌더링하는 코드가 포함되어 있습니다.

1.  선택한 프로그래밍 언어에 따라 웹 애플리케이션에서 다음 코드 파일을 엽니다.
    *   **C#:** `Pages/Index.cshtml`
    *   **Python:** `templates/search.html`
2.  검색 결과가 표시되는 페이지를 렌더링하는 코드를 검토합니다. 다음 사항을 관찰하십시오.
    *   페이지는 사용자가 새 검색을 제출하는 데 사용할 수 있는 검색 양식으로 시작합니다 (Python 버전의 애플리케이션에서는 이 양식이 페이지 시작 부분에서 참조되는 `base.html` 템플릿에 정의되어 있음).
    *   그런 다음 두 번째 양식이 렌더링되어 사용자가 검색 결과를 구체화할 수 있습니다. 이 양식의 코드는 다음을 수행합니다.
        *   검색 결과에서 문서 수를 검색하고 표시합니다.
        *   `metadata_author` 필드의 패싯 값을 검색하고 필터링을 위한 옵션 목록으로 표시합니다.
        *   결과에 대한 정렬 옵션 드롭다운 목록을 만듭니다.
    *   그런 다음 코드는 검색 결과를 반복하여 각 결과를 다음과 같이 렌더링합니다.
        *   `metadata_storage_name`(파일 이름) 필드를 `url` 필드의 주소에 대한 링크로 표시합니다.
        *   검색어를 컨텍스트에서 보여주기 위해 `merged_content` 및 `imageCaption` 필드에서 찾은 검색어에 대한 강조 표시를 표시합니다.
        *   `metadata_author`, `metadata_storage_size`, `metadata_storage_last_modified`, `language` 필드를 표시합니다.
        *   문서의 감성 레이블을 표시합니다. positive, negative, neutral 또는 mixed일 수 있습니다.
        *   처음 5개의 핵심 구(있는 경우)를 표시합니다.
        *   처음 5개의 위치(있는 경우)를 표시합니다.
        *   처음 5개의 이미지 태그(있는 경우)를 표시합니다.

#### **웹 앱 실행**

1.  `margies-travel` 폴더의 통합 터미널로 돌아가서 다음 명령을 입력하여 프로그램을 실행합니다.

    **C#**
    ```bash
    dotnet run
    ```

    **Python**
    ```bash
    flask run
    ```

2.  앱이 성공적으로 시작될 때 표시되는 메시지에서 실행 중인 웹 애플리케이션(http://localhost:5000/ 또는 http://127.0.0.1:5000/) 링크를 따라 웹 브라우저에서 Margies Travel 사이트를 엽니다.
3.  Margie's Travel 웹 사이트의 검색 상자에 `London hotel`을 입력하고 **검색(Search)**을 클릭합니다.
4.  검색 결과를 검토합니다. 여기에는 파일 이름(파일 URL 하이퍼링크 포함), 검색어(London 및 hotel)가 강조 표시된 파일 내용 추출물, 인덱스 필드의 기타 파일 속성이 포함됩니다.
5.  결과 페이지에 결과를 구체화할 수 있는 사용자 인터페이스 요소가 포함되어 있는지 확인합니다. 여기에는 다음이 포함됩니다.
    *   `metadata_author` 필드의 패싯 값을 기반으로 한 필터. 이는 패싯 가능 필드를 사용하여 사용자 인터페이스에 잠재적인 필터 값으로 표시할 수 있는 작은 개별 값 집합이 있는 필드인 패싯 목록을 반환하는 방법을 보여줍니다.
    *   지정된 필드 및 정렬 방향(오름차순 또는 내림차순)을 기반으로 결과를 정렬하는 기능. 기본 순서는 인덱스 필드의 검색어 빈도 및 중요도를 평가하는 점수 프로필을 기반으로 `search.score()` 값으로 계산되는 관련성을 기반으로 합니다.
6.  **Reviewer** 필터를 선택하고 **긍정적에서 부정적으로(Positive to negative)** 정렬 옵션을 선택한 다음 **결과 구체화(Refine Results)**를 선택합니다.
7.  결과가 리뷰만 포함하도록 필터링되고 감성 레이블을 기준으로 정렬되는지 확인합니다.
8.  검색 상자에 `quiet hotel in New York`에 대한 새 검색을 입력하고 결과를 검토합니다.
9.  다음 검색어를 시도해 보십시오.
    *   `Tower of London` (이 용어가 일부 문서에서 핵심 구로 식별되는지 확인).
    *   `skyscraper` (이 단어가 실제 문서 내용에는 나타나지 않지만 일부 문서의 이미지에 대해 생성된 이미지 캡션 및 이미지 태그에서 발견되는지 확인).
    *   `Mojave desert` (이 용어가 일부 문서에서 위치로 식별되는지 확인).
10. Margie's Travel 웹 사이트가 포함된 브라우저 탭을 닫고 Visual Studio Code로 돌아갑니다. 그런 다음 `margies-travel` 폴더의 Python 터미널(dotnet 또는 flask 애플리케이션이 실행 중인 곳)에서 **Ctrl+C**를 입력하여 앱을 중지합니다.

### **추가 정보**

Azure AI 검색에 대해 자세히 알아보려면 [Azure AI 검색 설명서](https://docs.microsoft.com/azure/search/)를 참조하십시오.

---