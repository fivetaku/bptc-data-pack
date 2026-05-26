# bptc-data-pack

부산 직장인 대상 SQL · AI 활용 실습용 SQLite 데이터 패키지.

도시철도 · 부동산 · 주식 — 약 **240만 행, 23개 테이블**.

---

## 빠른 시작

### 1단계 · 데이터 압축 풀기

DB 파일은 `02_데이터베이스/압축/bptc_all.zip` (68MB)에 들어있습니다.
같은 폴더에서 압축 해제하면 DB 3종이 `02_데이터베이스/`에 펼쳐집니다.

```bash
cd 02_데이터베이스
unzip 압축/bptc_all.zip
```

압축 해제 후 생기는 파일:
```
02_데이터베이스/
├── bptc_busan.db        66 MB   부산 도시철도
├── bptc_stocks.db       83 MB   한국 주식
└── bptc_realestate.db  149 MB   부산 부동산 + 학군
```

### 2단계 · SQLite 도구 설치

| 도구 | 비고 |
|------|------|
| DB Browser for SQLite | 무료 GUI · https://sqlitebrowser.org |
| TablePlus | 유료 (무료 제한 버전 있음) |
| VS Code + SQLite Viewer | VS Code 사용자 |

### 3단계 · 첫 쿼리

DB Browser에서 `bptc_busan.db` 열기 → `Execute SQL`:

```sql
SELECT station_name, ROUND(AVG(passengers), 0) as 평균
FROM daily_passengers
WHERE station_name = '서면' AND direction = 'board'
GROUP BY hour
ORDER BY hour;
```

자세한 시작 가이드는 [`01_시작하기/README.md`](01_시작하기/README.md).

---

## 폴더 구조

```
bptc-data-pack/
├── 01_시작하기/
│   └── README.md                   설치·시작 가이드
│
├── 02_데이터베이스/
│   ├── SCHEMA.sql                  모든 테이블 CREATE 문 (AI 첨부용)
│   ├── 압축/
│   │   └── bptc_all.zip            DB 3종 통합 압축 (68MB)
│   ├── schemas/                    DB별 ERD + 컬럼 설명 3개
│   └── sample_queries/             샘플 쿼리 35개 (난이도 단계별)
│
├── 03_AI활용/
│   ├── CLAUDE.md                   AI에게 첨부할 컨텍스트
│   └── 프롬프트_템플릿.md           AI에게 SQL 시키는 패턴
│
└── 04_실습_가이드/
    ├── 실습_시나리오_5단계.md       강의 진행 흐름
    └── 이런것도_할수있어요.md        DB별 분석 예시 9가지
```

---

## AI에게 SQL 시키기

이 패키지의 핵심 흐름은 **"SQL을 외우지 말고 AI에게 시킨다"**.

```
1. AI 새 대화 → 03_AI활용/CLAUDE.md 첨부
2. 자연어로 질문 ("해운대구 5년 시세 추이 보여줘")
3. AI가 생성한 SQL을 DB Browser에 붙여넣기
4. 결과 → "Plotly HTML 차트로 만들어줘" 요청
```

자세한 프롬프트 패턴은 [`03_AI활용/프롬프트_템플릿.md`](03_AI활용/프롬프트_템플릿.md).

---

## 데이터 출처

| 데이터 | 출처 | 라이선스 |
|--------|------|---------|
| 부산 도시철도 | 부산교통공사 (공공데이터포털) | 공공누리 1유형 |
| 한국 주식 | KRX 정보데이터시스템 + 네이버 (pykrx) | 참고용 |
| 부산 부동산 | 국토교통부 실거래가 API | 공공누리 1유형 |
| 부산 학교 | 공공데이터포털 전국초중등학교위치 | 공공누리 1유형 |
| 부산 학원 | 부산광역시교육청 학원교습소 | 공공누리 1유형 |
| 부산 의료기관 | 건강보험심사평가원 | 공공누리 1유형 |
| 부산 인구 | 행정안전부 주민등록 인구통계 | 공공누리 1유형 |

교육·강의 목적 자유 사용. 외부 배포 시 출처 표시.

---

## 데이터 한계

- **부산 도시철도** — 1~4호선만 (동해선·부산김해경전철 제외), stations 테이블 위경도 비어있음
- **한국 주식** — 공매도 데이터 없음(KRX 정책상 차단), 일별만 (분 단위 없음)
- **부산 부동산** — 아파트 매매·전월세만 (연립·단독 제외), 5년치 (2021-01 ~ 2026-05)

---

## 라이선스

코드 · 문서: 강의·교육 자유 사용.
데이터: 위 출처별 라이선스 따름.
