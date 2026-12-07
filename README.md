# PAPAYA, 리뷰 텍스트 감성 분석 기반 음식점 추천 서비스

음식점 리뷰 본문을 한국어 NLP 모델로 분석해 `0.5~5.0점`의 점수로 정량화하고, 이 점수를 음식점 검색과 지도, 상세 페이지에 연결한 웹 서비스입니다. Spring Boot 웹 서버, FastAPI 추론 서버, MySQL, 데이터 적재 컨테이너를 Docker Compose 4개 컨테이너로 묶어 한 번의 명령으로 구동하도록 구성했습니다.

| 항목 | 내용 |
|---|---|
| 기간 | 2024.10 ~ 2024.12 (저장소 첫 커밋 2024-10-11) |
| 성격 | 서경 SW 아카데미 AI/빅데이터 과정 기업 연계 프로젝트 |
| 저장소 | https://github.com/MoonSeokPyo/Papaya_nlpApp |
| 담당 범위 | Docker Compose 구성, 공공 음식점 데이터 정제와 DB 적재, KcELECTRA 회귀 모델과 FastAPI 서빙, 클라우드 배포와 장애 대응, Spring Boot 재구성(이슈 #23, #25) |

## 1. 문제 정의

별점만으로는 음식점의 실제 만족도를 믿기 어렵습니다. 별점 조작이 있을 수 있고, 리뷰 본문은 불만인데 별점은 높게 남기는 식의 본문과 별점 불일치도 흔합니다. 이 프로젝트는 별점이 아니라 리뷰 텍스트 자체를 모델에 입력해 `0.5~5.0점`을 예측하고, 음식점별 평균 점수와 리뷰 수를 계산해 보여 주는 방식으로 이 문제에 접근했습니다.

## 2. 시스템 구성

기존 시스템 구성도입니다.

![시스템 구성도](https://github.com/user-attachments/assets/295baf18-f7bc-4362-8e32-a86c4cb83cfe)

### Docker Compose 4컨테이너 아키텍처

```mermaid
flowchart LR
    user["사용자 브라우저"]
    kakao["Kakao Maps SDK"]
    subgraph compose["Docker Compose (기본 네트워크, 컨테이너 이름으로 통신)"]
        papaya["papaya<br/>Spring Boot, 호스트 8080"]
        review["analyze_review<br/>FastAPI + KcELECTRA, 호스트 8000"]
        creator["restaurant_table_creator<br/>Python, 1회 실행 후 종료"]
        mysql[("mysql<br/>MySQL 9, 127.0.0.1:3306")]
    end
    csv["07_24_P_CSV 폴더<br/>(Google Drive 아티팩트)"]
    model["kcelectra_regression_model.pt<br/>(Google Drive 아티팩트)"]

    user -->|"HTTP 8080"| papaya
    user -.->|"지도 SDK 로드"| kakao
    papaya -->|"JPA"| mysql
    papaya -->|"POST analyze_review:8000/analyze_review/"| review
    creator -->|"CSV 정제 후 테이블 적재"| mysql
    csv -.->|"볼륨 마운트 ./python/sql"| creator
    model -.->|"이미지 빌드 시 복사"| review
```

기동 순서는 `docker-compose.yml`의 `depends_on`으로 제어합니다. `papaya`는 `mysql`이 시작되고 `restaurant_table_creator`가 `service_completed_successfully`로 정상 종료한 뒤에 올라옵니다. 웹 서버가 추론 서버를 부를 때는 `127.0.0.1`이 아니라 컨테이너 이름 `analyze_review`를 사용합니다(`ReviewService`의 `FASTAPI_URL`).

### 데이터와 AI 파이프라인

```mermaid
flowchart TD
    A["공공 음식점 CSV 5종<br/>localdata.go.kr"] --> B["영업상태구분코드 1 필터링<br/>컬럼 선택과 이름 변경"]
    B --> C["restauranttable"]
    D["Kakao API로 수집한 좌표 CSV"] --> E["gpscoordinates<br/>restaurant_id 외래키"]
    F["Selenium과 BeautifulSoup으로 수집한 리뷰"] --> G["analyze_csv.py<br/>KcELECTRAForRegression 추론"]
    G --> H["predict_review.csv<br/>review, score"]
    H --> I["reviews<br/>score DECIMAL(3,1)"]
    H --> J["scores<br/>review_count, average_score"]
    C --> K["Spring Boot JPA 엔티티<br/>Restaurant, GPS, Review, Score"]
    E --> K
    I --> K
    J --> K
```

## 3. 기술 스택

| 영역 | 기술 | 근거 파일 |
|---|---|---|
| 웹 서버 | Java 21, Spring Boot 3.4.0, Spring Web, Thymeleaf, Spring Data JPA | `papaya/pom.xml` |
| 인증 | Spring Security, OAuth2 Client (Google, Naver), 이메일 폼 로그인 | `Config.java`, `CustomOAuth2UserService.java` |
| 빌드 | Maven (Wrapper 포함), Lombok | `papaya/pom.xml`, `papaya/mvnw` |
| 프런트엔드 | Thymeleaf 템플릿, HTML/CSS/JavaScript, Bootstrap, Font Awesome, Kakao Maps JavaScript SDK(`libraries=services`) | `papaya/src/main/resources/` |
| AI 추론 서버 | Python 3.12, FastAPI 0.115.5, Uvicorn 0.32.1, Pydantic 2.10.1 | `python/analyze_review/requirements.txt`, `Dockerfile` |
| 모델 | `beomi/KcELECTRA-base-v2022`, PyTorch 2.4.1, Transformers 4.46.3 | `analyze_review.py`, `requirements.txt` |
| 데이터 적재 | Python 3.12, pandas 2.2.3, SQLAlchemy 2.0.36, PyMySQL 1.1.1, NumPy 2.1.3 | `python/sql/requirements.txt` |
| 데이터베이스 | MySQL 9 | `docker-compose.yml` |
| 수집 | Selenium, BeautifulSoup4, webdriver-manager | `python/crawling/` |
| 인프라 | Docker, Docker Compose, KT Cloud VM (Ubuntu 24.04) 배포 | `docker-compose.yml`, 이슈 #17 |

`analyze_review` 이미지는 `continuumio/miniconda3` 기반이며 conda로 Python 3.12와 `pytorch-cuda=12.4` 빌드를 설치하고, `tokenizers` 빌드에 필요한 Rust를 rustup으로 설치합니다. 코드는 CUDA가 있으면 GPU를, 없으면 CPU를 사용합니다.

## 4. 핵심 기능

### 서비스 기능

- 음식점 키워드 검색: 페이지 `/restaurants/search`, JSON API `/api/restaurants/search`(이름, 주소, 전화번호, 위도, 경도 반환)
- 음식점 상세 페이지 `/restaurant/{id}`: 도로명과 지번 주소, 위도와 경도, Kakao 지도 마커, 리뷰 목록, 평균 점수 표시
- 지도 페이지 `/map`: Kakao Maps SDK 기반 지도
- AI 리뷰 분석 시연 `/aitest`: 입력한 리뷰를 `POST /submitReview`로 보내 점수를 받음(빈 입력과 500자 초과는 400 응답)
- 로그인: 이메일 폼 로그인과 Google, Naver OAuth2 로그인(`PageUser` 엔티티에 사용자 저장)

### AI 파이프라인

| 단계 | 내용 |
|---|---|
| 라벨 없는 리뷰 문제 | 수집한 리뷰에는 학습용 점수가 없어 바른(Bareun) 형태소 분석기로 전처리한 뒤 KNU 한국어 감성사전으로 pseudo-label을 만들어 학습에 사용 (프로젝트 기록 기준, 학습 노트북은 저장소 밖) |
| 모델 구조 | `KcELECTRAForRegression`: `beomi/KcELECTRA-base-v2022`의 `[CLS]` 임베딩 위에 `nn.Linear(hidden_size, 1)` 회귀 헤드를 얹고 `MSELoss`로 학습 (`analyze_review.py`) |
| 후처리 | 예측값을 `round(score * 2) / 2`로 0.5 단위 반올림하고 `max(0.5, min(5.0, ...))`로 `[0.5, 5.0]` 범위로 제한 |
| 서빙 | FastAPI REST API. `POST /analyze_review/`에 `{"review": "..."}`를 보내면 `{"predicted_score": 4.0}` 형태로 응답, `GET /test/`로 동작 확인 |
| 배치 추론 | `python/sql/analyze_csv.py`가 `review_list.csv`의 리뷰 전체에 모델을 적용해 `predict_review.csv`를 생성 |

### 데이터 처리

- 공공데이터(localdata.go.kr)의 음식점 CSV 5종 중 관광식당, 일반음식점, 휴게음식점 3종을 사용하고 `영업상태구분코드`가 1(영업)인 행만 남김(`RestaurantTableCreate.py`)
- 좌표 컬럼은 CSV 원본이 아니라 Kakao API로 별도 수집한 `restaurant_data.csv`를 사용하고, 결측값은 -1로 채움
- 테이블 분리: `restauranttable`(음식점 기본 정보), `gpscoordinates`(위도, 경도 `DECIMAL(10,6)`, `restaurant_id` 외래키), `reviews`(`score DECIMAL(3,1)`), `scores`(`review_count`, `average_score DECIMAL(3,2)`). 세 보조 테이블 모두 `restauranttable.id`를 참조하는 외래키를 가짐
- 적재 전에 기존 외래키 존재 여부를 조회해 삭제한 뒤 테이블을 `replace`로 다시 만들어 반복 실행해도 같은 상태가 되도록 구성

## 5. 디렉터리 구조

```text
Papaya_nlpApp/
├── docker-compose.yml              # mysql, restaurant_table_creator, papaya, analyze_review
├── .env.example                    # 환경변수 템플릿
├── README.md
├── .gitignore
├── .github/ISSUE_TEMPLATE/         # 이슈 템플릿
├── papaya/                         # Spring Boot 웹 서버
│   ├── Dockerfile                  # maven 빌드 후 amazoncorretto:21 로 실행
│   ├── pom.xml, mvnw, mvnw.cmd
│   └── src/
│       ├── main/java/msp/papaya/
│       │   ├── PapayaApplication.java
│       │   ├── config/             # Config (Security, RestTemplate)
│       │   ├── controller/         # Page, Restaurant, Review, Score, Login, Test
│       │   ├── model/              # Restaurant, GPS, Review, Score, PageUser, DTO
│       │   ├── repository/
│       │   └── service/            # RestaurantService, ReviewService, ScoreService, CustomOAuth2UserService
│       ├── main/resources/
│       │   ├── application.properties
│       │   ├── static/             # css, js, img, webfonts
│       │   └── templates/          # index, map, restaurant, restaurants_list, aitest 등
│       └── test/java/msp/papaya/PapayaApplicationTests.java
└── python/
    ├── analyze_review/             # FastAPI 추론 서버
    │   ├── Dockerfile
    │   ├── analyze_review.py
    │   └── requirements.txt
    ├── sql/                        # 공공 데이터 정제와 DB 적재
    │   ├── Dockerfile
    │   ├── RestaurantTableCreate.py
    │   ├── analyze_csv.py          # 배치 추론
    │   └── requirements.txt
    └── crawling/                   # 리뷰와 좌표 수집
        ├── crawl.py, crawl_kakao.py, crawl_navermap.py
        └── import_from_sql.py
```

저장소에 없는 대용량 아티팩트는 Google Drive에서 받아 아래 위치에 두어야 합니다.

```text
python/analyze_review/kcelectra_regression_model.pt
python/sql/07_24_P_CSV/            # 공공 음식점 CSV 5종, restaurant_data.csv, predict_review.csv
```

## 6. 실행 방법

### 사전 준비

- Docker와 Docker Compose v2, Git
- 첫 빌드는 conda로 PyTorch를 설치하므로 시간이 오래 걸립니다. NVIDIA GPU가 없으면 CPU로 추론합니다.
- Kakao Developers 앱 키, Google과 Naver OAuth 클라이언트 등록 값(코드에 OAuth2 로그인이 포함되어 있어 클라이언트 등록 값이 필요하다고 이슈 #25에 안내되어 있습니다)

### 절차

```bash
# 1. 클론
git clone https://github.com/MoonSeokPyo/Papaya_nlpApp.git
cd Papaya_nlpApp

# 2. 대용량 아티팩트 배치 (아래 Google Drive 링크에서 내려받아 위 경로에 그대로 둠)
#    https://drive.google.com/drive/folders/1q4H2f1HI5A0JkM15lDoTadeVe3G0zkyW?usp=drive_link

# 3. 환경변수 파일 작성 (.env 는 .gitignore 로 커밋되지 않음)
cp .env.example .env
#    .env 를 열어 비밀번호와 키를 직접 입력

# 4. 빌드와 실행
docker compose up --build
```

접속 주소는 다음과 같습니다.

| 서비스 | 주소 |
|---|---|
| 웹 서비스 | http://localhost:8080 |
| FastAPI 문서 | http://localhost:8000/docs |
| AI 분석 API 테스트 | `curl -X POST http://localhost:8000/analyze_review/ -H "Content-Type: application/json" -d '{"review":"음식이 맛있다."}'` |

### 환경변수 템플릿

`.env.example`에는 값을 넣지 않은 키 이름만 둡니다. 실제 값은 로컬 `.env`에만 입력하고 저장소에 올리지 않습니다.

```dotenv
# MySQL
MYSQL_ROOT_PASSWORD=
MYSQL_DATABASE=papayadb

# Kakao Developers (지도 SDK 키)
KAKAO_API_KEY=

# OAuth2 클라이언트 (Google, Naver)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
NAVER_CLIENT_ID=
NAVER_CLIENT_SECRET=
```

## 7. 트러블슈팅 요약

| 문제 | 원인 추적 | 해결 |
|---|---|---|
| 컨테이너 간 통신 실패 | 웹 서버가 추론 서버를 `127.0.0.1:8000`으로 호출하면 컨테이너 내부 루프백에 접속하게 됨 (이슈 #19) | 4개 컨테이너를 하나의 Compose 네트워크로 묶고 호출 주소를 컨테이너 이름 `analyze_review`로 변경, `depends_on`의 `service_completed_successfully`로 적재 완료 후 웹 서버 기동 |
| `restaurant_table_creator`가 `exit 1`로 중단 (이슈 #20) | `pd.read_csv`에서 오류가 나 인코딩 문제로 추정하고 `utf-8`을 지정했지만 해결되지 않음. 이슈 #4에서 CSV 5개의 내용이 Git LFS 포인터 텍스트(`version https://git-lfs...`)였던 점과 대조해 원본 대신 포인터 파일이 컨테이너에 유입된 것이 원인임을 확인 | SSH로 원본 파일을 직접 전송해 빌드 성공 |
| Git LFS 용량 한도 초과 (이슈 #12) | LFS 무료 한도 1GB를 대용량 CSV 업로드로 초과(약 1.5GB 사용으로 기록) | 100MB 이상 파일은 Git에 올리지 않기로 하고(커밋 `NO Git LFS #12`) Google Drive 공유로 전환, README에 내려받을 파일과 배치 경로 기록 |
| KT Cloud VM에서 `git clone` 실패 (이슈 #17) | 방화벽에서 HTTPS 443 포트가 닫혀 있었고, 추가로 DNS 53 포트도 차단되어 있었음 | 443 포트 개방 후 DNS 포트는 엔지니어 문의로 개방, 접속은 기본 IP가 아닌 공인 IP로 SSH 사용 |
| `transformers` 설치 실패 (이슈 #16) | 의존 패키지 `tokenizers`가 Rust로 작성되어 Rust 컴파일러가 필요 | `analyze_review/Dockerfile`에 `build-essential`과 rustup 설치 단계를 추가하고 `PATH`에 `~/.cargo/bin` 등록 |
| 로컬 GPU 학습 환경 (프로젝트 기록 기준) | Windows에서 CUDA와 cuDNN 버전 충돌로 GPU가 인식되지 않아 WSL2(Ubuntu)로 전환했고(커밋 `wsl2를 통한 tensorflow - gpu 연결 성공`), 이후 구형 GTX 1050에서는 1회 학습이 약 4일 걸림 | Google Colab GPU로 학습 환경을 옮겨 수 시간 내 완료 |

## 8. 회고와 향후 개선 계획

### 모델 과적합 분석과 검증 보강

초기 Colab 5 epoch 파인튜닝 실험(총 5,000건, 학습 4,000건과 검증 1,000건, 분류 헤드 기준)에서 학습 손실이 1.109에서 `0.243`까지 내려간 반면 검증 손실은 `0.688`로 벌어져 과적합 징후가 보였습니다(프로젝트 기록 기준). 프런트엔드 재구현 일정 때문에 조기 종료, 하이퍼파라미터 조정, 정량 평가 지표를 충분히 보강하지 못했습니다. 다음 단계에서는 다음을 적용할 계획입니다.

- 조기 종료와 드롭아웃 조정, 검증 곡선 기록
- 회귀 모델에 맞는 MAE, RMSE와 구간별 F1 같은 정량 지표
- pseudo-label 품질 검증(사람이 라벨링한 소규모 평가셋과 비교)
- 형태소 분석을 추론에 추가할 경우 서비스 지연 시간 측정

### 계층 분리 설계

'음식점 평균 점수' 기능을 나중에 추가하면서 엔티티, DTO, API 응답 구조를 연쇄적으로 고쳐야 했습니다. 현재 컨트롤러가 엔티티를 그대로 JSON으로 반환하는 구조(`RestaurantController`)이므로, 다음 프로젝트에서는 요청과 응답 DTO, 서비스 계층, 저장소 계층의 책임을 먼저 나누고 API 명세를 확정한 뒤 구현하겠습니다.

### 브랜치 전략과 CI/CD

GitHub Issue는 기능 단위로 활용했지만 브랜치 전략과 자동화 파이프라인은 갖추지 못했습니다. 이후에는 `main`과 기능 브랜치를 분리한 PR 리뷰 흐름, 빌드와 테스트를 돌리는 CI, 이미지 빌드와 배포를 자동화하는 CD를 도입하겠습니다. 현재 테스트는 컨텍스트 로드 확인 1개뿐이므로 서비스 계층 단위 테스트부터 늘릴 계획입니다.

### 시크릿 관리

초기 개발 단계에서 설정 파일에 접속 정보와 API 키를 직접 넣었던 점을 회고하며, 환경변수와 `.env.example` 방식으로 분리했습니다. 이후에는 Secret scanning과 pre-commit 검사를 기본으로 켜 두겠습니다.
