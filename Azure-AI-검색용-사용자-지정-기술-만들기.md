
## **Azure AI 검색용 사용자 지정 기술 만들기**

Azure AI Search는 AI 기술의 강화 파이프라인을 사용하여 문서에서 AI 생성 필드를 추출하고 검색 인덱스에 포함합니다. 사용할 수 있는 포괄적인 기본 제공 기술 세트가 있지만, 이러한 기술로 충족되지 않는 특정 요구 사항이 있는 경우 사용자 지정 기술을 만들 수 있습니다.

이 연습에서는 문서 내 개별 단어의 빈도를 집계하여 가장 많이 사용된 상위 5개 단어 목록을 생성하는 사용자 지정 기술을 만들고, 이를 가상의 여행사인 Margie's Travel의 검색 솔루션에 추가합니다.

### **이 과정의 리포지토리 복제**

이 실습을 진행하는 환경에 AI-102-AIEngineer 코드 리포지토리를 아직 복제하지 않았다면, 다음 단계에 따라 지금 복제하십시오. 그렇지 않다면, Visual Studio Code에서 복제된 폴더를 엽니다.

1.  Visual Studio Code를 시작합니다.
2.  팔레트(SHIFT+CTRL+P)를 열고 `Git: Clone` 명령을 실행하여 `https://github.com/MicrosoftLearning/AI-102-AIEngineer` 리포지토리를 로컬 폴더(어떤 폴더든 상관없음)에 복제합니다.
3.  리포지토리가 복제되면 Visual Studio Code에서 해당 폴더를 엽니다.
4.  리포지토리의 C# 코드 프로젝트를 지원하기 위한 추가 파일이 설치될 때까지 기다립니다.
    *   **참고:** 빌드 및 디버그에 필요한 자산을 추가하라는 메시지가 표시되면 **지금 안 함(Not Now)**을 선택합니다.

### **Azure 리소스 만들기**

**참고:** 이전에 "Azure AI 검색 솔루션 만들기" 연습을 완료했으며 구독에 해당 Azure 리소스가 아직 있는 경우, 이 섹션을 건너뛰고 "검색 솔루션 만들기" 섹션부터 시작할 수 있습니다. 그렇지 않은 경우 아래 단계에 따라 필요한 Azure 리소스를 프로비저닝하십시오.

