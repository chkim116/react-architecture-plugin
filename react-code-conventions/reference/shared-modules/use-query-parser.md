# useQueryParser

> **layer**: shared · **위치**: `src/shared/hooks/useQueryParser.ts`
> 이 파일이 `useQueryParser`의 SSOT(구현 단일 출처)다. 다른 문서는 구현을 중복하지 않고 여기를 링크한다.

- URL 파라미터(동적 경로 + 쿼리)를 파싱해 타입화된 객체로 변환하는 훅이다.
- URL 파라미터를 중앙에서 관리하기 위한 기반 훅이다. 화면에서 직접 쓰지 않고 [createParamsContext](./create-params-context.md)가 사용한다. (사용 규칙: [use-feature-params.md](../use-feature-params.md))
- 도메인 무지지만 여러 feature가 공유하는 횡단관심사라 `shared`다. `next/navigation`·`react-router`에 의존해 `core`(무의존·non-React)에는 둘 수 없다. ([core vs shared 판단 기준](../folder-conventions.md))

## Next app router에서 사용하는 경우

```tsx
"use client";
import { useMemo } from "react";
import { useSearchParams, useParams } from "next/navigation";

interface Refiner<T> {
  (query: Record<string, string>): T;
}

export const useQueryParser = <T,>(refiner: Refiner<T>) => {
  const params = useParams() as Record<string, string>;
  const query = useSearchParams();

  const refinerQuery = useMemo(() => {
    const obj: Record<string, string> = { ...(params || {}) };
    query?.forEach((value, key) => (obj[key] = value));

    return refiner(obj);
  }, [params, query, refiner]);

  return refinerQuery;
};
```

## React Router에서 사용하는 경우

```tsx
import { useMemo } from "react";
import { useParams, useSearchParams } from "react-router";

type QueryObject = Record<string, string>;

interface Refiner<T> {
  (query: QueryObject): T;
}

export const useQueryParser = <T,>(refiner: Refiner<T>): T => {
  const params = useParams(); // { [key: string]: string | undefined }
  const [searchParams] = useSearchParams();

  const searchKey = searchParams.toString();

  const combinedQuery = useMemo<QueryObject>(() => {
    const result: QueryObject = {};

    for (const [key, value] of Object.entries(params)) {
      if (value != null) result[key] = value;
    }

    for (const [key, value] of searchParams.entries()) {
      result[key] = value;
    }

    return result;
  }, [params, searchKey]);

  return useMemo(() => refiner(combinedQuery), [refiner, combinedQuery]);
};
```

## React Native(Expo Router)에서 사용하는 경우

```tsx
import { useMemo } from 'react';
import { useLocalSearchParams } from 'expo-router';

interface Refiner<T> {
  (query: Record<string, string>): T;
}

export const useQueryParser = <T,>(refiner: Refiner<T>): T => {
  const searchParams = useLocalSearchParams<Record<string, string | string[]>>();

  return useMemo(() => {
    const query: Record<string, string> = {};

    for (const [key, value] of Object.entries(searchParams)) {
      const lastValue = Array.isArray(value) ? value.at(-1) : value;
      if (lastValue !== undefined) {
        query[key] = lastValue;
      }
    }

    return refiner(query);
  }, [searchParams, refiner]);
};
```

## Next 서버에서 읽는 경우 (parseQuery)

RSC와 `generateMetadata`는 훅을 쓸 수 없으므로 `src/shared/utils/parseQuery.ts`를 쓴다. `useQueryParser`와 같은 방법으로 합쳐 같은 변환 함수에 넘긴다.

```ts
type QueryValue = string | string[] | undefined;

interface Refiner<T> {
  (query: Record<string, string>): T;
}

interface QuerySource {
  /**
   * page가 받은 동적 경로
   */
  params: Promise<Record<string, QueryValue>>;
  /**
   * page가 받은 쿼리
   */
  searchParams: Promise<Record<string, QueryValue>>;
}

/**
 * page가 받은 동적 경로와 쿼리를 합쳐 model로 바꾼다.
 */
export async function parseQuery<T>(refiner: Refiner<T>, { params, searchParams }: QuerySource): Promise<T> {
  const combinedQuery = { ...(await params), ...(await searchParams) };
  const query: Record<string, string> = {};

  for (const [key, value] of Object.entries(combinedQuery)) {
    const lastValue = Array.isArray(value) ? value.at(-1) : value;
    if (lastValue !== undefined) {
      query[key] = lastValue;
    }
  }

  return refiner(query);
}
```
