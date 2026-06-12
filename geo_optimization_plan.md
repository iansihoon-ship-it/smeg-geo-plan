# J-Collection (스메그코리아) 자체 개발 쇼핑몰 맞춤형 GEO 개선 활동 계획서

제이컬렉션의 자체 개발 쇼핑몰 환경(어드민 상품 정보 필드 및 HTML 편집기)과 콘텐츠 마케팅 자산(스메거진, 이벤트 메뉴)을 활용하여 수립한 종합 GEO(생성형 엔진 최적화) 실행 계획서입니다.

---

## 1. 개요 및 필요성

* **GEO (Generative Engine Optimization)**는 ChatGPT Search, Google Gemini, Perplexity, Claude 등 생성형 AI 검색 엔진 및 대화형 챗봇에서 웹사이트의 정보가 정확하게 수집되고, 사용자의 답변 출처로 인용되거나 제품 추천 목록에 우선 노출되도록 하는 최적화 전략입니다.
* 전통적인 키워드 중심의 SEO(검색엔진 최적화)를 넘어, **AI가 정보를 읽기 쉬운 구조(LLM-Friendly)**로 웹사이트를 개선하고 **신뢰할 수 있는 데이터 출처(Authority & Structured Data)**를 제공하는 것이 핵심입니다.
* 본 계획서는 자체 개발 쇼핑몰의 특징을 살려, 프론트엔드 코드 단에서 **글로벌 규격 구조화 데이터(JSON-LD)**를 연동하고, 마케팅팀에서 **질문-답변형 HTML 콘텐츠**를 양산하도록 설계되었습니다.

---

## 2. 어드민 상품 공통 정보 필드를 활용한 온페이지(On-Page) 최적화

어드민의 '상품 공통 정보' 입력 항목들을 프론트엔드 HTML 메타 정보와 연동하여 AI 검색 크롤러에 구조화된 맥락을 제공합니다.

### A. 메타 설명 태그(Meta Description) 자동 조합 규칙 정의
* **현황**: 어드민에서 개별 상품마다 '상품명', '모델명', '대표 카테고리'를 명확하게 텍스트로 관리하고 있습니다.
* **조치 및 수정 계획 (개발팀 요청 사항)**:
  * 프론트엔드 상품 상세페이지 헤더의 `<meta name="description">`에 어드민 필드 데이터를 활용한 표준 문장이 자동으로 생성되도록 코드를 추가합니다.
  * **자동 조합 규칙**: `[상품명] ([모델명]) 공식 판매처 제이컬렉션. 스메그 [대표 카테고리 1depth > 2depth] 정품 등록 혜택 및 상세 스펙을 확인하세요.`
  * **출력 예시**: `휘슬주전자 화이트 (WKF01WH) 공식 판매처 제이컬렉션. 스메그 주방용품 > 휘슬주전자 정품 등록 혜택 및 상세 스펙을 확인하세요.`
  * **출력 위치**: 상품 상세페이지 HTML의 `<head>` 영역 내

---

## 3. 개발팀 연동용 JSON-LD 구조화 데이터 명세 (상세 가이드)

자체 개발 시스템의 이점을 극대화하여, 각 페이지 템플릿(상품 상세, 스메거진 상세, 이벤트 상세)에 데이터베이스(DB) 정보가 동적으로 연동되는 JSON-LD 스크립트를 출력하도록 설계합니다.

### A. 연동 대상 데이터베이스 필드 정의
구조화 데이터가 정상 작동하기 위해 DB 및 템플릿 단에서 준비해야 할 매핑 필드 구조입니다.

