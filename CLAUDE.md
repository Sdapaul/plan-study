# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 구조

**단일 파일 앱**: `index.html` 하나에 HTML·CSS·JS가 모두 포함되어 있다. 빌드 도구·패키지 매니저·테스트 프레임워크 없음.

외부 의존: `xlsx.full.min.js` (CDN, 엑셀 내보내기 전용).

## 실행 방법

브라우저에서 직접 열거나 로컬 서버 사용:

```
python -m http.server 8899
# → http://127.0.0.1:8899/
```

코드 변경 후 브라우저 새로고침으로 즉시 확인. 별도 빌드 단계 없음.

## 식사 시간 시스템

- **전역 기본**: `ST.config.mealBreakfast/mealLunch/mealDinner` (시 단위, 기본 7/12/18)
- **일별 오버라이드**: `ST.mealOverrides['YYYY-MM-DD']['breakfast'|'lunch'|'dinner'] = {start, end}` (시 단위 소수)
- `getMealTimes(dateStr)` → 해당 날짜의 실제 식사 시간 반환 (오버라이드 우선)
- 원형 차트에서 식사 세그먼트 클릭 → "오늘만" 또는 "전체 기본" 두 가지 수정 경로
- `mealOverrides`는 `studyPlan_v2`에 함께 저장

## 전역 상태 (`ST` 객체)

모든 앱 데이터는 `ST`에 집중:

```js
ST = {
  config:           { startDate, examDate, sleep, commute, exercise, meal, buffer, defaultPPH, includeWeekend, intensity },
  classes:          { [dow]: [{id, type, start, end, name}] },   // dow: 0=일 ~ 6=토
  subjects:         [{id, name, startPage, endPage, totalPages, pph, priority, content, colorIdx}],
  achievements:     { 'YYYY-MM-DD': { subjectId: actualPages } },
  plan:             null | { days, totalFreeH, totalNeededH, startDate, examDate, subjects },
  editingClassKey:  null | 'dow-idx',
  _circDayIdx:      undefined | number   // 원형 차트 현재 날짜 인덱스
}
```

`save()` / `loadSaved()` → `localStorage` 키 `studyPlan_v2` (자동 저장).  
명명된 저장 목록 → `localStorage` 키 `studyPlan_saves_v1` (배열).

## 탭 구조

| 탭 ID | 역할 |
|---|---|
| `tab-basic` | 날짜·수면·이동·식사 등 고정 시간 슬라이더 설정 |
| `tab-classes` | 요일별 학교 수업·학원 슬롯 관리 (복제 📋 포함) |
| `tab-subjects` | 과목 목록 (페이지 범위·속도·우선순위) |
| `tab-plan` | 계획 생성·저장/불러오기·주별·일별·원형 뷰·진도 체크 |

`switchTab(name)` 으로 전환. 탭 패널 ID: `tab-{name}`.

## 계획 생성 흐름

```
generatePlan()
  └─ buildDayList(sd, ed)          → day[] (날짜·요일·classH·freeH·classSlots)
  └─ distributePlan(subjects, days) → plan (가중치 비례 페이지 배분, intensity 곱수 적용)
  └─ renderPlan(plan)
       ├─ buildWeeklyView(plan)     → 월별 캘린더 테이블 HTML
       ├─ buildDailyView(plan)      → 일별 아코디언 HTML
       │    └─ buildTimeline(day)   → 타임라인 행 HTML (수업·식사·운동·공부 순서로 배치)
       ├─ buildCircularViewContainer() → 원형 차트 컨테이너 HTML
       └─ buildProgressSection(plan)   → 진도 체크 입력 폼 HTML
```

`distributePlan`은 `achievements` 기반으로 이미 완료된 페이지를 차감한 뒤 남은 페이지를 `priority × remaining` 가중치로 일별 배분한다. `recalcPlan()`은 오늘 이전 진도를 반영해 미래 일수만 재배분.

## 원형 차트 (`vw-circular`)

- `computeAllSegments(day)` → 해당 날의 모든 시간 블록(수면·이동·식사·운동·수업·공부·자유)을 세그먼트 배열로 반환. 공부 세그먼트는 고정 블록 사이 빈 시간에 순서대로 채움.
- `renderCircularDay(idx)` → SVG 도넛 차트 렌더링. `ST._circDayIdx`에 현재 인덱스 저장.
- `setView('circular', btn)` 호출 시 `ST._circDayIdx`가 `undefined`이면 오늘 날짜 이상인 첫 번째 일자로 자동 이동.
- 세그먼트 클릭 → `onCircSeg(i)` → `#circSegPanel`에 상세·수정 UI 표시. `editTarget` 값(`'basic'|'classes'|'subjects'`)으로 분기.
- `applyCircEdit(sliderId, lblId)` → 슬라이더 값을 `ST.config`에 반영 후 `generatePlan()` 재호출, 원형 탭 유지.

## 색상 시스템

과목 색상: `COLORS[colorIdx]` (10개 고정 hex).  
CSS 클래스 버전: `CIDX[colorIdx]` (`c0`~`c9`).  
수업 타입 색상: 학교=`#475569`, 학원=`#ea580c`.  
원형 차트 고정 색: 수면=`#818cf8`, 이동=`#94a3b8`, 식사=`#34d399`, 운동=`#fb923c`.

## 주요 유틸 함수

| 함수 | 역할 |
|---|---|
| `save()` | ST → localStorage 직렬화 |
| `setEl(id, html)` | innerHTML 단축 |
| `setVal(id, v)` | input/select value 단축 |
| `setSlider(id, lblId, v)` | 슬라이더 + 레이블 동기화 |
| `fmtDate(d)` | Date → `YYYY-MM-DD` |
| `fmtH(h)` | 소수 시간 → `HH:MM` |
| `pad(n)` | 2자리 zero-pad |
| `esc(s)` | HTML 이스케이프 |
| `donutArc(cx,cy,oR,iR,sDeg,eDeg)` | SVG 도넛 호 path 문자열 반환 |

## 저장 관련

- **자동 저장**: 모든 입력·변경 시 `save()` 호출 → `studyPlan_v2`
- **명명 저장**: `savePlanAs()` → `studyPlan_saves_v1` 배열에 push (가장 최근이 index 0)
- `loadSavedPlan(idx)` → ST 전체 교체 후 UI 갱신, `_circDayIdx` 초기화
- 저장 목록 패널: `#savedPlansPanel` (토글 `toggleSavedPanel()`)

## 코드 수정 시 주의

- **계획 재생성이 필요한 변경** (config, classes, subjects): 반드시 `save()` 후 `generatePlan()` 호출하거나 사용자에게 재생성 안내.
- **렌더 함수는 innerHTML 전체 교체** 방식 (`renderWeekGrid`, `renderSubjectList`, `renderPlan` 등) — 부분 DOM 조작 없음.
- 새 시간 블록 타입을 `computeAllSegments`에 추가하면 원형 차트 범례·통계 자동 반영.
- `buildDailyView` → `buildTimeline`은 HTML 반환 전용. 데이터가 필요하면 `computeAllSegments` 사용.
