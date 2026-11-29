# 최종 DB 구조 — 가뭄 단계 반영

`sql/dbcreate.sql` 기준 테이블 9개와 뷰 1개입니다. 회원 테이블은 독립적이며 품종별 대표 주산지 연결을 유지합니다.

## 보고서용 이미지

![최신 ERD](images/erd-after.png)

[PNG 원본](images/erd-after.png) · [변경 전·후 비교](ERD-before-after.md)

아래 Mermaid는 편집용 원본입니다. 이미지는 테이블 9개와 7개 FK 관계를 표현하며 뷰는 하단 설명을 참고하세요.


```mermaid
erDiagram
    FRUIT_CATEGORY {
        int category_id PK
        varchar category_name
    }
    PRODUCTION_AREA {
        int area_id PK
        varchar area_name
        int station_id
        enum station_type
    }
    MARKET_REGION {
        int market_id PK
        varchar market_name
        varchar kamis_region_code
    }
    FRUIT {
        int fruit_id PK
        int category_id FK
        varchar fruit_name
        varchar kamis_item_code
    }
    FRUIT_CATEGORY ||--o{ FRUIT : "category_id"
    FRUIT_VARIETY {
        int variety_id PK
        int fruit_id FK
        int area_id FK
        varchar variety_name
        varchar kamis_kind_code
        varchar unit
    }
    FRUIT ||--o{ FRUIT_VARIETY : "fruit_id"
    PRODUCTION_AREA ||--o{ FRUIT_VARIETY : "area_id"
    PRICE_MONTHLY {
        int price_id PK
        int variety_id FK
        int market_id FK
        date ym
        smallint year
        tinyint month
        enum grade
        int avg_price
        int max_price
        int min_price
    }
    FRUIT_VARIETY ||--o{ PRICE_MONTHLY : "variety_id"
    MARKET_REGION ||--o{ PRICE_MONTHLY : "market_id"
    WEATHER_MONTHLY {
        int weather_id PK
        int area_id FK
        date ym
        smallint year
        tinyint month
        decimal avg_temp
        decimal max_temp
        decimal min_temp
        decimal total_rain
        tinyint heatwave_days
        tinyint frost_days
        tinyint heavy_rain_days
        tinyint drought_level
        tinyint rainy_season_days
    }
    PRODUCTION_AREA ||--o{ WEATHER_MONTHLY : "area_id"
    RAINY_SEASON {
        int rainy_id PK
        int area_id FK
        smallint year
        date start_date
        date end_date
        tinyint season_length_days
        tinyint rain_days
        decimal total_rain
    }
    PRODUCTION_AREA ||--o{ RAINY_SEASON : "area_id"
    APP_USER {
        int user_id PK
        varchar login_id
        varchar password_hash
        datetime created_at
    }
```

## 주요 제약과 뷰

- 과일군 이름, KAMIS 품목코드, 소비도시 코드는 각각 고유합니다.
- 관측소: `(station_type, station_id)` 고유.
- 품종: `(fruit_id, kamis_kind_code)` 고유.
- 가격: `(variety_id, market_id, grade, ym)` 고유. 등급은 상품·중품·S과·M과·L과.
- 월별 기상: `(area_id, ym)` 고유. 장마 기간: `(area_id, year)` 고유.
- 회원: `login_id` 고유. 모든 FK는 ON DELETE/UPDATE RESTRICT입니다.
- `ym`은 월 1일이며 `year`, `month`와 일치해야 합니다.
- `WEATHER_MONTHLY.drought_level`: SPI3 기반 단계 0~3 또는 NULL. 연속 건조 일수가 아닙니다. 단계별 명칭과 경계값은 정제 담당자의 기준에 따르며 여기서 새로 정의하지 않습니다.
- 폭염·저온·집중호우·장마 일수는 기존처럼 해당 월 일수 이내로 검사합니다.
- `v_price_weather`: 가격 → 품종 → 품목·과일군, 소비도시, 품종의 대표 주산지를 연결하고 같은 주산지·월의 날씨를 LEFT JOIN합니다. `max_dry_streak` 대신 `drought_level`을 노출합니다. 날씨 미확보 시 NULL입니다.

## 적용 방법

- 새 설치에서는 `team01` 데이터베이스와 실행 계정의 권한을 준비한 뒤 `sql/dbcreate.sql`과 `sql/dbinsert.sql`을 순서대로 실행합니다. `dbcreate.sql`은 `USE team01;`로 대상 DB를 선택합니다. 기존 테이블이 있는 DB를 초기화할 때에는 먼저 대상 DB가 `team01`인지 확인하고 `sql/dbdrop.sql`을 실행합니다.
- 최종 `scripts/build-dbinsert.php`와 `sql/dbinsert.sql`은 `drought_level` 컬럼을 사용합니다. 월별 기상 자료 1,056행 중 SPI3 자료가 없는 98행의 값은 `NULL`이며, 나머지 행에는 0~3 단계가 저장됩니다.
- `sql/dbalter_drought_level.sql`은 이전 `max_dry_streak` 스키마를 이미 사용 중인 DB를 변경할 때의 마이그레이션 스크립트입니다. 새 설치의 drop → create → insert 절차에는 사용하지 않습니다. 이전 건조 일수에 값이 있으면 의미가 다른 가뭄 단계로 자동 변환하지 않고 중단합니다.

## 검증

ERD의 가뭄 컬럼을 변경할 당시 XAMPP MariaDB 10.4.28의 별도 테스트 DB에서 마이그레이션, 행 수 보존, 반복 실행, 제약 조건 및 뷰 조회를 확인했습니다. 이는 설계 변경 당시의 별도 시험 환경이며 최종 설치 검증의 DB 버전을 뜻하지 않습니다.

최종 통합본은 [새 XAMPP 설치 테스트](xampp-install-test.md)에서 MariaDB 10.11.16을 사용하여 drop → create → insert와 덤프 복원을 검증했습니다. 최종 데이터는 테이블 9개와 뷰 1개, 가격 5,386행, 월별 기상 1,056행, 장마 88행이며, `drought_level`이 `NULL`인 월은 98행입니다.
