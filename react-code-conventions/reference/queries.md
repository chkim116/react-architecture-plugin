# Queries

`queries/` 폴더에 GET 요청의 `queryOptions`를 정의하는 규칙을 정한다.

> 서버 응답을 UI 모델로 변환하는 규칙은 [data-modeling.md](./data-modeling.md)를 참조한다.

## 원칙

- **GET은 항상 React Query로 한다.** external의 GET 함수는 `queries/`에서만 부른다.
- `queries/{도메인}.queries.ts`에는 **`queryOptions`만** 둔다. 한 파일에 여러 개여도 된다.
- **Query hook을 만들지 않는다.** 사용하는 곳에서 `useQuery`, `useSuspenseQuery`, `useSuspenseQueries`로 직접 조립한다. 서버 컴포넌트, 이벤트 핸들러, 컨테이너가 같은 `queryOptions`를 쓴다.
- **`queryFn`은 modelling, `select`는 필요한 데이터만 뽑기.**
- POST/PUT/PATCH/DELETE는 [error-handling.md](./error-handling.md)대로 Container나 Hook에서 직접 호출하고 `try-catch`를 쓴다.
  - **예외**: POST라도 **데이터 조회(읽기) 목적**이면 `queryOptions`에 쓸 수 있다 (예: `postUserNoByToken`).
- **금지 의존성**: `index.tsx`, Container, Component, Hook

## 구현 패턴 / 사용 예시

```tsx
// queries/post.queries.ts
import { queryOptions } from '@tanstack/react-query';
import { postApi } from '@/external/apis/post.api';
import { toPostCommentsModel, toPostDetailModel } from '@/features/Post/Detail/models/post.model';

export const postDetailQueryOptions = (postId: string) =>
  queryOptions({
    queryKey: ['postDetail', postId],
    queryFn: async () => toPostDetailModel(await postApi.fetchPost(postId)),
  });

export const postCommentsQueryOptions = (postId: string) =>
  queryOptions({
    queryKey: ['postComments', postId],
    queryFn: async () => toPostCommentsModel(await postApi.fetchPostComments(postId)),
  });

// containers/PostDetailContainer.tsx
const { data: post } = useSuspenseQuery(postDetailQueryOptions(postId));
```

### modelling은 `queryFn`에서

변환 함수(`to{Model}`)는 `queryFn`에서만 부른다. 캐시에 model이 담기므로 어디서 읽어도 같은 model을 받는다.

- 같은 `queryKey`로 다른 model을 만들지 않는다.
- 서버에서 브라우저로 넘기는 query라면 model에 함수나 class 인스턴스를 담지 않는다.
- 시간이나 다른 model에 의존하는 2차 파생값만 Container에 남긴다.

```tsx
const { data: coupon } = useSuspenseQuery(couponQueryOptions);
const isExpiringSoon = getDaysUntil(coupon.expiresAt) <= 3; // new Date() 의존 → Container
```

### `select`는 필요한 데이터만

사용하는 곳에서 model의 일부만 필요할 때 붙인다. 변환이나 계산을 하지 않는다.

```tsx
const { data: title } = useSuspenseQuery({
  ...postDetailQueryOptions(postId),
  select: (post) => post.title,
});
```

### 다중 suspense 쿼리는 `useSuspenseQueries`로 병렬화

suspense 쿼리를 **2개 이상** 쓰면 `useSuspenseQueries`로 병렬화한다. 연달아 호출하면 앞이 끝나야 뒤가 시작된다(워터폴). 뒤 쿼리가 앞 결과에 *진짜* 의존할 때만 직렬로 둔다.

```tsx
const [{ data: user }, { data: attendance }] = useSuspenseQueries({
  queries: [userQueryOptions(userId), attendanceQueryOptions(userId)],
});
```

### 명령형 읽기 — `ensureQueryData`

이벤트 핸들러나 로더에서 GET 데이터를 한 번 읽어야 하면 같은 `queryOptions`를 `queryClient.ensureQueryData`에 넘긴다.

```tsx
const post = await queryClient.ensureQueryData(postDetailQueryOptions(postId));
```

- **`ensureQueryData`는 `select`를 적용하지 않는다.** 받은 model에서 직접 꺼내 쓴다.
- 캐시에 있으면 오래된 값이라도 그대로 준다. 최신 값이 필요하면 `fetchQuery`를 쓴다.
- GET(읽기)에만 쓴다.

### useMutation을 사용하지 않는 이유

Mutation 후의 플로우(성공 → 이동, 실패 → 안내)는 Container의 비즈니스 로직이다. `async/await`와 `try-catch`로 충분하고, 후속 동작이 Container에 그대로 보인다.

```tsx
function PostWriteContainer() {
  const handleSubmitClick = async () => {
    try {
      await postApi.postPost(form);
      navigate('/');
    } catch (error) {
      showErrorOverlay(error);
    }
  };

  return <PostWriteForm onSubmitClick={handleSubmitClick} />;
}
```

## 네이밍 규칙

| 요소 | 패턴 | 예시 |
| ---- | ---- | ---- |
| 파일 | `{도메인}.queries.ts` | `post.queries.ts` |
| queryOptions | `{feature}{subFeature}{도메인}QueryOptions` | `postDetailQueryOptions` |
| queryKey | 배열. 첫 원소는 이름, 이후는 파라미터 | `['postDetail', postId]` |

> SubFeature가 없거나 "Index"면 이름에서 생략한다.

## 참조

- [data-modeling.md](./data-modeling.md)
- [error-handling.md](./error-handling.md)
- [api-layer.md](./api-layer.md)
