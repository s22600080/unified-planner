# unified-planner

커리큘럼 루틴 워크스페이스 + 디지털 플래너를 하나로 통합한 **단일 HTML 웹 앱**.

## 소개

2026-12-03 통합(G-40): `digital_planner (1).html`의 5일 주간표를 커리큘럼 루틴 워크스페이스 앱에 탭으로 추가했습니다. 원본 2개는 그대로 보존하고, 산출물은 `index.html` 한 파일로 동작합니다.

- 통합 소스(읽기 전용): `digital_planner (1).html`, `curriculum-routine/index.html`
- 산출물: `index.html` (~154 KB, 외부 라이브러리 없음)
- 원본 백업: `_backup/` (저장소에는 포함하지 않음)

## 주요 기능

- 오늘 / 주간 / 목표 / 계획 / 공부 / 통계 / 설정 탭
- `🗓️ 주간 플래너` 탭 — 디지털 플래너 레이아웃 + 고정 일정·학습 슬롯 자동 연동
- 데이터 격리: 통합 앱은 `cr1`(`cr1_bk`, `cr1_fx`, `cr1_tm`, `cr1_ts`) 키 사용
- 서버 불필요 — 브라우저에서 바로 실행

## 원본 워크스페이스 HTML (workspace/)

통합 전 원본 파일을 참고용으로 보관합니다. 실행은 루트 index.html을 사용하세요.

- workspace/커리큘럼 루틴 워크스페이스 최종.html — 워크스페이스 최종본
- workspace/커리큘럼 루틴 워크스페이스 루틴실제.html — 실기본
- workspace/MyCurren_통합_플래너_v2.html — MyCurren 통합 플래너 v2

## 기술 스택

HTML + CSS + Vanilla JavaScript (단일 파일), `localStorage` 영속화

## 설치 / 실행

설치가 필요 없습니다.

```bash
# 방법 1) 파일을 더블클릭
# 방법 2) 정적 서버
npx serve .
```

또는 Vercel 정적 배포: `https://unified-planner-steel.vercel.app`

## 라이선스

MIT
