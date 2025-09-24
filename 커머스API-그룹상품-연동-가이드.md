> # 목차
> <table>
>     <tr>
>         <th>그룹상품</th>
>         <td><a href="#그룹상품의-구조">그룹상품의 구조</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href="#지금-그룹상품을-사용해보세요">지금 그룹상품을 사용해보세요!</a></td>
>     </tr>
>     <tr>
>         <th>그룹상품 등록</th>
>         <td><a href="#1-부가-정보-모으기">1. 부가 정보 모으기</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href="#2-그룹상품-정보-구성">2. 그룹상품 정보 구성</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href="#3-등록수정-처리-결과-확인">3. 등록/수정 처리 결과 확인</a></td>
>     </tr>
>     <tr>
>         <th>고급 기능 사용</th>
>         <td><a href="#원상품별-상품-정보-관리">원상품별 상품 정보 관리</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href="#카탈로그-연결">카탈로그 연결</a></td>
>     </tr>
>     <tr>
>         <th>그룹상품 관리</th>
>         <td><a href="#판매옵션-관리">판매옵션 관리</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href="#손쉬운-판매가상품재고-연동">손쉬운 판매가/상품재고 연동</a></td>
>     </tr>
>     <tr>
>         <th>스토어 운영에서<br>그룹상품 활용</th>
>         <td><a href="#상품-api-그룹에서">[상품] API 그룹에서</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href="#주문-api-그룹에서">[주문] API 그룹에서</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href="#문의-정산-api-그룹에서">[문의], [정산] API 그룹에서</a></td>
>     </tr>
>     <tr>
>         <th>리소스</th>
>         <td><a href="#리소스"><i>바로가기</i></a></td>
>     </tr>
> </table>


# 그룹상품
스마트스토어 그룹상품은...
1. 구매자가 판매 상품을 네이버플러스 스토어/네이버 가격비교에서 더 쉽게 찾을 수 있도록 도와줍니다.
2. 판매 상품 단위를 직관적으로 표현하는 현대적인 설계 구조입니다.
3. 최상의 스마트스토어 구매경험을 제공할 수 있는 최신의 기능을 지원합니다.

## 그룹상품의 구조

### 1. 실물 상품 1개를 원상품 1개로 연동할 수 있습니다.
일반상품 방식에서는 '스마트스토어 원상품' 1개 하위에 각 상품별 특징을 분류한 <옵션>을 두어 연동합니다.<br>
그룹상품은 실물 상품 1개를 원상품 1개로 연동하여 개별 상품을 상위 단위인 <그룹상품>으로 묶어 효율적으로 관리할 수 있습니다.

<table>
    <tr>
        <th>&nbsp;</th>
        <th colspan="2">일반상품 방식</th>
        <th colspan="2">그룹상품 방식</th>
    </tr>
    <tr>
        <td>⬆️ 상위 계층</td>
        <td colspan="2">원상품</td>
        <td colspan="2">그룹상품</td>
    </tr>
    <tr>
        <td>⬇️ 하위 계층</td>
        <td>⮑</td>
        <td>상품 내 옵션<br>(단순형/조합형/입력형/표준형)</td>
        <td>⮑</td>
        <td>원상품 (판매옵션)<br><sub>(하위 옵션은 가질 수 없음)</sub></td>
    </tr>
</table>

#### 구성 예

<table>
    <tr>
        <th>&nbsp;</th>
        <th colspan="2">일반상품</th>
        <th colspan="2">그룹상품</th>
    </tr>
    <tr>
        <td>⬆️ 상위 계층</td>
        <td colspan="2">시원한 생수<br><sub>(원상품)</sub></td>
        <td colspan="2">시원한 생수<br><sub>(그룹상품)</sub></td>
    </tr>
    <tr>
        <td>⬇️ 하위 계층</td>
        <td>⮑</td>
        <td valign="top">옵션: 용량<ul><li>250ml</li><li>2L</li></ul>옵션: 수량<ul><li>6개 <sub>(2L만 판매)</sub></li><li>9개</li><li>12개</li></ul></td>
        <td>⮑</td>
        <td valign="top"><ul><li>원상품: 시원한 생수 250ml 12병</li><li>원상품: 시원한 생수 250ml 18병</li><li>원상품: 시원한 생수 2L 6병</li><li>원상품: 시원한 생수 2L 12병</li><li>원상품: 시원한 생수 2L 18병</li></ul></td>
    </tr>
</table>

### 2. 공통 속성은 상위 계층으로 공유합니다.
서로 공유하는 공통 속성은 상위 계층인 '그룹상품' 단위로 관리합니다.<br>
그 밖의 속성은 개별 '스마트스토어 원상품' 단위로 별도로 관리할 수 있습니다.

<table>
    <tr>
        <th>⬆️ 그룹상품 (상위)</th>
        <td colspan="3">카테고리, 브랜드, 상품정보제공고시, ...</td>
    <tr>
    <tr>
        <th>⬇️ 원상품 (하위)</th>
        <td>판매가<br>재고수량<br>상품 이미지<br>...</td>
        <td>판매가<br>재고수량<br>상품 이미지<br>...</td>
        <td>판매가<br>재고수량<br>상품 이미지<br>...</td>
    </tr>
</table>

### 3. 원상품 단위는 판매옵션 조합별로 자동 구성됩니다.
**판매옵션**은 네이버쇼핑 전반에 걸친 표준 옵션 체계입니다.<br>
카테고리별 특성에 알맞게 제시되는 전체 판매옵션 정보 중 실제 판매하시려는 상품에 알맞은 '판매옵션 가이드'와 '판매옵션 옵션값'을 선택하면 이 조합에 따라 원상품 단위가 자동 구성됩니다.

<table>
    <tr>
        <th colspan="2">선택 가능한 판매옵션 구성</th>
        <th rowspan="5">➡️</th>
        <th colspan="3">조합별 상품 구성</th>
    </tr>
    <tr>
        <th>용량</th>
        <th>묶음 구성</th>
        <th>판매옵션 조합</th>
        <th>원상품 구성</th>
        <th>그룹상품 구성</th>
    </tr>
    <tr>
        <td>250ml</td>
        <td>6개</td>
        <td><code>250ml</code> X <code>12개</code></td>
        <td>원상품1</td>
        <td rowspan="3">그룹상품A</td>
    </tr>
    <tr>
        <td>2L</td>
        <td>9개</td>
        <td><code>2L</code> X <code>6개</code></td>
        <td>원상품2</td>
    </tr>
    <tr>
        <td>&nbsp;</td>
        <td>12개</td>
        <td><code>2L</code> X <code>12개</code></td>
        <td>원상품3</td>
    </tr>
