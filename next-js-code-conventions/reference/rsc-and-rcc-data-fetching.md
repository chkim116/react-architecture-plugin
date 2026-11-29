# RSC / RCC & Data Fetching

## 1. RSC / RCC

React Server Component(RSC)와 React Client Component(RCC) 선택 기준입니다.

### 선택 기준
| 조건 | 컴포넌트 타입 |
|------|--------------|
| 클라이언트 로직 없음 (hooks, event handler 등) | RSC |
| 클라이언트 로직 있음 | RCC |

### RSC (React Server Component)
- Next.js App Router에서 **기본값** (별도 선언 불필요)
- `async function` 사용 가능

### RCC (React Client Component)
- `'use client'` 선언 필수
- RSC에서 미리 가져오지 않은 `useSuspenseQuery`를 하위에서 쓰면 `<Suspense clientOnly>` 사용

```tsx
// src/features/Feature/containers/FeatureContainer.tsx (RCC)
'use client';
import { Suspense } from '@suspensive/react';
import { FeatureChildContainer } from '@/features/Feature/containers/FeatureChildContainer';

export function FeatureContainer() {
  return (
    <Suspense clientOnly>
      <FeatureChildContainer />
    </Suspense>
  );
}

// src/features/Feature/containers/FeatureChildContainer.tsx (RCC)
'use client';
import { useSuspenseQuery } from '@tanstack/react-query';
import { featureDataQueryOptions } from '@/features/Feature/queries/feature.queries';

export function FeatureChildContainer() {
  const { data } = useSuspenseQuery(featureDataQueryOptions);
  return <div>{data.title}</div>;
}
```

### URL 파라미터
- RCC는 `use{Feature}Params()`, RSC는 `parseQuery`로 읽는다. 변환 함수는 같은 `params.model.ts`를 쓴다. ([use-feature-params.md](../../react-code-conventions/reference/use-feature-params.md))

## 2. Data Fetching

### 데이터 소스별 위치
| 데이터 소스 | 위치 |
|------------|------|
| 서버 API | `external/apis/` |
| 스토리지 | `external/storages/` |

### React Query 사용 규칙
| 메서드 | React Query 사용 | 호출 방식 |
|--------|-----------------|----------|
| GET | O | `useSuspenseQuery` / `useQuery` |
| POST, PUT, DELETE | X | 직접 호출 |

### useSuspenseQuery vs useQuery
| 조건 | Hook |
|------|------|
| RSC에서 prefetch 가능 (API 호출) | `useSuspenseQuery` |
| RSC에서 prefetch 불가 (앱브릿지, 스토리지) | `useQuery` |

### RSC에서 데이터 가져오기

GET은 서버에서도 항상 `queryOptions`를 거친다. 누가 값을 쓰는지에 따라 고른다.

| 상황 | 방법 |
|------|------|
| RSC에서만 쓰고 끝난다 | `ensureQueryData`. `QueriesHydration`은 없어도 된다 |
| RSC에서 쓰고 하위 RCC도 쓴다 | `ensureQueryData` + 같은 `queryClient`를 `QueriesHydration`에 넘긴다 |
| RSC는 안 쓰고 하위 RCC만 쓴다 | `QueriesHydration`의 `queries`에 넣는다 |

```tsx
// src/features/Post/Detail/index.tsx (RSC)
import { QueryClient } from '@tanstack/react-query';
import { Suspense } from '@suspensive/react';
import { QueriesHydration } from '@suspensive/react-query';
import { PostDetailBody } from '@/features/Post/Detail/components/PostDetailBody';
import { PostDetailCommentsContainer } from '@/features/Post/Detail/containers/PostDetailCommentsContainer';
import { postCommentsQueryOptions, postDetailQueryOptions } from '@/features/Post/Detail/queries/post.queries';

interface PostDetailPageProps {
  /**
   * 글 ID
   */
  postId: string;
}

export default async function PostDetailPage({ postId }: PostDetailPageProps) {
  const queryClient = new QueryClient();
  const post = await queryClient.ensureQueryData(postDetailQueryOptions(postId)); // 이미 model

  return (
    <>
      <PostDetailBody title={post.title} body={post.body} />
      <Suspense>
        <QueriesHydration queries={[postCommentsQueryOptions(postId)]}>
          <PostDetailCommentsContainer postId={postId} />
        </QueriesHydration>
      </Suspense>
    </>
  );
}
```

위 예시에서 `post`는 RSC만 쓰므로 내리지 않는다. 하위 RCC도 `post`를 쓰면 같은 `queryClient`를 넘겨 다시 요청하지 않게 한다.

```tsx
<QueriesHydration queryClient={queryClient} queries={[]}>
  <PostDetailContainer postId={postId} />
</QueriesHydration>
```

- 서버에서 `QueryClient`를 파일 최상단에 만들어 재사용하지 않는다. 사용자끼리 데이터가 섞인다.
- `QueriesHydration`에 넘긴 `queryClient`의 데이터는 **전부 브라우저로 내려간다.** 내릴 것과 아닌 것이 섞이면 `queryClient`를 나눈다.
- `QueriesHydration`은 RSC에서만 쓰고 `<Suspense>`로 감싼다.
- 앱브릿지·스토리지처럼 브라우저에서만 되는 `queryOptions`는 넘기지 않는다.
- `ensureQueryData`의 실패는 `QueriesHydration`이 잡지 못한다. `error.tsx`나 `notFound()`로 처리한다.
- RSC가 그린 값은 `invalidateQueries`로 갱신되지 않는다. 자주 바뀌는 값은 RCC가 그린다.

### 서버와 브라우저에서 같은 HTTP client 쓰기

같은 GET이 서버에서는 backend 주소와 쿠키로, 브라우저에서는 상대 경로로 나가야 하면 `core/http-client.ts` 하나에 분기를 둔다.

- `next/headers`는 서버 분기 안에서 **동적으로** import한다. 파일 최상단에서 import하면 브라우저 번들에 들어가 빌드가 실패한다.
- core가 프레임워크를 모른다는 원칙의 예외다.

```tsx
async function createRequestHeaders(): Promise<HeadersInit> {
  if (typeof window !== 'undefined') {
    return {};
  }
  const { cookies } = await import('next/headers');
  return { cookie: (await cookies()).toString() };
}
```

> 위 예시는 쿠키를 모두 전달한다. 필요한 쿠키만 전달하는 편이 안전하다.
