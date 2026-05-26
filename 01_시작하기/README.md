# bptc 데이터 실습 패키지

부산 직장인 대상 SQL 실습용 SQLite 데이터베이스 세 종.
도시철도 + 부동산 + 주식. 약 250만 행, 23개 테이블.

---

## 패키지 구조

```
bptc_data_pack/
│
├── bptc_busan.db        (66MB)   부산 도시철도
├── bptc_stocks.db       (83MB)   한국 주식
├── bptc_realestate.db  (149MB)   부산 부동산 + 학군
│
└── student_materials/
    ├── 01_시작하기/
    │   └── README.md           이 파일
    │
    ├── 02_데이터베이스/
    │   ├── SCHEMA.sql          모든 테이블 CREATE 문
    │   ├── schemas/            DB별 ERD + 컬럼 설명 3개
    │   └── sample_queries/     DB별 샘플 쿼리 35개
    │
    ├── 03_AI활용/
    │   ├── CLAUDE.md           AI에게 첨부할 컨텍스트
    │   └── 프롬프트_템플릿.md   AI에게 SQL 시키는 패턴
    │
    └── 04_실습_가이드/
        ├── 실습_시나리오_5단계.md   강의 진행 흐름
        └── 이런것도_할수있어요.md    DB별 예시 9가지
```

---

## 5분 시작 가이드

### 1. SQLite 도구 설치

| 도구 | 비고 |
|------|------|
| DB Browser for SQLite | 무료 GUI · https://sqlitebrowser.org |
| TablePlus | 유료 (무료 제한 버전 있음) |
| VS Code + SQLite Viewer | VS Code 사용자 |
| `sqlite3` 터미널 | 명령줄 사용자 |

### 2. DB 열기

DB Browser 사용 시
1. `Open Database` → `bptc_busan.db` 선택
2. `Execute SQL` 탭에서 쿼리 실행
3. 결과를 CSV/JSON으로 내보내기

터미널 사용 시
```bash
sqlite3 bptc_busan.db
> .tables
> SELECT * FROM lines;
> .quit
```

### 3. 샘플 쿼리

`02_데이터베이스/sample_queries/` 폴더의 SQL 파일을 난이도 순서대로 실행.

---

## 데이터 요약

| DB | 메인 테이블 | 행수 | 주요 컬럼 |
|----|-----------|------|---------|
| 부산 도시철도 | daily_passengers | 645,120 | date·hour·station·passengers |
| 한국 주식 | daily_marcap | 250,547 | code·date·marcap·foreign_rate |
| 부산 부동산 매매 | apt_trade | 165,386 | aptNm·gu_name·dealAmount·excluUseAr |
| 부산 부동산 전월세 | apt_rent | 351,186 | aptNm·deposit·monthlyRent |
| 부산 학원 | academies | 6,725 | academy_name·gu_name·ipsi_count |
| 부산 학교 | schools | 615 | school_name·school_type·lat·lng |
| 부산 의료기관 | medical | 5,623 | name·category·gu_name |

합계 약 250만 행, 23개 테이블.

---

## 학습 단계 (헌법 §2)

| 단계 | 내용 |
|------|------|
| 1. 질문하기 | 본인 관심사로 시작 ("내 동네 시세 추이") |
| 2. 기획하기 | 차트 구성 설계 |
| 3. 만들기 | AI에게 SQL 요청 후 차트 생성 |
| 4. 검토하기 | AI 답변을 데이터로 검증 |
| 5. 개선하기 | 본인 회사 데이터로 변형 |

---

## AI 활용 흐름

수강생이 SQL을 직접 작성하지 않는다. 흐름은 다음과 같다.

```
1. 03_AI활용/CLAUDE.md를 AI 첫 메시지에 첨부
2. 자연어로 질문 ("해운대구 5년 시세 추이")
3. AI가 생성한 SQL을 DB Browser에 붙여넣기
4. 결과를 AI에게 전달, "차트 HTML로 만들어줘" 요청
```

자세한 프롬프트 패턴은 `03_AI활용/프롬프트_템플릿.md` 참조.

---

## 데이터 한계

### 부산 도시철도
- 1~4호선만 (동해선·부산김해경전철 제외)
- 시간 단위 1시간
- stations 테이블의 위경도 비어있음 (지도 시각화 시 별도 수집 필요)

### 한국 주식
- 공매도 데이터 없음 (KRX 정책상 일반 IP 차단)
- 분 단위·실시간 없음 (일별만)
- 펀더멘털은 월말 기준

### 부산 부동산
- 아파트 매매·전월세만 (연립·단독은 API 활용신청 별도 필요)
- 5년치 (2021-01 ~ 2026-05)
- 학원 데이터는 강좌 단위 (한 학원이 여러 강좌 보유 가능)

---

## 출처 (헌법 §3)

| 데이터 | 출처 | 라이선스 |
|--------|------|---------|
| 부산 도시철도 | 부산교통공사 (공공데이터포털) | 공공누리 1유형 |
| 한국 주식 | KRX 정보데이터시스템 + 네이버 (pykrx) | 참고용 |
| 부산 부동산 | 국토교통부 실거래가 API | 공공누리 1유형 |
| 부산 학교 | 공공데이터포털 전국초중등학교위치 | 공공누리 1유형 |
| 부산 학원 | 부산광역시교육청 학원교습소 | 공공누리 1유형 |
| 부산 의료기관 | 건강보험심사평가원 | 공공누리 1유형 |
| 부산 인구 | 행정안전부 주민등록 인구통계 | 공공누리 1유형 |

강의·교육 목적 무료 사용. 외부 배포 시 출처 표시.

---

## 문의

- SQL 막힘: AI 도구에 `02_데이터베이스/SCHEMA.sql` 첨부 후 질문
- 데이터 의문: `02_데이터베이스/schemas/` 폴더 ERD 확인
- DB 손상: 원본 파일 다시 받으면 됨 (SQLite 단일 파일 구조)