</table>

#### 판매옵션 가이드
**판매옵션 가이드**는 각 카테고리별로 선택 가능한 옵션명 조합 세트를 의미합니다.<br>
일부 카테고리는 다수의 판매옵션 가이드를 제공합니다. 이러한 경우 가장 적합한 판매옵션 가이드 1가지를 선택해야 합니다.

<table>
    <tr>
        <th>판매옵션 가이드</th>
        <th>옵션명</th>
        <th>옵션값</th>
    </tr>
    <tr>
        <td rowspan="3">가이드1</td>
        <td>맛</td>
        <td>검은콩깨, 검은콩밤, 오트초코, 언스위트, ...</td>
    </tr>
    <tr>
        <td>용량</td>
        <td>180ml, 200ml, 750ml, ...</td>
    </tr>
    <tr>
        <td>수량</td>
        <td>1개, 12개, 15개, 14개, ...</td>
    </tr>
    <tr>
        <td rowspan="2">가이드2</td>
        <td>용량</td>
        <td>180ml, 200ml, 750ml, ...</td>
    </tr>
    <tr>
        <td>수량</td>
        <td>1개, 12개, 15개, 14개, ...</td>
    </tr>
</table>

## 지금 그룹상품을 사용해보세요!
### 관리하기 쉽습니다.
다량의 판매옵션별 판매가, 할인 정책, 상품 재고 수량은 '[상품] 멀티 상품 변경' API로 편리하게 관리할 수 있습니다.<br>
또는 권장하는 전용 API를 이용하여 그룹상품의 모든 기능을 관리하실 수도 있습니다.
- 권장하는 전용 API: [상품] 그룹상품 수정 (`PUT /v2/standard-group-products/:groupProductNo`)
- 일부 항목 대량 수정 시 편리한 API: [상품] 멀티 상품 변경 (`PATCH /v1/products/origin-products/multi-update`)

### 검색부터 구매까지 풍부한 사용 경험을 제공합니다.
네이버플러스 스토어, 네이버 가격비교 등에서 동일한 그룹상품은 판매옵션별로 매칭하여 표시합니다.<br>
구매자는 구매하려는 상품을 더 쉽게 찾아볼 수 있고 판매자는 판매 상품의 노출 기회를 늘릴 수 있는 효과가 있습니다.<br>
뿐만 아니라 판매옵션별 상품 이미지, 상품 상세 설명 등을 달리 설정하여 최적의 구매 경험을 제공할 수 있습니다.

### 상품 랭킹의 경쟁력을 유지하세요.
그룹상품에 속한 판매옵션들은 구매자 리뷰, 판매지수를 공유합니다.<br>
다양한 상품 옵션을 제공하면서 검색 정확도는 높이되 상품 랭킹의 경쟁력을 유지하세요.

# 그룹상품 등록
## 1. 부가 정보 모으기
그룹상품을 등록하려면 몇가지 부가 정보를 사전에 준비해야합니다.<br>
이러한 부가 정보는 기존 일반 상품 등록에서 경험하신 상품 이미지 정보, 원산지 정보, 카탈로그 정보, 배송비 묶음 그룹 정보 등을 포함합니다.<br>
가이드에서는 주요한 몇가지 부가 정보만을 안내합니다.<br>

### (가) 판매옵션 정보
대상 카테고리에서 지원하는 가이드(판매옵션 조합 세트), 판매옵션별 옵션ID 및 옵션값을 확인합니다.

> [!NOTE]
> #### 현재 그룹상품은 일부 상품 카테고리만 지원합니다.
> 지원하지 않는 카테고리라면 API로 질의하여도 판매옵션 정보를 반환하지 않습니다. (API 반환 내 `useOptionYn` 필드 값이 _false_)

#### 사용 API: [상품] 판매 옵션 정보 조회 (`GET /v2/standard-purchase-option-guides`)
API 요청 파라미터: (파라미터) 카테고리 ID
- 예시: _50002032_

#### 취득하는 정보
가이드ID, 가이드 내 표준옵션 조합, 옵션ID, 옵션이름, 옵션값 등

- 예시:
```json
{
    "useOptionYn": true,
    "optionGuides": [
        {
            "guideId": 21,
            "standardPurchaseOptions": [
                {
                    "optionId": 51,
                    "optionName": "용량",
                    "modelOptionYn": true,
                    "colorCodeYn": false,
                    "optionType": "NUMBER",
                    "optionUsableUnits": [
                        {
                            "unit": "L"
                        },
                        {
                            "unit": "ml"
                        }
                    ],
                    "optionValues": [
                        {
                            "valueName": "250ml"
                        },
                        {
                            "valueName": "2L"
                        }
                    ]
                },
                {
                    "optionId": 71,
                    "optionName": "수량",
                    "modelOptionYn": false,
                    "colorCodeYn": false,
                    "optionType": "NUMBER",
                    "optionUsableUnits": [
                        {
                            "unit": "개"
                        }
                    ],
                    "optionValues": [
                        {
                            "valueName": "6개"
                        },
                        {
                            "valueName": "9개"
                        },
                        {
                            "valueName": "12개"
                        }
                    ]
                }
            ]
        }
    ]
}
```

### (나) 상품상세설명 등록 (선택)
그룹상품의 상품상세설명 내용을 상품별로 다르게 등록하려면 이 과정이 반드시 필요합니다. (상품별등록)<br>
반면, 모든 판매옵션별 상품에 동일한 상품상세설명 내용을 입력하려면 이 과정을 생략하여도 좋습니다. (공통등록)