| 스키마 분류 | 스키마 속성 | 권장 매핑 데이터 (DB 필드 또는 어드민 입력값) | 필수 여부 | 비고 |
| :--- | :--- | :--- | :---: | :--- |
| **Product (상품)** | `name` | 어드민 '상품명' (예: 휘슬주전자 화이트) | **필수** | |
| | `sku` / `mpn` | 어드민 '모델명' (예: WKF01WH) | **필수** | |
| | `gtin13` | 어드민 **'ERP 상품코드 OLD' 또는 'ERP 상품코드'** | **필수** | 글로벌 바코드(EAN-13)에 해당 |
| | `price` | 어드민 '일반 판매가' (예: 283000) | **필수** | 숫자만 출력 (`283000`) |
| | `image` | 상품 대표 이미지 절대 경로 | **필수** | 프로토콜 포함 (`https://...`) |
| | `category` | 어드민 '대표 카테고리' 정보 조합 | 권장 | 예: `주방용품 > 휘슬주전자` |
| **BlogPosting (스메거진)**| `headline` | 스메거진 아티클 제목 | **필수** | |
| | `datePublished`| 아티클 최초 등록일시 | **필수** | ISO 8601 형식 (`YYYY-MM-DDThh:mm:ss+09:00`) |
| | `image` | 아티클 대표 썸네일 이미지 절대 경로 | **필수** | |
| **Event (이벤트)** | `name` | 이벤트 제목 | **필수** | |
| | `startDate` | 이벤트 시작 일자 | **필수** | YYYY-MM-DD |
| | `endDate` | 이벤트 종료 일자 | **필수** | YYYY-MM-DD |

---

### B. 페이지별 동적 렌더링 코드 템플릿

#### 1) 상품 상세페이지용 JSON-LD (`product_view.php` 등)
```php
<?php
// PHP로 DB에서 상품 데이터를 가져오는 예시 변수
$prodName     = $view_data['prod_name'];       // 어드민 '상품명' (예: 휘슬주전자 화이트)
$prodModel    = $view_data['prod_model'];      // 어드민 '모델명' (예: WKF01WH)
$prodPrice    = $view_data['prod_price'];      // 어드민 '일반 판매가' (예: 283000)
$prodCategory = $view_data['cate_name_2depth']; // 어드민 '대표 카테고리' (예: 휘슬주전자)
$prodBarcode  = $view_data['erp_code_old'];    // 어드민 'ERP 상품코드 OLD' (예: 8017709347901)
$prodImage    = $view_data['prod_img_url'];    // 상품 대표 이미지 경로
$prodDesc     = strip_tags($view_data['prod_summary']); // 상품 요약 설명
?>

<!-- JSON-LD 구조화 데이터 적용 -->
<script type="application/ld+json">
{
  "@context": "https://schema.org/",
  "@type": "Product",
  "name": "<?php echo addslashes($prodName); ?>",
  "image": [
    "https://j-collection.co.kr<?php echo $prodImage; ?>"
  ],
  "description": "<?php echo addslashes($prodDesc); ?>",
  "sku": "<?php echo $prodModel; ?>",
  "mpn": "<?php echo $prodModel; ?>",
  "gtin13": "<?php echo $prodBarcode; ?>", // 글로벌 바코드로 매핑
  "brand": {
    "@type": "Brand",
    "name": "SMEG"
  },
  "category": "주방용품 > <?php echo $prodCategory; ?>",
  "offers": {
    "@type": "Offer",
    "url": "<?php echo 'https://' . $_SERVER['HTTP_HOST'] . $_SERVER['REQUEST_URI']; ?>",
    "priceCurrency": "KRW",
    "price": "<?php echo $prodPrice; ?>",
    "availability": "https://schema.org/InStock",
    "itemCondition": "https://schema.org/NewCondition"
  }
}
</script>
```

#### 2) 스메거진 상세페이지용 JSON-LD (`smegazine_view.php` 등)
```php
<?php
// PHP로 DB에서 아티클 데이터를 가져오는 예시 변수
$articleTitle   = $article_data['title'];       // 아티클 제목
$articleThumb   = $article_data['thumbnail'];   // 아티클 대표 이미지
$articleDate    = $article_data['reg_date'];    // 아티클 등록일 (예: 2026-06-10 10:00:00)
$articleSummary = strip_tags($article_data['summary']); // 아티클 요약
$articleIsoDate = date('c', strtotime($articleDate));  // ISO 8601 형식 변환
?>

<!-- JSON-LD 구조화 데이터 적용 -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "<?php echo addslashes($articleTitle); ?>",
  "image": "https://j-collection.co.kr<?php echo $articleThumb; ?>",
  "datePublished": "<?php echo $articleIsoDate; ?>",
  "author": {
    "@type": "Organization",
    "name": "SMEG KOREA"
  },
  "description": "<?php echo addslashes($articleSummary); ?>"
}
</script>
```

