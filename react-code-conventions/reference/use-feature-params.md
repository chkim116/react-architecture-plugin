# Params (URL Parameters)

URL의 동적 경로와 쿼리를 model에서 한 번 정의하고, Provider에서 한 번 읽어 하위에서 훅으로 참조하는 패턴을 정한다.

## 원칙

- 파라미터의 **타입, 변환, 기본값은 `models/params.model.ts`에서만** 관리한다. (SSOT)
- Page(Feature)/SubFeature마다 model **하나**, Context **하나**만 둔다.
- 하위에서는 `use{Feature}Params()`로 **읽기만** 한다.
- 라우터의 `useParams` / `useSearchParams` / `useLocalSearchParams`와 `useQueryParser`는 **직접 호출 금지**.
- 변환 함수는 **항상 모든 필드가 채워진 model을 반환**한다. 값이 없거나 잘못되면 기본값을 넣고 throw하지 않는다.
- 변환 함수는 **전달받은 `query`만 보고 계산**한다. 현재 시각, 쿠키, 스토리지를 쓰면 서버와 클라이언트의 값이 달라진다.

| 책임 | 위치 |
|------|------|
| 타입, 변환, 기본값 | `models/params.model.ts` |
| URL 읽기 | [useQueryParser](./shared-modules/use-query-parser.md) |
| 공유 | `contexts/{Feature}ParamsContext.tsx` ([createParamsContext](./shared-modules/create-params-context.md)) |

사용하는 쪽은 **Provider와 훅 두 개만** 알면 된다.

## 구현 패턴

아래 1~4는 모든 환경이 같다. `'use client'`는 Next에서만 쓴다.

### 1. Model

```ts
// src/features/RunDetail/models/params.model.ts
export interface RunDetailParamsModel {
  /**
   * 러닝 기록 ID
   * - 동적 경로 `id`
   *
   * @default 0
   */
  id: number;
  /**
   * 정렬 기준
   * - 쿼리 `sortBy`
   *
   * @default 'date'
   */
  sortBy: 'date' | 'distance';
}

export function toRunDetailParamsModel(query: Record<string, string>): RunDetailParamsModel {
  return {
    id: Number(query.id) || 0,
    sortBy: query.sortBy === 'distance' ? 'distance' : 'date',
  };
}
```

### 2. Context

```tsx
// src/features/RunDetail/contexts/RunDetailParamsContext.tsx
'use client';

import { toRunDetailParamsModel } from '@/features/RunDetail/models/params.model';
import { createParamsContext } from '@/shared/contexts/createParamsContext';

export const [RunDetailParamsProvider, useRunDetailParams] = createParamsContext(toRunDetailParamsModel);
```

### 3. 진입점

```tsx
// src/features/RunDetail/index.tsx
import { RunDetailContainer } from '@/features/RunDetail/containers/RunDetailContainer';
import { RunDetailParamsProvider } from '@/features/RunDetail/contexts/RunDetailParamsContext';

export function RunDetailPage() {
  return (
    <RunDetailParamsProvider>
      <RunDetailContainer />
    </RunDetailParamsProvider>
  );
}
```

### 4. 사용

```tsx
// src/features/RunDetail/containers/RunDetailContainer.tsx
'use client';

import { RunDetail } from '@/features/RunDetail/components/RunDetail';
import { useRunDetailParams } from '@/features/RunDetail/contexts/RunDetailParamsContext';

export function RunDetailContainer() {
  const { id, sortBy } = useRunDetailParams();

  return <RunDetail id={id} sortBy={sortBy} />;
}
```

### Next 서버에서 값이 필요할 때

RSC는 훅을 쓸 수 없다. prefetch나 `generateMetadata`처럼 서버에서 값이 필요하면 **같은 model 함수**를 `parseQuery`에 넘긴다.

```tsx
const { id } = await parseQuery(toRunDetailParamsModel, props);
```

- `parseQuery`는 쿼리를 읽으므로 그 페이지는 요청마다 렌더링된다.
- 정적 페이지에서는 `parseQuery` 대신 `toRunDetailParamsModel(await props.params)`로 동적 경로만 읽는다.
- 서버에서 읽은 값을 클라이언트에 props나 Context로 다시 내리지 않는다. 클라이언트는 훅으로 읽는다.

