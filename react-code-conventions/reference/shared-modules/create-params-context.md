# createParamsContext

> **layer**: shared · **위치**: `src/shared/contexts/createParamsContext.tsx`
> 이 파일이 `createParamsContext`의 SSOT(구현 단일 출처)다. 다른 문서는 구현을 중복하지 않고 여기를 링크한다.

- model의 변환 함수를 받아 Provider와 파라미터 훅을 만든다. (사용 규칙: [use-feature-params.md](../use-feature-params.md))
- Provider가 [useQueryParser](./use-query-parser.md)로 URL을 **한 번** 읽어 변환하고, 하위의 훅은 그 값을 읽기만 한다.
- Next, React Router, React Native가 같은 구현을 쓴다. 라우터 차이는 `useQueryParser`가 감춘다.

## 구현

```tsx
'use client';

import { createContext, useContext, type ReactNode } from 'react';
import { useQueryParser } from '@/shared/hooks/useQueryParser';

interface ParamsProviderProps {
  children: ReactNode;
}

/**
 * 파라미터를 내려주는 Provider와 읽는 훅을 만든다.
 */
export function createParamsContext<T extends object>(refiner: (query: Record<string, string>) => T) {
  const ParamsContext = createContext<T | null>(null);

  function ParamsProvider({ children }: ParamsProviderProps) {
    const params = useQueryParser(refiner);

    return <ParamsContext.Provider value={params}>{children}</ParamsContext.Provider>;
  }

  function useParams(): T {
    const params = useContext(ParamsContext);
    if (params === null) {
      throw new Error('ParamsProvider not found');
    }
    return params;
  }

  return [ParamsProvider, useParams] as const;
}
```

- 훅의 throw는 잘못된 URL이 아니라 **Provider를 빠뜨린 코드 실수**를 알리는 것이다.

## 참조

- [use-feature-params.md](../use-feature-params.md)
- [use-query-parser.md](./use-query-parser.md)
- [contexts.md](../contexts.md)