#### 3) 이벤트 상세페이지용 JSON-LD (`event_view.php` 등)
```php
<?php
// PHP로 DB에서 이벤트 데이터를 가져오는 예시 변수
$eventTitle = $event_data['title'];      // 이벤트 제목
$eventStart = $event_data['start_date']; // 이벤트 시작일 (YYYY-MM-DD)
$eventEnd   = $event_data['end_date'];   // 이벤트 종료일 (YYYY-MM-DD)
$eventDesc  = strip_tags($event_data['description']); // 이벤트 내용 요약
$eventUrl   = 'https://' . $_SERVER['HTTP_HOST'] . $_SERVER['REQUEST_URI'];
?>

<!-- JSON-LD 구조화 데이터 적용 -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "<?php echo addslashes($eventTitle); ?>",
  "startDate": "<?php echo $eventStart; ?>",
  "endDate": "<?php echo $eventEnd; ?>",
  "eventAttendanceMode": "https://schema.org/OnlineEventAttendanceMode",
  "eventStatus": "https://schema.org/EventScheduled",
  "location": {
    "@type": "VirtualLocation",
    "url": "<?php echo $eventUrl; ?>"
  },
  "description": "<?php echo addslashes($eventDesc); ?>"
}
</script>
```

---

## 4. 상세 설명(상품 상세페이지) HTML 개선 가이드 (Before & After)

어드민 상품 상세 설명 등록 시 사용하는 WYSIWYG 에디터의 HTML 코드를 GEO 관점(시맨틱 태그 적용, 이미지 대체 텍스트 정교화, 스펙 정보 구조화)으로 보완합니다.

### A. HTML 소스 코드 변경 비교 (우유거품기 MFF02 예시)

#### [개선 전 - Before]
```html
<!-- 제목 태그가 div로 처리되어 의미 파악 어려움 -->
<div class="container_full comp_title_area">
    <div class="container_fixed">
        <div class="comp_title">
         더 쉽고 부드러운 거품,<br>3세대 우유거품기
        </div>
        <div class="comp_description">
   완전 분리 가능한 마그네틱 거품기와<br>안정적인 포밍 코어 가이드 구조를 적용해...
        </div>
    </div>
</div>

<!-- 타 제품의 alt 텍스트(EGF03)가 오기입되어 있는 상태 -->
<div class="image_area" data-aos="fade-up" data-aos-easing="ease-out-cubic" data-aos-duration="1000">
    <img class="only_desktop" src="/images/product_detail/MFF02/MFF02_10_pc.jpg" alt="EGF03 상품 이미지">
</div>
```

#### [개선 후 - After (GEO 최적화 반영)]
```html
<!-- 1. div 대신 h2 시맨틱 태그를 적용하여 구조적인 제목으로 변경 -->
<div class="container_full comp_title_area">
    <div class="container_fixed">
        <h2 class="comp_title" style="font-size: 2.8rem; font-weight: 600; line-height: 1.4;">
         더 쉽고 부드러운 거품, 스메그 3세대 우유거품기 MFF02
        </h2>
        <div class="comp_description">
         완전 분리 가능한 마그네틱 거품기와 안정적인 포밍 코어 가이드 구조를 적용해...
        </div>
    </div>
</div>

<!-- 2. alt 텍스트 오기 수정 및 검색 친화적으로 구체화 -->
<div class="image_area" data-aos="fade-up" data-aos-easing="ease-out-cubic" data-aos-duration="1000">
    <img class="only_desktop" src="/images/product_detail/MFF02/MFF02_10_pc.jpg" alt="스메그 3세대 우유거품기 MFF02로 만든 1잔 분량의 부드러운 라떼 아트 거품 모습">
</div>

<!-- 3. 상세페이지 최하단 추가: 자연어 AI 질의에 대응하기 위한 텍스트 FAQ 영역 삽입 -->
<div class="container_full comp_pro_faq" style="background-color: #f9f9f9; padding: 40px 0; margin-top: 50px;">
    <div class="container_fixed">
        <h3 style="font-size: 2rem; font-weight: 600; margin-bottom: 20px; border-bottom: 2px solid #333; padding-bottom: 10px;">스메그 3세대 우유거품기 MFF02 자주 묻는 질문 (FAQ)</h3>
        <dl style="margin-bottom: 15px;">
            <dt style="font-weight: 600; font-size: 1.2rem; color: #111;">Q. 스메그 우유거품기(MFF02)는 식기세척기 사용이 가능한가요?</dt>
            <dd style="margin: 5px 0 0 15px; color: #555;">A. 네, 분리 가능한 마그네틱 거품기 링과 전용 뚜껑은 식기세척기를 이용해 편리하고 위생적으로 세척하실 수 있습니다. (본체 제외)</dd>
        </dl>
        <dl style="margin-bottom: 15px;">
            <dt style="font-weight: 600; font-size: 1.2rem; color: #111;">Q. 최소 몇 ml의 우유부터 포밍이 가능한가요?</dt>
            <dd style="margin: 5px 0 0 15px; color: #555;">A. 최소 약 60ml(타사 평균 대비 50% 수준)의 소량 우유로도 낭비 없이 1인용 맞춤형 우유 거품을 조리할 수 있습니다.</dd>
        </dl>
    </div>
</div>
```