#### 상품상세설명 상품별등록 (권장)
판매옵션 조합별 '스마트스토어 원상품' 단위로 각자 다른 상품상세설명 내용을 적용합니다.
- 커머스API 연동: `groupProduct.specificProducts[n].detailContentTempId` 필드 값으로 '상세 정보 임시 ID' 입력
    1. 상품상세설명 내용의 HTML을 준비합니다.
    2. (1번 내용)을 '[상품] 상품 상세 정보 임시 저장 (`POST /v2/standard-group-products/temp-detail-content`)' API로 게시합니다.
    3. (2번 내용)에서 반환받은 '상품 정보 임시 ID'를 `detailContentTempId` 필드 값으로 입력합니다.

#### 상품상세설명 공통등록
동일한 상품상세설명 내용을 그룹상품 하위의 판매옵션 조합별 모든 '스마트스토어 원상품' 단위에 공통 적용합니다.
- 커머스API 연동: `groupProduct.commonDetailContent` 필드 값으로 '상품상세설명 내용의 HTML' 입력

## 2. 그룹상품 정보 구성

<table>
    <tr>
        <th>그룹상품 단위</th>
        <th>원상품 단위</th>
    </tr>
    <tr>
        <td valign="top"><ul><li>카테고리ID</li><li>그룹상품명</li><li>가이드ID</li><li>브랜드명/브랜드카탈로그</li><li>제조사명</li><li>자체 제작 상품 여부</li><li>부가가치세 유형</li><li>상품 판매 유형</li><li>미성년자 구매 가능 여부</li><li>브랜드 인증 여부</li><li>상품정보제공고시</li><li>A/S 정보</li><li>판매자 특이사항</li><li>추가구성상품</li><li><abbr title="검색 엔진 최적화; Search Engine Optimization">SEO</abbr> 정보</li><li>그룹상품 공통 상품 상세 정보<sup>*</sup></li><li>전시 채널별 공지사항</li><li>쇼핑윈도 채널 번호</li><li>쇼핑윈도 베스트 상품 여부</li></ul></td>
        <td valign="top"><ul><li>표준옵션 정보</li><li>판매가</li><li>물류사 정보</li><li>상품 이미지</li><li>재고 수량</li><li>카탈로그 정보</li><li>제조사 품번</li><li>판매자 기본 할인/예약 할인 정책</li><li>구매자 혜택 정보</li><li>상품 속성</li><li>배송 정보</li><li>판매 시작일/종료일</li><li>인증 정보/인증 대상 제외 정보</li><li>구매수량 추가 설정</li><li>판매자 코드 정보</li><li>개별 상품 상세 정보<sup>*</sup></li><li>원산지 정보</li><li>맞춤 제작 상품 여부</li><li>제조일자/유효일자</li><li>출시일자 (브랜드스토어 전용)</li><li>리뷰 노출 설정</li><li>스마트스토어/쇼핑윈도 전시 채널 설정 정보<sup>**</sup></li></ul></td>
    </tr>
</table>

<sup>* 상품 상세 설명은 그룹상품 공통등록 혹은 상품별등록 단위 중 택1<br>** 그룹상품 단위에서 설정한 정보는 제외 (개별 설정 불가)</sup>

### (가) 판매옵션 구성
대상 카테고리에 등록 가능한 모든 판매옵션 중 실제 판매하려는 상품의 판매옵션만 선택하도록 설계합니다.<br>
앞선 '1-(가) 판매옵션 정보'에서 취득한 정보를 활용하여 아래 2가지 정보를 확정합니다.
1. 판매옵션 가이드ID: `guideId`
2. 선택한 가이드 내 각 옵션ID별 옵션값명

#### 스마트스토어센터에서의 예
스마트스토어센터에서는 판매자가 각 옵션명, 옵션값의 조합을 직접 지정할 수 있습니다.<br>
<kbd><img width="608" alt="스마트스토어센터 사용자 인터페이스 스크린샷; 판매자가 그룹상품 판매옵션 입력을 위한 옵션 항목을 직접 작성 가능한 드롭다운 형태의 인터페이스를 담은 스크린샷 그림" src="https://github.com/user-attachments/assets/00a8664a-d786-4a9f-af14-8e4f6265176a" /></kbd>

> [!NOTE]
> #### 한 카테고리에서 다수의 판매옵션 가이드(가이드ID)를 제공할 수도 있습니다.
> 대상 카테고리에서 2개 이상의 판매옵션 가이드 선택지를 제공한다면 판매 상품에 알맞은 가이드ID 1개를 선택해야 합니다.<br>
> <kbd><img width="409" alt="스마트스토어센터 사용자 인터페이스 스크린샷; 판매자가 2개의 판매옵션 가이드 중 1개를 선택할 수 있는 드롭다운 형태의 인터페이스를 담은 스크린샷 그림" src="https://github.com/user-attachments/assets/31256ce1-831d-4e70-981e-d0457b77b502" /></kbd>

### (나) 그룹상품 단위 정보 구성
```json
{
    "groupProduct": {
        "leafCategoryId": "50002032",
        "name": "(테스트용) 시원한 생수",
        "guideId": 21,
        "minorPurchasable": true,
        "productInfoProvidedNotice": {
            "productInfoProvidedNoticeType": "ETC",
            "etc": {
                "returnCostReason": "상세 페이지 참조",
                "noRefundReason": "상세 페이지 참조",
                "qualityAssuranceStandard": "상세 페이지 참조",
                "compensationProcedure": "상세 페이지 참조",
                "troubleShootingContents": "상세 페이지 참조",
                "itemName": "상세 페이지 참조",
                "modelName": "상세 페이지 참조",
                "manufacturer": "상세 페이지 참조",
                "afterServiceDirector": "판매자"
            }
        },
        "afterServiceInfo": {
            "afterServiceTelephoneNumber": "02●●●●●●●●",
            "afterServiceGuideContent": "A/S안내..."
        },
        "commonDetailContent": "그룹상품 등록을 위한 테스트 상품입니다.<br>절대 구매하지 마세요! (실제 판매 상품이 아님)",
        "specificProducts": [],
        "smartstoreGroupChannel": {}
    }
}
```

> [!NOTE]
> #### `specificProducts` 필드 값은 _empty_ 를 허용하지 않습니다.
> 위 내용은 이해를 돕기위한 예시이며 `specificProducts` 필드 값의 각 배열 객체 구성은 아래 '(다) 판매옵션 조합별 정보 구성'에서 다룹니다.

