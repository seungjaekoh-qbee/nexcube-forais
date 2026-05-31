# NewEMS 데이터 레이어 맵

## 구조
- [[L1-Raw]] — 사람이 직접 입력한 원천값 (이름, 단가, 날짜 등)
- [[L2-Aggregated]] — L1 단순 연산 (합계, 카운트, 곱)
- [[L3-Derived]] — L2 조합 1차 파생 (월매출, 평균단가 등)
- [[L4-Composite]] — L3 조합 복합 지표 (학생당 매출, 지점 성과)
- [[L5-Index]] — L4 이상 고차 합성 (랭킹, 성과지수)
- [[L6-KPI]] — 최고차 경영지표 (대시보드 최종값)

## 핵심 원칙
> 집계(count/sum/avg)가 들어간 순간 L2다. L1은 항상 row 1개 단위.

## 사업 도메인
- [[_tables/TStudent]] — 학생
- [[_tables/TStaff]] — 직원
- [[_tables/TFacility]] — 기관/지점
- [[_tables/TStudentCounsel]] — 상담
- [[_tables/TStudentTutoring]] — 과외/수업
- [[_tables/TTutorInfo]] — 튜터
- [[_tables/TTradeInfo]] — 거래/로열티
- [[_tables/TApprDoc]] — 전자결재