---

## 5. 스메거진 & 이벤트 콘텐츠 마케팅 운영팀 실행 가이드

### A. 스메거진 (SMEGazine) 메뉴 개선 및 최적화
1. **아티클 내 자연어 질문(Conversational Query) 소제목화**:
   * 마케터가 글을 작성할 때 단순히 제목 위주로 쓰지 않고, 사용자가 AI에 직접 검색할 법한 구문을 `<h2>` 또는 `<h3>` 태그로 명시합니다.
   * *예시*: `<h2>Q. 스메그 반자동 커피머신(EGF03)의 올바른 세척 주기와 방법은 무엇인가요?</h2>`
2. **상세페이지로 향하는 내부 앵커 링크 활성화**:
   * 아티클 본문 내에서 "스메그 반자동 커피머신" 등의 제품명이 언급될 때, 일반 텍스트가 아닌 **해당 제품 상세페이지의 URL 링크**를 앵커 텍스트로 꼭 연결합니다.
   * *예시*: "...가정용 에스프레소 머신으로 큰 사랑을 받고 있는 [스메그 반자동 에스프레소 머신 EGF03](https://j-collection.co.kr/product/product_view.php?pseq=4702)은..."

### B. 이벤트 (Event) 메뉴 개선 및 최적화
1. **이벤트 이미지 내 핵심 조건의 텍스트 병행 표기**:
   * 대다수 이벤트가 통 이미지로 올라오는데, 이미지 하단에 **[이벤트 기간, 대상 카드사, 무이자 할부 개월 수, 할인 대상 상품 모델명]**을 텍스트로 다시 명시합니다.
2. **진행 중인 이벤트와 종료된 이벤트 구분 명확화**:
   * 종료된 이벤트 페이지의 헤더나 메타 태그에는 "종료됨"을 명확히 명시하거나 스키마 상태를 업데이트하여, AI가 사용자에게 만료된 구버전 이벤트를 잘못 추천하지 않도록 관리합니다.

---

## 6. 자체 개발 쇼핑몰 맞춤형 역할 분담 (Action Item)

| 작업 영역 | 세부 액션 아이템 | 담당 주체 | 일정 |
| :--- | :--- | :--- | :---: |
| **시스템 개발** | 어드민의 '상품명', '모델명', '카테고리' 정보를 취합하여 메타 설명 태그(Description) 동적 생성 로직 적용 | 개발팀 | 1순위 (즉시) |
| **시스템 개발** | 상품 상세페이지에 동적 `Product` 스키마 적용 (ERP 상품코드 OLD를 `gtin13`에 매핑) | 개발팀 | 1순위 (즉시) |
| **시스템 개발** | 스메거진 상세페이지(`BlogPosting` 스키마) 및 이벤트 상세페이지(`Event` 스키마) 동적 생성 모듈 추가 | 개발팀 | 2순위 (1~2주 내) |
| **퍼블리싱/기획** | 상세페이지 등록 시 **제목 태그의 `h2` 전환**, **`alt` 오기 수정(MFF02 소스 내 EGF03 텍스트 등)** 및 **자연어 FAQ 세션** 반영 | 콘텐츠/운영팀 | 2순위 (즉시 적용) |
| **콘텐츠 마케팅** | 스메거진 신규 아티클 작성 시 **소제목 질문형 배치** 및 **상세페이지 내부 앵커 링크 연동** 적용 | 콘텐츠 마케팅팀 | 2순위 (정기 진행) |