### (다) 판매옵션 조합별 정보 구성
각 판매옵션별 구성 정보를 `specificProducts` 필드 값의 배열로 삽입합니다.

<table><tr>
    <th>(테스트용) 시원한 생수 2L, 6개</th>
    <th>(테스트용) 시원한 생수 2L, 12개</th>
</tr><tr><td valign="top">

```json
{
    "standardPurchaseOptions": [
        {
            "optionId": 51,
            "valueName": "2L"
        },
        {
            "optionId": 71,
            "valueName": "6개"
        }
    ],
    "salePrice": 6000,
    "stockQuantity": 125,
    "images": {
        "representativeImage": {
            "url": "https://.../1.jpg"
        }
    },
    "deliveryInfo": {
        "deliveryType": "DELIVERY",
        "deliveryAttributeType": "NORMAL",
        "deliveryCompany": "●●●",
        "deliveryBundleGroupUsable": true,
        "deliveryFee": {
            "deliveryFeeType": "FREE",
            "baseFee": 0
        }
    },
    "originAreaInfo": {
        "originAreaCode": "0014130"
    },
    "smartstoreChannelProduct": {
        "naverShoppingRegistration": false,
        "channelProductDisplayStatusType": "ON"
    }
}
```
</td>
<td valign="top">

```json
{
    "standardPurchaseOptions": [
        {
            "optionId": 51,
            "valueName": "2L"
        },
        {
            "optionId": 71,
            "valueName": "12개"
        }
    ],
    "salePrice": 12000,
    "stockQuantity": 86,
    "productLogistics": [
        {
            "logisticsCompanyId": "●●●"
        }
    ],
    "images": {
        "representativeImage": {
            "url": "https://.../2.jpg"
        }
    },
    "deliveryInfo": {
        "deliveryType": "DELIVERY",
        "deliveryAttributeType": "ARRIVAL_GUARANTEE",
        "deliveryCompany": "●●●",
        "deliveryBundleGroupUsable": true,
        "deliveryFee": {
            "deliveryFeeType": "FREE",
            "baseFee": 0
        }
    },
    "originAreaInfo": {
        "originAreaCode": "0014130"
    },
    "smartstoreChannelProduct": {
        "naverShoppingRegistration": false,
        "channelProductDisplayStatusType": "ON"
    }
}
```
</td></tr><tr>
    <td><ul><li><code>판매옵션</code> 용량: 2L</li><li>✅ <code>판매옵션</code> 수량: 6개</li><li>✅ 판매가: 6,000원</li><li>✅ 재고수량: 125개</li><li>✅ 상품 대표 이미지: 1.jpg</li><li>✅ 배송 속성: 일반 배송</li></td>
    <td><ul><li><code>판매옵션</code> 용량: 2L</li><li>✅ <code>판매옵션</code> 수량: 12개</li><li>✅ 판매가: 12,000원</li><li>✅ 재고수량: 86개</li><li>✅ 상품 대표 이미지: 2.jpg</li><li>✅ 배송 속성: N배송 (NFA 풀필먼트 설정)</li></td>
</tr>
</table>

> [!NOTE]
> #### 판매옵션값은 직접 입력이 가능합니다.
> 판매옵션값(`standardPurchaseOptions[n].valueName`)은 '판매 옵션 정보 조회' API로 제시하는 값 이외에도 판매자가 직접 입력하는 값으로 그룹상품 등록이 가능합니다.
> - 직접 입력 시 대상 그룹상품의 전체 또는 일부 판매옵션이 검색결과에 표시되지 않을 수 있습니다. (제시하는 판매옵션값 이용 권장)
> - '판매 옵션 정보 조회' API 반환에서 대상 옵션ID 항목의 `optionUsableUnits` 필드 값이 _null_ 이 아니라면 직접 입력하는 판매옵션값의 마지막 글자는 대상 필드의 배열 값으로 제시한 단위값(`unit` 필드 값) 중 하나를 반드시 포함하여야 합니다.
>     - 예: `optionUsableUnits[n].unit` 필드 값이 ["L", "ml"] 이라면 `valueName` 필드 값의 마지막 글자는 "L" 또는 "ml" 중 1개이어야 함 (e.g. `"valueName": "2L"`)

### 🚀 '그룹상품 등록' API 호출
준비한 API 요청 내용(Request body)을 모아 호출하세요.<br>
단, 이 가이드에서 다루는 코드는 이해를 돕기위한 예시로 실제 그룹상품 등록엔 적합하지 않습니다.<br>
판매 상품의 특성과 여러 조건 등을 고려하여 자신에게 알맞는 최고의 코드를 작성해보세요.

