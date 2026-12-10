# 내 스킨

아티팩트·HTML 시각화에 쓰는 색 토큰. 카탈로그(미리보기·복사): https://claude.ai/artifact/Jw6zcwYkMeDaV194xjs7Ac

| 파일 | 용도 |
|---|---|
| `skins.css` | 세 스킨 전부. 기본 document, `<html data-skin="momonga">`처럼 전환 |
| `document.css` | 읽는 문서(설계·리뷰). 파랑 하나 강조, 옅은 태그 |
| `momonga.css` | 시그니처: 파스텔 하늘빛 |
| `dekatsuyo.css` | 시그니처: 파스텔 노랑 |

토큰: `bg card panel ink mut line stroke key strong soft on bad badsoft warn warnsoft`

규칙
- 파스텔 스킨(momonga·dekatsuyo)의 `key`는 면에만 칠하고 그 위 글자는 `on`. 글자·얇은 선은 `strong`.
- document는 `key`를 글자로 써도 됨. 상태 태그는 `soft`/`badsoft`/`warnsoft` 배경 + 진한 글자.
- `bad`=문제, `warn`=경고는 모든 스킨 공통.

쓰는 법: Claude에게 "모몬가 스킨으로"라고 하면 이 파일 내용을 페이지 `<style>`에 넣어 만든다. 아티팩트는 외부 파일을 못 불러오므로 항상 인라인.
