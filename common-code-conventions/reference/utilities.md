# 유틸리티 함수 — es-toolkit 우선

배열·객체·문자열 조작, 함수 제어(debounce/throttle) 등 범용 유틸리티는 **직접 구현하지 않고 [es-toolkit](https://www.npmjs.com/package/es-toolkit)이 지원하는 함수를 우선 사용**한다.

## 원칙

- es-toolkit에 동일한 기능이 있으면 직접 구현하지 않는다. 직접 구현은 테스트·엣지 케이스·유지보수 비용을 매번 다시 떠안는다.
- lodash 등 다른 유틸리티 라이브러리를 새로 도입하지 않는다. 기본 유틸리티 라이브러리는 es-toolkit이다.
- es-toolkit에 없는 도메인 전용 로직만 직접 작성한다.

## 자주 쓰는 대응표

| 하고 싶은 것 | 직접 구현 대신 | import |
|------|------|------|
| 배열 중복 제거 | `uniq`, `uniqBy` | `es-toolkit` |
| 키 기준 그룹화 | `groupBy` | `es-toolkit` |
| 객체 깊은 복사 | `cloneDeep` | `es-toolkit` |
| 객체 깊은 병합 | `merge` | `es-toolkit` |
| 특정 키만 추출/제외 | `pick`, `omit` | `es-toolkit` |
| 디바운스 / 스로틀 | `debounce`, `throttle` | `es-toolkit/function` |

> 전체 목록과 정확한 시그니처는 [es-toolkit 문서](https://es-toolkit.dev)를 참조한다.

## 사용 예시

```ts
// Bad — 직접 구현
function uniqueIds(ids: number[]) {
  const result: number[] = [];
  ids.forEach((id) => {
    if (!result.includes(id)) {
      result.push(id);
    }
  });
  return result;
}

// Good — es-toolkit 사용
import { uniq } from 'es-toolkit';

const uniqueIds = uniq(ids);
```

```ts
// Bad — 직접 구현한 그룹화
const grouped: Record<string, Run[]> = {};
runs.forEach((run) => {
  const key = run.date;
  if (!grouped[key]) {
    grouped[key] = [];
  }
  grouped[key].push(run);
});

// Good
import { groupBy } from 'es-toolkit';

const grouped = groupBy(runs, (run) => run.date);
```

## `utils/` 파일의 export

직접 작성한 유틸리티는 **파일 하나가 값을 하나만 export**한다. 이 규칙은 `utils/`에만 적용한다(`queries/`, `models/`, `constants/` 등은 여러 개를 export할 수 있다).

- 파일 이름은 export하는 이름과 같게 한다 (`formatPrice.ts` → `formatPrice`).
- **같은 개념을 다루는 동작**이 여러 개면 객체 하나로 묶는다. 동작이 하나뿐이면 객체로 감싸지 않고 함수를 export한다.
- **종류만 비슷한 것**은 파일을 나눈다. `utils.ts`, `helpers.ts`, `format.ts` 같은 묶음 파일을 만들지 않는다.
- 파일 안에서만 쓰는 함수와 상수는 export하지 않는다.
- 타입은 개수에 넣지 않는다.

```ts
// Bad — 종류(format)만 같은 함수를 한 파일에 모음
// utils/format.ts
export function formatPrice(price: number) { /* ... */ }
export function formatDate(date: Date) { /* ... */ }

// Good — 파일을 나눔
// utils/formatPrice.ts
export function formatPrice(price: number) { /* ... */ }

// Good — 같은 개념(읽는 시간)의 동작은 객체 하나로
// utils/readingTime.ts
export const readingTime = {
  calculateMinutes(body: string) { /* ... */ },
  toLabel(minutes: number) { /* ... */ },
};
```