#### 예시
<details><summary>펼쳐보기</summary>
<pre><code>
{
    "groupProduct": {
        "leafCategoryId": "50002032",
        "name": "(테스트용) 시원한 생수",
        "guideId": 21,
        "minorPurchasable": true,
        "productInfoProvidedNotice": {
            "productInfoProvidedNoticeType": "ETC",
            "etc": {
                "returnCostReason": "상세 페이지 참조",
                "noRefundReason": "상세 페이지 참조",
                "qualityAssuranceStandard": "상세 페이지 참조",
                "compensationProcedure": "상세 페이지 참조",
                "troubleShootingContents": "상세 페이지 참조",
                "itemName": "상세 페이지 참조",
                "modelName": "상세 페이지 참조",
                "manufacturer": "상세 페이지 참조",
                "afterServiceDirector": "판매자"
            }
        },
        "afterServiceInfo": {
            "afterServiceTelephoneNumber": "02●●●●●●●●",
            "afterServiceGuideContent": "A/S안내..."
        },
        "commonDetailContent": "그룹상품 등록을 위한 테스트 상품입니다.<br>절대 구매하지 마세요! (실제 판매 상품이 아님)",
        "specificProducts": [
            {
                "standardPurchaseOptions": [
                    {
                        "optionId": 51,
                        "valueName": "2L"
                    },
                    {
                        "optionId": 71,
                        "valueName": "6개"
                    }
                ],
                "salePrice": 6000,
                "stockQuantity": 125,
                "images": {
                    "representativeImage": {
                        "url": "https://.../1.jpg"
                    }
                },
                "deliveryInfo": {
                    "deliveryType": "DELIVERY",
                    "deliveryAttributeType": "NORMAL",
                    "deliveryCompany": "●●●",
                    "deliveryBundleGroupUsable": true,
                    "deliveryFee": {
                        "deliveryFeeType": "FREE",
                        "baseFee": 0
                    }
                },
                "originAreaInfo": {
                    "originAreaCode": "0014130"
                },
                "smartstoreChannelProduct": {
                    "naverShoppingRegistration": false,
                    "channelProductDisplayStatusType": "ON"
                }
            },
            {
                "standardPurchaseOptions": [
                    {
                        "optionId": 51,
                        "valueName": "2L"
                    },
                    {
                        "optionId": 71,
                        "valueName": "12개"
                    }
                ],
                "salePrice": 12000,
                "stockQuantity": 86,
                "productLogistics": [
                    {
                        "logisticsCompanyId": "●●●"
                    }
                ],
                "images": {
                    "representativeImage": {
                        "url": "https://.../2.jpg"
                    }
                },
                "deliveryInfo": {
                    "deliveryType": "DELIVERY",
                    "deliveryAttributeType": "ARRIVAL_GUARANTEE",
                    "deliveryCompany": "●●●",
                    "deliveryBundleGroupUsable": true,
                    "deliveryFee": {
                        "deliveryFeeType": "FREE",
                        "baseFee": 0
                    }
                },
                "originAreaInfo": {
                    "originAreaCode": "0014130"
                },
                "smartstoreChannelProduct": {
                    "naverShoppingRegistration": false,
                    "channelProductDisplayStatusType": "ON"
                }
            }
        ],
        "smartstoreGroupChannel": {}
    }
}</code></pre></details>

## 3. 등록/수정 처리 결과 확인
그룹상품 등록/수정 요청은 비동기(Async) 방식으로 처리됩니다.<br>
등록/수정 요청 시점에는 처리 결과를 알 수 없으며 전용 API(그룹상품 요청 결과 조회)로 진행 경과를 확인할 수 있습니다.

> [!NOTE]
> #### 그룹상품 등록/수정 요청은 현재 스토어 당 1개 그룹상품만 처리할 수 있습니다.
> 이미 비동기 처리가 진행중인 요청건이 있으면 새 요청건을 수용할 수 없습니다.

### '그룹상품 등록', '그룹상품 수정' API의 Response
#### 요청에 성공한 경우 (HTTP 200 OK Status)
그룹상품 등록/수정 요청에 성공한 경우 HTTP Response 200 OK Status를 반환합니다.<br>
서비스 서버가 요청 내용을 대기열에 저장하였으며 곧 데이터 처리가 시작될 예정입니다.<br>
요청에 성공한 경우 Response body 내용은 아래와 같을 수 있습니다.

```json
{
    "progress": {
        "state": "QUEUED",
        "progress": 0
    }
}
```

#### 요청에 실패한 경우 (HTTP 400번대, 500번대 Status)
그룹상품 등록/수정 요청에 실패한 경우 HTTP Response 400번대, 500번대 Status를 반환합니다.<br>
- 요청 내용 내 JSON Syntax 오류가 있는 경우
- 요청 내용에서 필수 입력 필드가 누락되었거나 API 스킴 상 유효하지 않은 내용이 있는 경우
- 그룹상품 등록/수정 요청을 처리하는 서비스가 일시적으로 사용이 불가능한 경우
- 그 밖에 여러 문제로 요청 내용을 처리할 수 없는 경우

### '그룹상품 요청 결과 조회' API 이용

#### 사용 API: [상품] 그룹상품 요청 결과 조회 (`GET /v2/standard-group-products/status`)

그룹상품 등록/수정 요청 처리가 모두 완료되었다면 대상 상품의 그룹상품번호, 원상품번호, 채널상품번호 정보를 반환합니다.<br>
요청 처리 결과는 **최대 5분** 동안만 제공합니다.<br>
(이후 요청 대기열(Queue)이 초기화되며 대상 API 호출 시 `state` 필드 값이 "ERROR"인 응답을 반환)

```json
{
    "progress": {
        "state": "COMPLETED",
        "progress": 100
    },
    "groupProductNo": 50000001,
    "productNos": [
        {
            "originProductNo": 10000000001,
            "smartstoreChannelProductNo": 10000000101
        },
        {
            "originProductNo": 10000000002,
            "smartstoreChannelProductNo": 10000000102
        }
    ]
}
```

# 고급 기능 사용
## 원상품별 상품 정보 관리
같은 그룹상품에 속하더라도 개별 '스마트스토어 원상품'의 각 속성은 서로 독립적으로 관리됩니다.<br>
이를 활용하면 구매자에게 더 나은 구매 경험을 제공할 수 있습니다.

### 상품 이미지 개별 연동
'스마트스토어 원상품' 단위에 설정한 각 판매옵션과 가장 어울리는 상품 대표 이미지/추가 이미지를 등록해보세요.<br>
대상 판매옵션을 강조하여 표현한 상품 이미지를 개별 등록하면 구매자가 상품 정보를 이해하는데 큰 도움이 됩니다.

<kbd><img width="300" alt="스마트스토어 구매자 인터페이스 스크린샷; 판매옵션에 따라 정렬된 옵션 상품 화면으로 각 판매옵션별 가격, 단위당 가격, 배송 조건, 최저가 여부 등이 표시되어있으며 판매옵션별 각기 다른 상품 이미지로 구성된 인터페이스 스크린샷 그림" src="https://github.com/user-attachments/assets/40ad30fc-fabc-4426-89d3-8a08313cea6b" />
</kbd><br>
<sub><i>(위 스크린샷 이미지는 예시를 위해 구성된 화면입니다)</i></sub>

> [!TIP]
> #### 원상품 단위 관리 정보는 이 방법을 응용하여 개별 연동이 가능합니다.
> 각 판매옵션 조합별로 최적의 상품 정보를 연동해보세요.<br>
> 가령, 대상 판매옵션을 가장 잘 설명할 수 있는 각기 다른 상품상세설명 내용을 원상품 단위로 연동할 수 있습니다.<br>
> 그룹상품 단위(그룹상품 등록, 그룹상품 수정) 혹은 원상품 단위(채널 상품 수정, 원상품 수정)의 제공 API를 활용하여 최고의 상품 정보를 연동해보세요.

