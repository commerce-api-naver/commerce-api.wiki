이 문서에서는 N배송 SKU(이하 'SKU') 관리에 필요한 주요 기능을 소개합니다.<br>
그 밖의 내용과 상세 규격은 [API 문서](https://apicenter.commerce.naver.com/docs)를 참고해주시기 바랍니다.

# 목차
| [1. N배송 SKU](#n배송-sku) | [2. SKU 관리](#sku-관리) | [3. SKU – 상품 연결](#sku--상품-연결-출고수량-설정) | [4. 부록](#부록) |
| --- | --- | --- | --- |
| [처리 흐름](#처리-흐름) | [SKU 등록](#sku-등록) | [SKU 연결 상품 등록/수정](#sku-연결-상품-등록수정) | [스마트스토어센터 인터페이스 구성](#스마트스토어센터-인터페이스-구성) |
| | [SKU 수정](#sku-수정) | [SKU 연결 상품 삭제](#sku-연결-상품-삭제) | [리소스](#리소스) |
| | [SKU 조회](#sku-조회) | [출고수량의 이해](#출고수량의-이해) | |

# N배송 <abbr title="Stock Keeping Unit; 재고 관리 단위">SKU</abbr>
<p>N배송 풀필먼트형 서비스를 이용하면 판매 상품의 재고를 NFA 물류사 지정 물류센터에 입고하여 보관하고 주문이 발생하면 사전에 설정한 수량으로 출고합니다. 이때 개별 상품 재고의 취급 단위를 '<abbr title="Stock Keeping Unit; 재고 관리 단위">SKU</abbr>'라 칭합니다.<br>
신규 재고를 물류센터에 입고하거나 주문에 따른 출고가 진행되려면 먼저 SKU 정보를 입력해야 합니다.</p>
<p>재고의 취급 단위(SKU)는 스마트스토어 상품(판매 상품) 단위와 독립적으로 취급합니다. 경우에 따라 하나의 판매 상품에 1개 이상의 SKU가 연결될 수 있습니다.</p>

## 처리 흐름
```mermaid
graph TD;
    A((SKU 생성)) --> B[/SKU 정보 입력/];
    B --> C[스마트스토어 상품 연결];
    B -.->|자동 처리| D[NFA 물류사 SKU 수신];
    D -.->|재고 입고| E([재고 연동 완료]);
    C --> E;
    E --> C;
```

# SKU 관리
## SKU 등록
- 사용 API: 네이버 SKU 등록 (`POST /v1/logistics/products/sellers/me/skus`)

<p>이 API는 새 SKU를 만듭니다.</p>
<p>새 SKU에는 모든 정보를 정확하게 입력해야 합니다.<br>입력 내용이 불완전하거나 실제와 다른 경우 물류사 물류센터 작업에서의 입고 지연이 발생할 수 있습니다.</p>

| 필드 이름 | 데이터 타입 | 설명 | 입력값 |
| --- | --- | --- | --- |
| nsBarcode | String | **바코드번호 (필수)**<br>SKU 식별 용도로 상품에 부착된 바코드 값. ([도움말↗](https://help.sell.smartstore.naver.com/faq/content.help?faqId=16020))</a><br>⚠️ 최초 입력 후 수정 불가. | 최대 글자수: 100자<br>허용 문자 유형:<ul><li>영문 (대/소문자 구분)</li><li>숫자</li><li>공백</li><li>하이픈(`-`)</li><li>언더스코어(`_`)</li><li>온점(`.`)</li></ul> |
| nsName | String | **SKU 이름 (필수)**<br>대상 SKU를 판매자가 식별할 수 있는 임의의 값. | 최대 글자수: 150자 | 
| storageTemperature | String | **보관 온도 (필수)**<br>SKU의 보관 온도 내용. | _열거형 값<sub>Enumerated type</sub>_<ul><li>"DRY": 상온</li><li>"WET": 냉장</li><li>"FROZEN": 냉동</li></ul> |
| shelfLifeManagement | Boolean | **소비기한 관리 여부 (필수)**<br>SKU의 소비기한(유통기한) 관리가 필요한 경우<br>_true_ 지정 필요. | <ul><li>_true_: 관리함</li><li>_false_: 관리 안 함</li></ul> |
| lotNoManagement | Boolean | **로트번호<sub>Lot Number</sub> 관리 여부 (필수)**<br>단위별 고유 번호가 부여된 SKU 중 고유 번호별<br>관리가 필요한 경우 _true_ 지정 필요. | <ul><li>_true_: 관리함</li><li>_false_: 관리 안 함</li></ul> |
| pieceWidth | Numeric | **SKU 가로 길이 (필수)** | 단위: 센티미터(cm)<br>소수점: 최대 2자리까지 |
| pieceLength | Numeric | **SKU 세로 길이 (필수)** | 단위: 센티미터(cm)<br>소수점: 최대 2자리까지 |
| pieceHeight | Numeric | **SKU 높이 (필수)** | 단위: 센티미터(cm)<br>소수점: 최대 2자리까지 |
| pieceWeight | Numeric | **SKU 중량 (필수)** | 단위: 킬로그램(kg)<br>소수점: 최대 5자리까지 |
| nsType | String | **SKU 유형 (필수)**<br>대상 SKU의 본품/사은품 구분. | _열거형 값_<ul><li>"MAIN": 본품</li><li>"FREEBIE": 사은품</li></ul> |

#### JSON 예시
```json
{
    "naverSkuInfo": {
        "nsBarcode": "8801083323305",
        "nsName": "판매상품 N배송 SKU (물류사1, 물류사2)",
        "storageTemperature": "DRY",
        "shelfLifeManagement": true,
        "lotNoManagement": false,
        "pieceWidth": 28.51,
        "pieceLength": 12.8,
        "pieceHeight": 10,
        "pieceWeight": 8.36015,
        "nsType": "MAIN"
    }
}
```

#### 참고: 상품 관리에서의 SKU 생성 예약
<p>상품 등록/수정 과정에서 대상 상품 또는 옵션 조합과 연결된 SKU를 새로이 생성하도록 예약할 수 있습니다.<br>
이 방법으로 생성된 SKU는 그 내용이 비어있는 상태로 이후 반드시 '네이버 SKU 수정' API를 사용하여 실제 SKU 정보 입력을 완료해야 합니다.</p>
<p>상품 관리 관련 API에서는 대상 상품/옵션 조합에 연결된 SKU 정보(SKU ID 등)를 직접 알려주지 않습니다.<br>API 연동 설계 시 스토어에 생성된 모든 SKU 정보를 판매자가 빠짐없이 정확하게 입력할 수 있도록 설계하세요.</p>

<table>
    <tr>
        <th>&nbsp;</th>
        <th>그룹상품</th>
        <th>일반상품</th>
    </tr>
    <tr>
        <th>사용 API</th>
        <td><ul><li>[상품] 그룹상품 등록</li><li>[상품] 그룹상품 수정</li></ul></td>
        <td><ul><li>[상품] 상품 등록</li><li>[상품] 채널 상품 수정</li><li>[상품] 원상품 수정</li></ul></td>
    </tr>
    <tr>
        <th rowspan="2">설정 방법</th>
        <td colspan="2">요청 내용 내 'SKU 생성 여부(<code>skuYn</code> 필드)' 값을 <i>true</i> 로 설정</td>
    </tr>
    <tr>
        <td><code>groupProduct.specificProducts[n]</code> 필드의 차일드</td>
        <td><code>originProduct.detailAttribute</code> 필드의 차일드 (상품 단위)<br>(조합형 옵션<sup>1</sup>/표준형 옵션<sup>2</sup> 별도 설정 시 대상 설정을 우선함)</td>
    </tr>
</table>
<p><sub>1) <code>originProduct.detailAttribute.optionInfo.optionCombinations[n].skuYn</code> 필드<br>
2) <code>originProduct.detailAttribute.optionInfo.optionStandards[n].skuYn</code> 필드</sub></p>

## SKU 수정
- 사용 API: 네이버 SKU 수정 (`PUT /v1/logistics/products/sellers/me/skus/{nsId}`)

> [!NOTE]
> #### 물류사 연동 완료 이전까지만 수정이 가능합니다.
> NFA 물류사 중 어느 하나라도 SKU 연동 완료를 처리하였다면 이후서부터 판매자는 대상 SKU 정보 수정할 수 없습니다.<br>
> 물류사 연동 완료 정보는 ['SKU 조회' API](#sku-조회) 응답에 `linkedAlliances` 필드 배열 값으로 반환합니다.

<p>이 API는 등록된 SKU 정보를 수정합니다.<br>
'상품 관리에서의 SKU 생성 예약'으로 SKU를 생성한 경우 SKU 정보의 최초 입력은 이 API를 사용합니다.</p>
<p>단, 바코드(<code>nsBarcode</code> 필드) 값은 최초 입력 후 어떠한 방법으로도 수정할 수 없습니다.</p>

| 필드 이름 | 데이터 타입 | 설명 | 입력값 |
| --- | --- | --- | --- |
| ... | ... | _([SKU 등록](#sku-등록) 내용과 동일한 스킴 생략)_ | ... |

## SKU 조회
- 사용 API: SKU 조회 (`GET /v1/logistics/products/sellers/me/skus/{nsId}`)

<p>이 API를 사용하면 네이버 시스템에 저장된 SKU 정보를 조회할 수 있습니다.</p>
<p>SKU는 판매자가 스마트스토어센터 등 여러 채널에서 직접 수정할 수 있습니다. NFA 물류사 역시 입고 검수 중 SKU 정보를 정정할 수 있습니다.<br>
네이버 시스템 저장 데이터와 사용자 시스템 로컬 데이터의 내용이 다를 수 있음을 감안하여 항상 최신의 SKU 정보를 불러오도록 설계해주시기 바랍니다.</p>

| 필드 이름 | 데이터 타입 | 설명 | 입력값 |
| --- | --- | --- | --- |
| nsId | String | **SKU 식별자 (필수)**<br>대상 SKU 단위를 구분하는 식별자(ID).<br>이 값은 네이버 시스템이 생성하는 값으로 사용자가<br>임의로 제어할 수 없음. | 최대 글자수: 20자<br>허용 문자 유형:<ul><li>영문 (대/소문자 구분)</li><li>숫자</li></ul> |
| ... | ... | _([SKU 등록](#sku-등록) 내용과 동일한 스킴 생략)_ | ... |
| linkedAlliances | Array of strings | **연동 완료 정보**<br>SKU 정보 수신 후 물류 시스템과 연동을 완료한<br>NFA 물류사 정보. | |
| ⮑<br>allianceId | String | **연동 물류사 <sub>(상위 필드: linkedAlliances)</sub>**<br>SKU 연동을 완료한 물류사 코드. | 최소 글자수: 2자<br>허용 문자 유형:<ul><li>영문 (대문자)</li><li>숫자</li></ul> |
| ⮑<br>allianceLinkedYmdt | String | **연동 일시 <sub>(상위 필드: linkedAlliances)</sub>**<br>항상 한국 표준시 기준. (KST; UTC+09:00) | ISO 8601<br><sub>(YYYY-MM-DDThh:mm:ss.sssZ)</sub> |
| registrationYmdt | String | **SKU 최초 등록 일시 (필수)**<br>항상 한국 표준시 기준. (KST; UTC+09:00) | ISO 8601<br><sub>(YYYY-MM-DDThh:mm:ss.sssZ)</sub> |
| modificationYmdt | String | **SKU 최종 수정 일시 (필수)**<br>항상 한국 표준시 기준. (KST; UTC+09:00) | ISO 8601<br><sub>(YYYY-MM-DDThh:mm:ss.sssZ)</sub> |

#### JSON 예시
```json
{
    "nsId": "NS1ZtoP38b4Ow0",
    "nsBarcode": "8801083323305",
    "nsName": "판매상품 N배송 SKU (물류사1, 물류사2)",
    "storageTemperature": "DRY",
    "shelfLifeManagement": true,
    "lotNoManagement": false,
    "pieceWidth": 28.51,
    "pieceLength": 12.8,
    "pieceHeight": 10,
    "pieceWeight": 8.36015,
    "nsType": "MAIN",
    "linkedAlliances": [
        {
            "allianceId": "CJ",
            "allianceLinkedYmdt": "2026-02-19T17:22:50.101+09:00"
        }
    ],
    "registrationYmdt": "2026-02-19T15:00:50.001+09:00",
    "modificationYmdt": "2026-02-19T16:02:49.001+09:00"
}
```

# SKU – 상품 연결 (출고수량 설정)
1개의 판매 상품 단위에는 최대 20개 SKU를 연결할 수 있습니다.<br>
판매 상품 단위는 대상하는 스마트스토어 상품 구성에 따라 아래와 같이 구분합니다.
- 그룹상품: 판매옵션 조합 1개 단위
- 일반상품: 상품 1개 단위
    - 조합형/표준형 옵션: 옵션 조합별 SKU 별도 설정 시 대상 옵션 조합 1개 단위

> [!IMPORTANT]
> ### 판매 상품의 판매 상태, 풀필먼트 제약 조건
> SKU – 상품 연결 내용의 등록, 수정, 삭제는 대상 상품이 아래 조건 중 1개 이상이 충족되어야 합니다. (논리합 조건)
> - 판매 상태: 판매중지 (`"statusType": "SUSPENSION"`)
> - 풀필먼트: 사용 안 함 (`"productLogistics": null`)
> #### 연결/연결 해제 후 [판매중] 상태 확인 필요
> 상품에 SKU를 연결하거나 연결을 해제하더라도 상품의 판매 상태는 이전 값을 그대로 유지합니다.<br>
> 작업 완료 후 바로 판매를 재개하려면 상품의 판매 상태가 [판매중]인지 꼭 확인하세요.

## SKU 연결 상품 등록/수정
- 사용 API:
    - 등록: `POST /v1/logistics/products/sellers/me/skus/{nsId}/product-mappings`
    - 수정: `PATCH /v1/logistics/products/sellers/me/skus/{nsId}/product-mappings`

<p>이 API는 대상 SKU에 판매 상품을 연결하고 주문당 출고수량을 설정합니다.<br>
주문당 출고수량은 개별 상품 주문건 구매 수량 1개에 대한 출고수량을 기준으로 합니다.</p>
<p>1회 API 요청당 최대 200개의 판매 상품 단위를 요청할 수 있습니다.</p>

| 필드 이름 | 데이터 타입 | 설명 |
| --- | --- | --- |
| channelProductId | String | **채널상품번호 (필수)**<br>연결하려는 판매 상품 단위의 채널상품번호 입력. |
| optionId | String | **옵션ID**<br>조합형/표준형 옵션 조합에 한정한 SKU 연결 시 대상 옵션 조합의 옵션ID 입력. |
| pickingQuantityPerOrder | Integer | **주문당 출고수량 (필수)**<br>구매 수량 1개당 대상 재고 단위의 출고수량 입력. |

#### 예시
아래 예시에서 [채널상품번호: 99999999999]에 대한 [구매 수량: 3개]의 주문이 발생한 경우 <strong>총 6개<sub>(3 X 2)</sub></strong>의 재고가 출고됩니다.
```json
[
    {
        "channelProductId": "99999999999",
        "pickingQuantityPerOrder": 2
    }
]
```

## SKU 연결 상품 삭제
- 사용 API: `DELETE /v1/logistics/products/sellers/me/skus/{nsId}/product-mappings`

<p>이 API는 대상 SKU에 특정 판매 상품 또는 옵션 조합의 연결을 해제하고 설정된 주문당 출고수량을 삭제합니다.<br>연결 해제와 삭제는 바로 적용되며 되돌이킬 수 없습니다.</p>
<p>특정 옵션 조합에 한정하여 SKU를 연결한 경우 삭제 시 <code>optionId</code> 필드를 반드시 포함해야 합니다.</p>
<p>1회 API 요청당 최대 200개의 판매 상품 단위를 요청할 수 있습니다.</p>

| 필드 이름 | 데이터 타입 | 설명 |
| --- | --- | --- |
| channelProductId | String | **채널상품번호 (필수)**<br>연결하려는 판매 상품 단위의 채널상품번호 입력. |
| optionId | String | **옵션ID**<br>조합형/표준형 옵션 조합에 한정한 SKU 연결 시 대상 옵션 조합의 옵션ID 입력. |

## 출고수량의 이해
<p>스마트스토어 판매 상품(원상품) 단위와 SKU 단위는 항상 1:1 관계가 아닙니다.<br>
주문 발생에 따른 실제 출고수량은 (1)주문 수량과 (2)설정한 N배송 SKU 수량 – 에 따라 결정됨을 고려하시기 바랍니다.</p>
<p>가령 아래 예시에서 1개 상품주문번호에 대한 총 재고 출고는 <strong>18개<sub>(6 + 12)</sub></strong>가 발생합니다.</p>
<table>
    <tr>
        <th>상품주문번호</th>
        <th>채널상품번호</th>
        <th>주문 수량</th>
        <th><sup>N배송 SKU</sup><br>SKU ID</th>
        <th><sup>N배송 SKU</sup><br>주문당 출고수량</th>
        <th>실 재고 출고수량</th>
    </tr>
    <tr>
        <td rowspan="2">2026022010000011</td>
        <td rowspan="2">99999999999</td>
        <td rowspan="2">3</td>
        <td>NS1ZtoP38b4Ow0</td>
        <td>2</td>
        <td>6 <sub>(2 X 3)</sub></td>
    </tr>
    <tr>
        <td>NS1abCDe2FgHyj</td>
        <td>4</td>
        <td>12 <sub>(4 X 3)</sub></td>
    </tr>
</table>

# 부록
## 스마트스토어센터 인터페이스 구성
네이버 스마트스토어센터에서는 아래 인터페이스로 제공하고 있습니다.
- [스마트스토어센터 > N배송 관리 > N배송 재고관리](https://alpha.sell.smartstore.naver.com/#/logistics/sku-management/information)<br>
_(별도의 N배송 신청 및 물류사 계약이 필요할 수 있음)_

### SKU 정보 구성
- SKU 신규 등록 시 아래 항목에 대한 사전 가이드 문구 포함 권장
    1. '바코드' 항목은 입력 완료 후 수정 불가
    2. 그 외 SKU 정보는 물류사 연동 완료 후 수정 불가
- 물류사 연동 완료 후 SKU 정보 수정이 불가능한 상황에서 입력 필드 요소는 비활성화(disabled) 또는 읽기전용(readonly) 속성으로 설계하는 것을 권장
- 보관사이즈의 가로, 세로, 높이 항목은 판매자가 혼동하지 않도록 시각 설명 자료 포함을 권장
    - 스마트스토어센터 인터페이스를 참고하되 실제 서비스에 사용하실 시각 자료는 직접 제작하셔야 합니다.
<img width="800" alt="스마트스토어센터 SKU 기본정보 UI. 각 SKU ID, SKU 명, 바코드, 보관온도, 소비기환 관리여부, 로트번호 관리여부, 보관사이즈, SKU 유형 정보가 표현되어있는 스크린샷." src="https://github.com/user-attachments/assets/8a85fd92-d2fe-4e89-8877-3effb4bbc818" />

### SKU - 상품 연결 구성
- 1개 SKU는 여러 판매 상품과 연결될 수 있음을 가정하여 설계하는 것을 권장
- 주문당 출고수량을 설정하거나 설정된 값을 판매자가 확인할 수 있도록 설계하는 것을 권장
<img width="800" alt="스마트스토어센터 SKU 연결상품 UI. 그리드 내 대상 SKU와 연결된 상품 정보로서 상품번호, 상품명, 주문당 출고수량, 판매상태, 풀필먼트 설정 등이 표현되어있는 스크린샷." src="https://github.com/user-attachments/assets/a84983e1-bcf9-4b89-a4d9-325db3febe2e" />

### SKU 연동 물류사 구성
- 대상 SKU의 물류사 연동 상태를 표시하여 장시간 미연동 시 판매자가 추가 조치를 고려할 수 있도록 설계하는 것을 권장
<img width="800" alt="스마트스토어센터 SKU 연동 물류사 UI. 그리드 내 SKU 정보를 연동한 계약 물류사 정보와 함께 물류사별 SKU 연동상태, 연동일시, 입고신청 등이 표현되어있는 스크린샷." src="https://github.com/user-attachments/assets/cfb49b2a-d93a-4b86-8ecf-c96359ca0325" />

## 리소스
커머스API Docs: [apicenter.commerce.naver.com/docs](https://apicenter.commerce.naver.com/docs)

----

_(마지막 변경일: 2026년 3월 5일)_