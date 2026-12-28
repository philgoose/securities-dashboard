# hanwah
증권 대쉬보드

## 2026-12-28 · 사용자 중심 개선

시장 위젯과 개인 메모를 나눠 확인합니다.

**[사용 안내 및 직접 검수 도구 열기](guide.html)** — 단계별 시나리오, 검수 체크리스트, 검수 TXT 내려받기.

### 실제 사용 흐름
1. 데이터 출처와 시각 확인
2. 시장 지표 비교
3. 가상 투자 관찰 메모
4. 원문 대조

### 검수할 항목
- [ ] 외부 차트 로딩 실패
- [ ] 접속 없이 열기
- [ ] 기록 저장 오류
- [ ] 모바일 화면

### 사용 범위
실시간 보장 없음. 외부 위젯이 지연되거나 로딩에 실패할 수 있고, 화면은 투자 자문이 아닙니다.

공식 원문 확인: [KRX 정보데이터시스템](https://data.krx.co.kr/) · [금융감독원 DART](https://dart.fss.or.kr/)

### UI/UX 참고 자료
- [Primer CSS](https://github.com/primer/css) — 디자인 토큰과 명확한 컨트롤 계층 참고 (MIT).
- [Tabler](https://github.com/tabler/tabler) — 반응형 대시보드·카드·상태 표시 패턴 참고.
- [W3C WCAG 2.2: Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible), [Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) — 키보드 초점과 조작 대상 크기 참고.

위 자료의 설계 원칙만 참고하여 자체 코드를 작성했으며 원본 UI·이미지·라이브러리 코드의 복제나 새로운 외부 의존성 추가는 하지 않았습니다.