### Next 정적 페이지

정적 페이지에서는 Provider를 `<Suspense>`로 감싸고, **파라미터를 쓰는 부분에만** 둔다.

```tsx
<>
  <PostBody postId={id} />
  <Suspense fallback={<CommentListSkeleton />}>
    <PostDetailParamsProvider>
      <CommentListContainer />
    </PostDetailParamsProvider>
  </Suspense>
</>
```

- `<Suspense>`가 없으면 빌드가 실패한다.
- Provider로 감싼 부분은 **HTML에 포함되지 않고** 브라우저에서 그려진다. 글 본문처럼 검색에 노출할 내용은 밖에 두고 props로 값을 받는다.

## 기본값 처리

| 타입 | 기본값 | 예시 |
|------|--------|------|
| `boolean` | `false` | `query.flag === 'true'` |
| `string` | `''` | `query.code ?? ''` |
| `number` | `0` 또는 적절한 값 | `Number(query.page) \|\| 1` |
| 정해진 값 중 하나 | 기본 선택지 | `query.sortBy === 'distance' ? 'distance' : 'date'` |

없는 데이터를 404로 보여줄지는 파라미터가 아니라 화면이 정한다.

## 네이밍 규칙

| 레벨 | 타입 | 변환 함수 | Provider / 훅 |
|------|------|-----------|---------------|
| Page / Feature | `{Feature}ParamsModel` | `to{Feature}ParamsModel` | `{Feature}ParamsProvider` / `use{Feature}Params` |
| SubFeature | `{Feature}{SubFeature}ParamsModel` | `to{Feature}{SubFeature}ParamsModel` | `{Feature}{SubFeature}ParamsProvider` / `use{Feature}{SubFeature}Params` |
| Common | `{Feature}CommonParamsModel` | `to{Feature}CommonParamsModel` | `{Feature}CommonParamsProvider` / `use{Feature}CommonParams` |
| 중첩 SubFeature | `{전체경로}ParamsModel` | `to{전체경로}ParamsModel` | `{전체경로}ParamsProvider` / `use{전체경로}Params` |

- 예: `RunDetailShareParamsModel`, `toRunDetailShareParamsModel`, `useRunDetailShareParams`
- SubFeature가 "Index"인 경우 생략한다. ([folder-conventions.md](./folder-conventions.md))

## 파일 위치

| 레벨 | 경로 |
|------|------|
| Feature / SubFeature | 각 폴더의 `models/params.model.ts`, `contexts/{Feature}{SubFeature}ParamsContext.tsx` |
| Common | `src/features/{Feature}/common/` 아래 같은 구조 |

여러 SubFeature가 함께 쓰는 파라미터는 Common에만 정의하고, SubFeature에서 다시 정의하지 않는다. Common의 Provider는 그것을 쓰는 SubFeature의 `index.tsx`에 둔다.

## 주의사항

- Provider와 훅은 Page(Feature)/SubFeature **안에서만 사용**한다.
- `modules/`의 module은 자기를 담은 층의 파라미터 훅을 가져오지 않고 props로 받는다. ([feature-modules.md](./feature-modules.md))
- `params.model.ts`에 `'use client'`를 넣지 않는다. 서버에서 변환 함수를 부를 수 없게 된다.
- 동적 경로와 쿼리의 이름이 같으면 쿼리 값을 쓴다. 이름이 겹치지 않게 정한다.
- 같은 쿼리가 여러 번 오면 마지막 값을 쓴다. 여러 값이 필요하면 `?tags=a,b`처럼 하나로 합쳐 model에서 나눈다.
- `[...slug]` 같은 catch-all 경로에는 쓰지 않는다.
- Next는 한글 같은 동적 경로를 인코딩된 채로 준다. 필요하면 model에서 디코딩한다.
- model의 각 필드에 JSDoc으로 용도와 출처(쿼리 키, 동적 경로)를 적는다. 설명과 `@default`는 하나의 블록으로 쓴다. ([jsdoc.md](./jsdoc.md))

## 참조

- [create-params-context.md](./shared-modules/create-params-context.md)
- [use-query-parser.md](./shared-modules/use-query-parser.md)
- [data-modeling.md](./data-modeling.md)
- [contexts.md](./contexts.md)