1.  웹 브라우저에서 [https://portal.azure.com](https://portal.azure.com)의 Azure 포털을 열고, 구독과 연결된 Microsoft 계정으로 로그인합니다.
2.  구독의 **리소스 그룹(Resource groups)**을 확인합니다.
3.  리소스 그룹이 제공된 제한된 구독을 사용하는 경우 해당 리소스 그룹을 선택하여 속성을 봅니다. 그렇지 않은 경우 원하는 이름으로 새 리소스 그룹을 만들고 생성되면 해당 그룹으로 이동합니다.
4.  리소스 그룹의 **개요(Overview)** 페이지에서 **구독 ID(Subscription ID)**와 **위치(Location)**를 확인합니다. 후속 단계에서 리소스 그룹 이름과 함께 이 값이 필요합니다.
5.  Visual Studio Code에서 `23-custom-search-skill` 폴더를 확장하고 `setup.cmd`를 선택합니다. 이 배치 스크립트를 사용하여 필요한 Azure 리소스를 만드는 데 필요한 Azure 명령줄 인터페이스(CLI) 명령을 실행합니다.
6.  `23-custom-search-skill` 폴더를 마우스 오른쪽 버튼으로 클릭하고 **통합 터미널에서 열기(Open in Integrated Terminal)**를 선택합니다.
7.  터미널 창에서 다음 명령을 입력하여 Azure 구독에 대한 인증된 연결을 설정합니다.

    ```bash
    az login --output none
    ```

8.  메시지가 표시되면 Azure 구독에 로그인합니다. 그런 다음 Visual Studio Code로 돌아가 로그인 프로세스가 완료될 때까지 기다립니다.
9.  다음 명령을 실행하여 Azure 위치 목록을 확인합니다.

    ```bash
    az account list-locations -o table
    ```

10. 출력에서 리소스 그룹의 위치에 해당하는 `Name` 값을 찾습니다(예: East US의 경우 해당 이름은 `eastus`).
11. `setup.cmd` 스크립트에서 `subscription_id`, `resource_group`, `location` 변수 선언을 해당 구독 ID, 리소스 그룹 이름, 위치 이름 값으로 수정합니다. 그런 다음 변경 사항을 저장합니다.
12. `23-custom-search-skill` 폴더의 터미널에서 다음 명령을 입력하여 스크립트를 실행합니다.

    ```bash
    setup
    ```
    *   **참고:** 검색 CLI 모듈은 미리 보기 상태이며 `- Running ..` 프로세스에서 멈출 수 있습니다. 2분 이상 이런 상태가 지속되면 **CTRL+C**를 눌러 장기 실행 작업을 취소한 다음, 스크립트를 종료할지 묻는 메시지가 나타나면 **N**을 선택합니다. 그러면 성공적으로 완료되어야 합니다.
    *   스크립트가 실패하면 올바른 변수 이름으로 저장했는지 확인하고 다시 시도하십시오.

13. 스크립트가 완료되면 표시되는 출력을 검토하고 Azure 리소스에 대한 다음 정보를 확인합니다(나중에 이 값이 필요함):
    *   스토리지 계정 이름
    *   스토리지 연결 문자열
    *   Azure AI 서비스 계정
    *   Azure AI 서비스 키
    *   검색 서비스 엔드포인트
    *   검색 서비스 관리자 키
    *   검색 서비스 쿼리 키
14. Azure 포털에서 리소스 그룹을 새로 고치고 Azure Storage 계정, Azure AI 서비스 리소스 및 Azure AI 검색 리소스가 포함되어 있는지 확인합니다.

### **검색 솔루션 만들기**

이제 필요한 Azure 리소스가 있으므로 다음 구성 요소로 구성된 검색 솔루션을 만들 수 있습니다.

*   Azure 스토리지 컨테이너의 문서를 참조하는 **데이터 원본**.
*   문서에서 AI 생성 필드를 추출하기 위한 강화 파이프라인 기술을 정의하는 **기술 세트**.
*   검색 가능한 문서 레코드 집합을 정의하는 **인덱스**.
*   데이터 원본에서 문서를 추출하고, 기술 세트를 적용하고, 인덱스를 채우는 **인덱서**.

이 연습에서는 Azure AI Search REST 인터페이스를 사용하여 JSON 요청을 제출하여 이러한 구성 요소를 만듭니다.

1.  Visual Studio Code의 `23-custom-search-skill` 폴더에서 `create-search` 폴더를 확장하고 `data_source.json`을 선택합니다. 이 파일에는 `margies-custom-data`라는 데이터 원본에 대한 JSON 정의가 포함되어 있습니다.
2.  `YOUR_CONNECTION_STRING` 자리 표시자를 Azure 스토리지 계정의 연결 문자열로 바꿉니다. 형식은 다음과 유사해야 합니다.

    ```
    DefaultEndpointsProtocol=https;AccountName=ai102str123;AccountKey=12345abcdefg...==;EndpointSuffix=core.windows.net
    ```
    Azure 포털의 스토리지 계정에 대한 **액세스 키(Access keys)** 페이지에서 연결 문자열을 찾을 수 있습니다.

3.  업데이트된 JSON 파일을 저장하고 닫습니다.
4.  `create-search` 폴더에서 `skillset.json`을 엽니다. 이 파일에는 `margies-custom-skillset`이라는 기술 세트에 대한 JSON 정의가 포함되어 있습니다.
5.  기술 세트 정의 상단의 `cognitiveServices` 요소에서 `YOUR_AI_SERVICES_KEY` 자리 표시자를 Azure AI 서비스 리소스의 키 중 하나로 바꿉니다.
    Azure 포털의 Azure AI 서비스 리소스에 대한 **키 및 엔드포인트(Keys and Endpoint)** 페이지에서 키를 찾을 수 있습니다.
6.  업데이트된 JSON 파일을 저장하고 닫습니다.
7.  `create-search` 폴더에서 `index.json`을 엽니다. 이 파일에는 `margies-custom-index`라는 인덱스에 대한 JSON 정의가 포함되어 있습니다.
8.  인덱스에 대한 JSON을 검토한 다음 변경하지 않고 파일을 닫습니다.
9.  `create-search` 폴더에서 `indexer.json`을 엽니다. 이 파일에는 `margies-custom-indexer`라는 인덱서에 대한 JSON 정의가 포함되어 있습니다.
10. 인덱서에 대한 JSON을 검토한 다음 변경하지 않고 파일을 닫습니다.
11. `create-search` 폴더에서 `create-search.cmd`를 엽니다. 이 배치 스크립트는 cURL 유틸리티를 사용하여 JSON 정의를 Azure AI 검색 리소스의 REST 인터페이스에 제출합니다.
12. `YOUR_SEARCH_URL` 및 `YOUR_ADMIN_KEY` 변수 자리 표시자를 Azure AI 검색 리소스의 **Url** 및 **관리자 키** 중 하나로 바꿉니다.
    Azure 포털의 Azure AI 검색 리소스에 대한 **개요(Overview)** 및 **키(Keys)** 페이지에서 이러한 값을 찾을 수 있습니다.
13. 업데이트된 배치 파일을 저장합니다.
14. `create-search` 폴더를 마우스 오른쪽 버튼으로 클릭하고 **통합 터미널에서 열기(Open in Integrated Terminal)**를 선택합니다.
15. `create-search` 폴더의 터미널 창에서 다음 명령을 입력하여 배치 스크립트를 실행합니다.

    ```bash
    create-search
    ```

16. 스크립트가 완료되면 Azure 포털에서 Azure AI 검색 리소스 페이지의 **인덱서(Indexers)** 페이지를 선택하고 인덱싱 프로세스가 완료될 때까지 기다립니다.
    **새로 고침(Refresh)**을 선택하여 인덱싱 작업의 진행 상황을 추적할 수 있습니다. 완료하는 데 1분 정도 걸릴 수 있습니다.

### **인덱스 검색**

이제 인덱스가 있으므로 검색할 수 있습니다.

1.  Azure AI 검색 리소스 블레이드 상단에서 **검색 탐색기(Search explorer)**를 선택합니다.
2.  검색 탐색기의 **쿼리 문자열(Query string)** 상자에 다음 쿼리 문자열을 입력한 다음 **검색(Search)**을 선택합니다.

    ```
    search=London&$select=url,sentiment,keyphrases&$filter=metadata_author eq 'Reviewer' and sentiment eq 'positive'
    ```

    이 쿼리는 긍정적인 감성 레이블을 가진 `Reviewer`가 작성한 `London`을 언급하는 모든 문서의 `url`, `sentiment`, `keyphrases`를 검색합니다(즉, 런던을 언급하는 긍정적인 리뷰).

### **사용자 지정 기술을 위한 Azure 함수 만들기**

검색 솔루션에는 문장에서 감성 점수 및 핵심 구 목록과 같은 정보를 추출하여 인덱스를 강화하는 여러 기본 제공 AI 기술이 포함되어 있습니다.

사용자 지정 기술을 만들어 인덱스를 더욱 향상시킬 수 있습니다. 예를 들어 각 문서에서 가장 자주 사용되는 단어를 식별하는 것이 유용할 수 있지만 기본 제공 기술은 이 기능을 제공하지 않습니다.

단어 수 계산 기능을 사용자 지정 기술로 구현하기 위해 선호하는 언어로 Azure 함수를 만듭니다.

**참고:** 이 연습에서는 Azure 포털의 코드 편집 기능을 사용하여 간단한 Node.JS 함수를 만듭니다. 프로덕션 솔루션에서는 일반적으로 Visual Studio Code와 같은 개발 환경을 사용하여 선호하는 언어(예: C#, Python, Node.JS 또는 Java)로 함수 앱을 만들고 DevOps 프로세스의 일부로 Azure에 게시합니다.

1.  Azure 포털의 홈 페이지에서 다음 설정으로 새 **함수 앱(Function App)** 리소스를 만듭니다.
    *   **구독(Subscription):** 사용 중인 구독
    *   **리소스 그룹(Resource Group):** Azure AI 검색 리소스와 동일한 리소스 그룹
    *   **함수 앱 이름(Function App name):** 고유한 이름
    *   **게시(Publish):** 코드(Code)
    *   **런타임 스택(Runtime stack):** Node.js
    *   **버전(Version):** 14 LTS
    *   **지역(Region):** Azure AI 검색 리소스와 동일한 지역
2.  배포가 완료될 때까지 기다린 다음, 배포된 함수 앱 리소스로 이동합니다.
3.  함수 앱 블레이드의 왼쪽 창에서 **함수(Functions)** 탭을 선택합니다. 그런 다음 다음 설정으로 새 함수를 만듭니다.
    *   **개발 환경 설정(Setup a development environment):**
        *   **개발 환경(Development environment):** 포털에서 개발(Develop in portal)
    *   **템플릿 선택(Select a template):**
        *   **템플릿(Template):** HTTP 트리거(HTTP Trigger)
    *   **템플릿 세부 정보(Template details):**
        *   **새 함수(New Function):** `wordcount`
        *   **권한 부여 수준(Authorization level):** 함수(Function)
4.  `wordcount` 함수가 생성될 때까지 기다립니다. 그런 다음 해당 페이지에서 **코드 + 테스트(Code + Test)** 탭을 선택합니다.
5.  기본 함수 코드를 다음 코드로 바꿉니다.

    ```javascript
    module.exports = async function (context, req) {
        context.log('JavaScript HTTP trigger function processed a request.');

        if (req.body && req.body.values) {

            vals = req.body.values;

            // 무시할 불용어 배열
            var stopwords = ['', 'i', 'me', 'my', 'myself', 'we', 'our', 'ours', 'ourselves', 'you',
            "youre", "youve", "youll", "youd", 'your', 'yours', 'yourself',
            'yourselves', 'he', 'him', 'his', 'himself', 'she', "shes", 'her',
            'hers', 'herself', 'it', "its", 'itself', 'they', 'them',
            'their', 'theirs', 'themselves', 'what', 'which', 'who', 'whom',
            'this', 'that', "thatll", 'these', 'those', 'am', 'is', 'are', 'was',
            'were', 'be', 'been', 'being', 'have', 'has', 'had', 'having', 'do',
            'does', 'did', 'doing', 'a', 'an', 'the', 'and', 'but', 'if', 'or',
            'because', 'as', 'until', 'while', 'of', 'at', 'by', 'for', 'with',
            'about', 'against', 'between', 'into', 'through', 'during', 'before',
            'after', 'above', 'below', 'to', 'from', 'up', 'down', 'in', 'out',
            'on', 'off', 'over', 'under', 'again', 'further', 'then', 'once', 'here',
            'there', 'when', 'where', 'why', 'how', 'all', 'any', 'both', 'each',
            'few', 'more', 'most', 'other', 'some', 'such', 'no', 'nor', 'not',
            'only', 'own', 'same', 'so', 'than', 'too', 'very', 'can', 'will',
            'just', "dont", 'should', "shouldve", 'now', "arent", "couldnt",
            "didnt", "doesnt", "hadnt", "hasnt", "havent", "isnt", "mightnt", "mustnt",
            "neednt", "shant", "shouldnt", "wasnt", "werent", "wont", "wouldnt"];

            res = {"values":[]};

            for (rec in vals)
            {
                // 이 입력에 대한 레코드 ID 및 텍스트 가져오기
                resVal = {recordId:vals[rec].recordId, data:{}};
                txt = vals[rec].data.text;

                // 구두점 및 숫자 제거
                txt = txt.replace(/[^ A-Za-z_]/g,"").toLowerCase();

                // 단어 배열 가져오기
                words = txt.split(" ")

                // 불용어가 아닌 단어 인스턴스 수 세기
                wordCounts = {}
                for(var i = 0; i < words.length; ++i) {
                    word = words[i];
                    if (stopwords.includes(word) == false )
                    {
                        if (wordCounts[word])
                        {
                            wordCounts[word] ++;
                        }
                        else
                        {
                            wordCounts[word] = 1;
                        }
                    }
                }

                // 단어 수를 배열로 변환
                var topWords = [];
                for (var word in wordCounts) {
                    topWords.push([word, wordCounts[word]]);
                }

                // 개수의 내림차순으로 정렬
                topWords.sort(function(a, b) {
                    return b[1] - a[1];
                });

                // 첫 번째 배열 차원에서 처음 10개 단어 가져오기
                resVal.data.text = topWords.slice(0,9) // 0부터 9까지 -> 10개 단어
                  .map(function(value,index) { return value[0]; });

                res.values[rec] = resVal;
            };

            context.res = {
                body: JSON.stringify(res),
                headers: {
                'Content-Type': 'application/json'
            }

            };
        }
        else {
            context.res = {
                status: 400,
                body: {"errors":[{"message": "Invalid input"}]}, // 잘못된 입력
                headers: {
                'Content-Type': 'application/json'
            }

            };
        }
    };
    ```

6.  함수를 저장한 다음 **테스트/실행(Test/Run)** 창을 엽니다.
7.  **테스트/실행(Test/Run)** 창에서 기존 **본문(Body)**을 다음 JSON으로 바꿉니다. 이는 하나 이상의 문서에 대한 데이터가 포함된 레코드가 처리를 위해 제출되는 Azure AI Search 기술에서 예상되는 스키마를 반영합니다.

    ```json
    {
        "values": [
            {
                "recordId": "a1",
                "data":
                {
                "text":  "Tiger, tiger burning bright in the darkness of the night.",
                "language": "en"
                }
            },
            {
                "recordId": "a2",
                "data":
                {
                "text":  "The rain in spain stays mainly in the plains! That's where you'll find the rain!",
                "language": "en"
                }
            }
        ]
    }
    ```

8.  **실행(Run)**을 클릭하고 함수에서 반환되는 HTTP 응답 콘텐츠를 확인합니다. 이는 각 문서에 대한 응답이 반환되는, 기술을 사용하는 Azure AI Search에서 예상되는 스키마를 반영합니다. 이 경우 응답은 각 문서에서 나타나는 빈도의 내림차순으로 최대 10개의 용어로 구성됩니다.

    ```json
    {
    "values": [
        {
        "recordId": "a1",
        "data": {
            "text": [
            "tiger",
            "burning",
            "bright",
            "darkness",
            "night"
            ]
        },
        "errors": null,
        "warnings": null
        },
        {
        "recordId": "a2",
        "data": {
            "text": [
            "rain",
            "spain",
            "stays",
            "mainly",
            "plains",
            "thats",
            "youll",
            "find"
            ]
        },
        "errors": null,
        "warnings": null
        }
    ]
    }
    ```

9.  **테스트/실행(Test/Run)** 창을 닫고 `wordcount` 함수 블레이드에서 **함수 URL 가져오기(Get function URL)**를 클릭합니다. 그런 다음 **기본(default)** 키에 대한 URL을 클립보드에 복사합니다. 다음 절차에서 필요합니다.

### **검색 솔루션에 사용자 지정 기술 추가**

이제 함수를 검색 솔루션 기술 세트에 사용자 지정 기술로 포함하고 생성된 결과를 인덱스의 필드에 매핑해야 합니다.

1.  Visual Studio Code의 `23-custom-search-skill/update-search` 폴더에서 `update-skillset.json` 파일을 엽니다. 여기에는 기술 세트의 JSON 정의가 포함되어 있습니다.
2.  기술 세트 정의를 검토합니다. 이전과 동일한 기술과 `get-top-words`라는 새로운 `WebApiSkill` 기술이 포함되어 있습니다.
3.  `get-top-words` 기술 정의를 편집하여 `uri` 값을 Azure 함수의 URL(이전 절차에서 클립보드에 복사한 URL)로 설정하고 `YOUR-FUNCTION-APP-URL`을 바꿉니다.
4.  기술 세트 정의 상단의 `cognitiveServices` 요소에서 `YOUR_AI_SERVICES_KEY` 자리 표시자를 Azure AI 서비스 리소스의 키 중 하나로 바꿉니다.
    Azure 포털의 Azure AI 서비스 리소스에 대한 **키 및 엔드포인트(Keys and Endpoint)** 페이지에서 키를 찾을 수 있습니다.
5.  업데이트된 JSON 파일을 저장하고 닫습니다.
6.  `update-search` 폴더에서 `update-index.json`을 엽니다. 이 파일에는 `margies-custom-index` 인덱스에 대한 JSON 정의가 포함되어 있으며, 인덱스 정의 하단에 `top_words`라는 추가 필드가 있습니다.
7.  인덱스에 대한 JSON을 검토한 다음 변경하지 않고 파일을 닫습니다.
8.  `update-search` 폴더에서 `update-indexer.json`을 엽니다. 이 파일에는 `margies-custom-indexer`에 대한 JSON 정의가 포함되어 있으며 `top_words` 필드에 대한 추가 매핑이 있습니다.
9.  인덱서에 대한 JSON을 검토한 다음 변경하지 않고 파일을 닫습니다.
10. `update-search` 폴더에서 `update-search.cmd`를 엽니다. 이 배치 스크립트는 cURL 유틸리티를 사용하여 업데이트된 JSON 정의를 Azure AI 검색 리소스의 REST 인터페이스에 제출합니다.
11. `YOUR_SEARCH_URL` 및 `YOUR_ADMIN_KEY` 변수 자리 표시자를 Azure AI 검색 리소스의 **Url** 및 **관리자 키** 중 하나로 바꿉니다.
    Azure 포털의 Azure AI 검색 리소스에 대한 **개요(Overview)** 및 **키(Keys)** 페이지에서 이러한 값을 찾을 수 있습니다.
12. 업데이트된 배치 파일을 저장합니다.
13. `update-search` 폴더를 마우스 오른쪽 버튼으로 클릭하고 **통합 터미널에서 열기(Open in Integrated Terminal)**를 선택합니다.
14. `update-search` 폴더의 터미널 창에서 다음 명령을 입력하여 배치 스크립트를 실행합니다.

    ```bash
    update-search
    ```

15. 스크립트가 완료되면 Azure 포털에서 Azure AI 검색 리소스 페이지의 **인덱서(Indexers)** 페이지를 선택하고 인덱싱 프로세스가 완료될 때까지 기다립니다.
    **새로 고침(Refresh)**을 선택하여 인덱싱 작업의 진행 상황을 추적할 수 있습니다. 완료하는 데 1분 정도 걸릴 수 있습니다.

### **인덱스 검색**

이제 인덱스가 있으므로 검색할 수 있습니다.

1.  Azure AI 검색 리소스 블레이드 상단에서 **검색 탐색기(Search explorer)**를 선택합니다.
2.  검색 탐색기에서 보기를 **JSON 보기(JSON view)**로 변경한 다음 다음 검색 쿼리를 제출합니다.

    ```json
    {
      "search": "Las Vegas",
      "select": "url,top_words"
    }
    ```

    이 쿼리는 `Las Vegas`를 언급하는 모든 문서의 `url` 및 `top_words` 필드를 검색합니다.