#### 커머스API 연동
각 '스마트스토어 원상품' 단위의 상품 대표 이미지를 별개 이미지로 게시해주시면 됩니다.
- 대상 필드: `groupProduct.specificProducts[n].images`

```json
{
    "groupProduct": {
        "specificProducts": [
            {
                "originProductNo": 10000000001,
                "images": {
                    "representativeImage": {
                        "url": "https://shop-phinf.pstatic.net/.../1.jpg"
                    }
                }
            },
            {
                "originProductNo": 10000000002,
                "images": {
                    "representativeImage": {
                        "url": "https://shop-phinf.pstatic.net/.../2.jpg"
                    }
                }
            }
        ]
    }
}
```

## 카탈로그 연결
카탈로그에 연결하면 네이버 가격비교를 이용중인 구매자가 판매 상품을 더 쉽게 찾을 수 있습니다.<br>
그룹상품의 카탈로그 정보는 판매옵션별 '스마트스토어 원상품' 단위에서 설정합니다.<br>
판매옵션에 따라 `modelOptionYn` 필드 값이 _true_ 인 옵션 단위로 동일 카탈로그 연결을 권장합니다.

> [!IMPORTANT]
> #### 매칭완료된 카탈로그는 수정할 수 없습니다.
> 카탈로그 연결은 정확한 정보로 신중하게 연결하세요.
> - [스마트스토어센터 도움말](https://help.sell.smartstore.naver.com/faq/content.help?faqId=14879)

### 판매옵션 내 카탈로그 묶음 확인
#### 사용 API: [상품] 판매 옵션 정보 조회 (`GET /v2/standard-purchase-option-guides`)

```json
{
    "optionGuides": [
        {
            "standardPurchaseOptions": [
                {
                    "optionId": 51,
                    "optionName": "용량",
                    "modelOptionYn": true,
                },
                {
                    "optionId": 71,
                    "optionName": "수량",
                    "modelOptionYn": false,
                }
            ]
        }
    ]
}
```

> [!NOTE]
> #### 모든 옵션명의 `modelOptionYn` 필드 값이 _false_ 일 수 있습니다.
> 선택한 옵션 가이드(`optionGuides` 필드 배열) 단위 내 `modelOptionYn` 필드 값이 _true_ 인 옵션명이 없다면 해당 그룹상품의 모든 판매옵션별 '스마트스토어 원상품' 단위는 동일 카탈로그 ID에 연결해야 합니다.

### 원상품 단위서 카탈로그 연결
위 예시와 같은 결과라면 판매옵션 조합 중 '용량(`51`)' 항목이 같은 옵션값을 갖는 '스마트스토어 원상품' 단위 끼리 같은 카탈로그에 연결하는 것을 권장합니다.<br>
단, 같은 옵션명(동일한 `optionId` 값)을 공유한다면 원상품별 서로 다른 카탈로그에 연결하는 것도 가능합니다.

<table>
    <tr>
        <th><code>판매옵션</code> 용량<br><sub><i>(modelOptionYn: true)</i></sub></th>
        <th><code>판매옵션</code> 수량<br><sub><i>(modelOptionYn: false)</i></sub></th>
        <th>원상품 단위</th>
        <th>카탈로그 (권장)</th>
    </tr>
    <tr>
        <td>1L</td>
        <td>6개</td>
        <td>원상품1</td>
        <td rowspan="2">카탈로그A</td>
    </tr>
    <tr>
        <td>1L</td>
        <td>9개</td>
        <td>원상품2</td>
    </tr>
    <tr>
        <td>2L</td>
        <td>3개</td>
        <td>원상품3</td>
        <td rowspan="3">카탈로그B</td>
    </tr>
    <tr>
        <td>2L</td>
        <td>9개</td>
        <td>원상품4</td>
    </tr>
    <tr>
        <td>2L</td>
        <td>12개</td>
        <td>원상품5</td>
    </tr>
    <tr>
        <td>3L</td>
        <td>6개</td>
        <td>원상품6</td>
        <td>카탈로그C</td>
    </tr>
</table>

#### 커머스API 연동
판매옵션별로 구성된 스마트스토어 원상품 단위에서 '상품 모델 ID'를 입력하여 카탈로그에 연결할 수 있습니다.
- 대상 필드: `groupProduct.specificProducts.modelInfo`

```json
{
  "groupProduct": {
      "specificProducts": [
          {
              "originProductNo": 10000000001,
              "modelInfo": {
                  "modelId": 50000000001
              }
          },
          {
              "originProductNo": 10000000002,
              "modelInfo": {
                  "modelId": 50000000001
              }
          }
      ]
  }
}
```

### 카탈로그 연결 확인
판매자가 연결을 요청한 '상품 모델 ID'는 일정한 절차를 거쳐 네이버쇼핑 카탈로그에 연결됩니다.<br>
판매 상품과 카탈로그가 정상적으로 연결된 경우 아래의 방법으로 확인할 수 있습니다.

- 이용 API:
    - [상품] 채널 상품 조회 (`GET /v2/products/channel-products/:channelProductNo`)
    - [상품] 원상품 조회 (`GET /v2/products/origin-products/:originProductNo`)
- 확인하는 방법:
    1. 대상하는 판매옵션(원상품)을 위 API로 조회합니다.
    2. '카탈로그 연결완료 여부'를 확인합니다. (_true_: 연결됨)
        - `originProduct.detailAttribute.naverShoppingSearchInfo.catalogMatchingYn` 필드
    3. (참고) '연결완료된 카탈로그 ID'로 실제 연결된 카탈로그의 ID를 확인할 수 있습니다.
        - `originProduct.detailAttribute.naverShoppingSearchInfo.matchedCatalogId` 필드

# 그룹상품 관리
그룹상품의 관리는 전용 API를 이용하는 것을 가장 권장합니다.
- **권장하는 전용 API: [상품] 그룹상품 수정 (`PUT /v2/standard-group-products/:groupProductNo`)**
- '[상품] 원상품 수정' API 또는 '[상품] 채널 상품 수정' API로도 판매옵션별 일부 항목의 관리는 가능하나 기능에 제한이 있을 수 있습니다.

## 판매옵션 관리
### 추가: '그룹상품 수정' API 활용
판매옵션의 추가는 대상하는 그룹상품의 `specificProducts` 필드 배열 값을 추가하는 형식으로 가능합니다.

1. '[상품] 그룹상품 조회 (`GET /v2/standard-group-products/:groupProductNo`)' API를 호출하여 최신의 그룹상품 정보를 조회합니다.
2. (1번 과정)에서 취득한 대상 그룹상품의 `specificProducts` 필드 배열 값에 배열 인덱스를 추가하여 새로 추가하려는 판매옵션 정보를 구성합니다.
    - 새로 추가하려는 판매옵션 정보는 `originProductNo` 필드 값이 _null_ 이어야 합니다.
3. (2번 과정)에서 수정한 데이터를 '[상품] 그룹상품 수정 (`PUT /v2/standard-group-products/:groupProductNo`)' API 호출로 요청한 다음 요청 결과를 확인합니다.

#### 판매옵션 추가 예시
아래 예시 코드에서 `specificProducts` 필드 배열 값은 아래와 같은 특징을 갖습니다.
- 첫 번째 배열(_`[0]`_)은 기존에 등록된 판매옵션입니다. (originProductNo: 10000000001)
- 두 번째 배열(_`[1]`_)은 기존에 등록된 판매옵션입니다. (originProductNo: 10000000002)
- 세 번째 배열(_`[2]`_)은 새로 등록하려는 판매옵션입니다.
```json
{
    "groupProduct": {
        "specificProducts": [
            {
                "originProductNo": 10000000001,
                "standardPurchaseOptions": [
                    {
                        "optionId": 51,
                        "valueName": "2L"
                    },
                    {
                        "optionId": 71,
                        "valueName": "6개"
                    }
                ]
            },
            {
                "originProductNo": 10000000002,
                "standardPurchaseOptions": [
                    {
                        "optionId": 51,
                        "valueName": "2L"
                    },
                    {
                        "optionId": 71,
                        "valueName": "12개"
                    }
                ]
            },
            {
                "standardPurchaseOptions": [
                    {
                        "optionId": 51,
                        "valueName": "250ml"
                    },
                    {
                        "optionId": 71,
                        "valueName": "9개"
                    }
                ]
            }
        ]
    }
}
```

### 판매옵션 원상품 제거
> [!IMPORTANT]
> #### 판매옵션이 제거되면 대상 판매옵션의 구매자 리뷰, 구매 랭킹 계산 데이터 등이 영구히 제거됩니다.
> 판매옵션을 제거하는 것은 대상 판매옵션으로 그동안 누적된 구매자 리뷰 및 Q&A 데이터, 구매 랭킹 계산에 활용하는 여러 데이터가 영구히 제거됨을 뜻합니다.<br>
> 제거된 지수는 이를 공유하는 그룹상품 단위 데이터에도 즉각 반영됩니다. 가까운 시일 이내 대상 판매옵션의 재판매 계획을 갖고 있다면 제거 대신 판매상태 전환(품절/판매중지)을 권장합니다.

그룹상품의 판매옵션으로서 속해 있는 '스마트스토어 원상품'을 '채널 상품 삭제' API 또는 '원상품 삭제' API로 제거하는 경우 대상 원상품에 해당하는 판매옵션이 그룹상품에서 제거됩니다.<br>
판매옵션 원상품을 제거하더라도 그룹상품 구조는 그대로 유지됩니다. 단, 마지막 판매옵션을 제거하여 남아있는 판매옵션이 없다면 그룹상품도 함께 제거됩니다.

## 손쉬운 판매가/상품재고 연동
상품의 판매가와 재고는 자주 갱신이 필요할 수 있습니다.
판매옵션별 판매자/상품재고는 '멀티 상품 변경' API를 활용하는 것을 권장합니다.

### '멀티 상품 변경' API 활용
- 사용 API: [상품] 멀티 상품 변경 (`PATCH /v1/products/origin-products/multi-update`)

1. '[상품] 그룹상품 조회 (`GET /v2/standard-group-products/:groupProductNo`)' API를 호출하여 최신의 그룹상품 정보를 조회합니다.
2. (1번 과정)에서 취득한 대상 그룹상품의 `specificProducts` 필드 배열 값을 순차적으로 읽어 수정하려는 판매옵션 조합의 '원상품번호'를 확인합니다.
    - 대상 필드: `groupProduct.specificProducts[n].originProductNo`
3. (2번 과정)에서 취득한 다수의 원상품번호를 대상으로 '멀티 상품 변경' API를 호출하여 여러 정보를 일괄 갱신합니다.

# 스토어 운영에서 그룹상품 활용
## [상품] API 그룹에서
### 그룹상품의 식별
#### 그룹상품 조회 API (권장)
- 그룹상품 조회: `GET /v2/standard-group-products/:groupProductNo`

그룹상품 정보를 확인할 수 있는 가장 정확한 API입니다.<br>
대상하는 그룹상품의 상세한 정보와 속한 판매옵션을 모두 확인할 수 있습니다.

#### 채널 상품 조회 API 또는 원상품 조회 API
- 채널 상품 조회: `GET /v2/products/channel-products/:channelProductNo`
- 원상품 조회: `GET /v2/products/origin-products/:originProductNo`

판매옵션별 '스마트스토어 원상품' 단위의 정보만 알고있다면 이 API를 이용하여 그룹상품번호를 확인할 수 있습니다.<br>
대상하는 상품이 그룹상품에 속한 경우 응답 값으로 `groupProduct` 필드를 반환합니다.

#### 상품 목록 조회 API
- 상품 목록 조회: `POST /v1/products/search`

이 API는 '스마트스토어 원상품' 단위로 조건에 해당하는 여러 상품 정보를 반환합니다.<br>
대상하는 상품이 그룹상품에 속한 경우 응답 값으로 `contents[n].groupProductNo` 필드를 반환합니다.

### 💡 더 빠른 그룹상품 식별을 위한 인덱싱 제안
스마트스토어에서 판매중인 상품들의 상품번호를 사용자 로컬 시스템에 미리 색인해두면 다양한 영역에서 빠른 처리가 가능합니다.<br>
평상시 판매 상품의 그룹상품번호, 원상품번호, 채널상품번호 – 3가지를 각각 색인해두어 다른 API와 빠르고 정확한 연계를 진행해보세요.

## [주문] API 그룹에서
- 조건형 상품 주문 상세 내역 조회: `GET /v1/pay-order/seller/product-orders`
- 상품 주문 상세 내역 조회: `POST /v1/pay-order/seller/product-orders/query`

### 그룹상품의 식별
#### 그룹상품번호를 활용한 식별
대상 주문건의 판매 상품이 그룹상품에 속한 경우 응답 값으로 `...productOrder.groupProductId` 필드를 반환합니다.

#### 원상품번호, 채널상품번호를 활용한 식별
모든 스마트스토어 주문건은 기본적으로 원상품번호(`...productOrder.originalProductId`)와 채널상품번호(`...productOrder.productId`)를 반환합니다.<br>
대상하는 원상품번호/채널상품번호를 매개로 그룹상품 여부 및 그룹상품의 정확한 판매옵션 정보를 판단할 수 있습니다.

### 판매옵션 식별
그룹상품은 판매옵션 조합 자체가 하나의 상품이기에 주문 데이터에서 별도의 옵션 정보를 제공하지 않습니다.

#### 원상품번호를 활용한 식별
주문 데이터 내 원상품번호(`...productOrder.originalProductId`)를 이용하여 대상 주문건에 선택된 판매옵션을 파악할 수 있습니다.

#### 주문 상품명을 활용한 식별
그룹상품에 속한 '스마트스토어 원상품'은 상품명이 "_{그룹상품 상품명}_ + _{판매옵션 옵션값 조합}_" 형식으로 자동 생성됩니다.<br>
주문 상품명(`...productOrder.productName`)을 이용하면 대상 주문건에 선택된 판매옵션을 파악할 수 있습니다.

### 💡 판매자상품코드(판매자관리코드)를 이용한 식별 제안
판매자 시스템이 자체적으로 부여한 그룹상품 또는 그룹상품 판매옵션 조합별 식별 코드를 스마트스토어 상품-주문 시스템에 활용할 수 있습니다.

> [!NOTE]
> #### 판매자상품코드의 주문 데이터 반영은 소급 적용되지 않습니다.
> 그룹상품에 입력/수정한 판매자상품코드는 변경 데이터 저장 후 신규로 체결된 주문건에서만 제공합니다.

#### 상품 정보 반영
그룹상품 등록/수정 시 판매옵션 조합별 '스마트스토어 원상품' 단위로 판매자상품코드를 입력할 수 있습니다.<br>
이 정보는 구매자의 상품 주문 및 결제 과정에서 구매자에게 표시되지 않습니다.

- 사용 API:
    - 그룹상품 등록 (`POST /v2/standard-group-products`)
    - 그룹상품 수정 (`PUT /v2/standard-group-products/:groupProductNo`)
    - 채널 상품 수정 (`PUT /v2/products/channel-products/:channelProductNo`)
    - 원상품 수정 (`PUT /v2/products/origin-products/:originProductNo`)
- 판매자상품코드 입력:
    - (그룹상품 등록/수정) `groupProduct.specificProducts[n].sellerCodeInfo.sellerManagementCode`
    - (채널 상품/원상품 수정) `originProduct.detailAttribute.sellerCodeInfo.sellerManagementCode`

#### 주문 정보에서의 반환
판매자상품코드 입력 후 체결된 주문건은 주문 데이터에서 판매자상품코드를 제공합니다.<br>
이 코드를 활용하여 스마트스토어 자체의 그룹상품번호, 원상품번호 등을 참조하지 않고 판매자 시스템에서 그룹상품 및 판매옵션 조합을 쉽게 식별할 수 있습니다.

- 판매자상품코드 반환: `...productOrder.sellerProductCode`

### 주문 데이터 예시
```json
{
    "data": {
        "contents": [
            {
                "content": {
                    "productOrder": {
                        "productOrderId": "2025030100000001",
                        "groupProductId": 50000001,
                        "productId": "10000000101",
                        "productName": "(테스트용) 시원한 생수 2L, 6개",
                        "unitPrice": 6000,
                        "productClass": "단일상품",
                        "originalProductId": "10000000001",
                        "itemNo": "10000000101",
                        "optionCode": "10000000101",
                        "optionPrice": 0
                    }
                }
            }
        ]
    }
}
```

## [문의], [정산] API 그룹에서
### 고객 문의에서 그룹상품 구분
- 고객 문의 조회: `GET /v1/pay-user/inquiries`

고객 주문 문의에서는 그룹상품 여부를 별도로 제공하지 않습니다.<br>
문의 대상 주문의 채널상품번호(`content[n]. productNo`)를 활용하여 그룹상품 및 판매옵션 조합을 식별할 수 있습니다.

### 상품 문의에서 그룹상품 구분
- 상품 문의 목록 조회: `GET /v1/contents/qnas`

상품 Q&A 문의에서는 그룹상품 여부를 별도로 제공하지 않습니다.<br>
문의 대상 상품의 채널상품번호(`contents[n].productId`)를 활용하여 그룹상품 및 판매옵션 조합을 식별할 수 있습니다.

### '건별 정산 내역 조회' API에서 그룹상품 구분
- 건별 정산 내역 조회: `GET /v1/pay-settle/settle/case`

'건별 정산 내역 조회' API에서는 그룹상품 여부를 별도로 제공하지 않습니다.<br>
주문에 대한 채널상품번호(`elements[n].productId`)를 활용하여 그룹상품 및 판매옵션 조합을 식별할 수 있습니다.

# 리소스
- [커머스API Docs](https://apicenter.commerce.naver.com/docs)
- [API 기술지원](https://github.com/commerce-api-naver)
- [커머스API 그룹상품 가이드 (PDF)](https://github.com/user-attachments/files/22505413/API-.-.API-20250924.pdf)

----

_(마지막 변경일: 2025년 9월 24일)_