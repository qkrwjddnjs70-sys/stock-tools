# stock-tools — Claude Code 플러그인

종목 매수 여부를 애널리스트 리포트 수준으로 종합 검토하는 딥 스킬.

## 포함 스킬
- **stock-buy-review** — 0~6단계 파이프라인: 최신 실적 웹검증 → 섹터 심층 → 분기 실적 해부 → 경쟁사 비교+피어 목표가 랭킹 → DCF·선행PER 2-track 밸류에이션(football field) → 촉매·기술적 → 종합 매수판단. 한/미 시장 자동 판별.

## 명령
- `/매수검토 [종목]` · `/buy-review [ticker]`

## 설치
```
/plugin marketplace add qkrwjddnjs70-sys/stock-tools
/plugin install stock-tools
```

## 사용
- 자연어: "삼성전자 매수검토해줘", "NVDA 사도 될까"
- 슬래시: `/매수검토 SK하이닉스`
