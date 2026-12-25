# Feature Modules

**혼자서 완결되는 기능 하나**를 module로 모으는 규칙을 정한다. (`useLoading` 같은 재사용 코드는 [shared-modules.md](./shared-modules.md))

## 원칙

- module은 화면 조각, 상태, 데이터 호출이 한 폴더에 있다. **폴더를 지우면 그 기능 전체가 사라진다.**
- module 안의 폴더 구조는 Feature와 같다 (`containers/`, `components/`, `queries/` 등). 루트 파일만 `index.tsx`가 아니라 `index.ts`다.
- **module의 진입점은 `{Module}/index.ts` 하나다.** 밖에서는 이 파일로만 가져온다.
- **Feature 2개 이상이 쓰면 `src/modules/`** 에 둔다.
- Feature 안에서는 **자식 SubFeature가 있든 없든 그 층 바로 아래 `modules/`** 에 둔다. `common/`에는 module을 두지 않는다.
- 참조는 **위는 전부 허용, 같은 층과 아래는 전부 금지**다.
- 예외로 **`common/`은 어떤 module도 가져오지 않는다.** 자기 층, 위층, `src/modules/` 모두 해당한다.
- 자기를 담은 층의 폴더(`containers/`, `components/`, `common/` 등)는 가져오지 않는다. 필요한 값과 동작은 props로 받는다.
- module 안에 module이나 SubFeature를 두지 않는다. 중첩하면 A의 안쪽 module이 위층의 B를 가져와 A → B가 되므로 같은 층 금지를 우회한다.

## 위치

| 층 (위가 상위) | 위치 |
|---|---|
| modules 레이어 | `src/modules/` |
| Feature | `features/{Feature}/modules/` |
| SubFeature | `{SubFeature}/modules/` |

```
src/
├── modules/Share/                     # Feature 2개 이상이 쓰는 기능
│   ├── index.ts
│   ├── containers/
│   └── components/
└── features/
    ├── Home/                          # 자식 없음
    │   ├── index.tsx
    │   ├── containers/
    │   └── modules/Banner/
    └── Post/                          # 자식 있음
        ├── common/                    # Detail과 Write가 함께 쓰는 조각
        ├── modules/Comment/           # Detail과 Write가 함께 쓰는 기능
        ├── Detail/
        └── Write/                     # 자식 없음
            ├── index.tsx
            ├── containers/
            └── modules/LinkPicker/
```

## 승격 기준

module은 **쓰는 곳에서 가장 가까운 자리**에 두고, 함께 쓰는 곳이 생기면 위로 올린다.

| 누가 쓰나 | 자리 |
|---|---|
| 한 SubFeature만 쓴다 | `{SubFeature}/modules/` |
| 한 Feature의 여러 SubFeature가 쓴다 | `features/{Feature}/modules/` |
| Feature 2개 이상이 쓴다 | `src/modules/` |

- `src/modules/`는 Feature들의 공용 자리다.
- 다른 SubFeature의 module은 직접 가져오지 않는다. 함께 쓰려면 `features/{Feature}/modules/`로 올린다.

## 진입점

- `index.ts`는 **밖에 공개할 것만** 이름을 적어 내보낸다. `export *`는 쓰지 않는다.
- `index.ts`에는 구현을 두지 않는다. 컴포넌트는 `containers/`, `components/`에 둔다.
- module 밖에서는 안의 파일을 직접 가져올 수 없다. 필요하면 `index.ts`에 추가해 공개한다.
- module 안의 파일끼리는 자기 `index.ts`를 거치지 않고 직접 가져온다. (순환 참조 방지)

```ts
// src/modules/Share/index.ts
export { ShareContainer } from '@/modules/Share/containers/ShareContainer';
```

## 참조 규칙

| 가져오는 쪽 | 가능 | 금지 |
|---|---|---|
| Feature·SubFeature의 폴더 (`index.tsx`, `containers/` 등, `common/` 제외) | 자기 층과 위층의 module | 아래층, 다른 Feature·SubFeature의 module |
| `common/`의 모든 폴더 (`common/containers/`, `common/components/` 등) | 위층의 조각, shared의 폴더, external, core | 모든 module |
| Feature 안의 module | 위층의 module과 조각, shared의 폴더, external, core | 같은 층과 아래층의 module, 자기 층의 폴더(`common/` 포함) |
| `src/modules/`의 module | shared, external, core | 다른 `src/modules/`의 module, features |
| shared, external, core | - | 모든 module |

- module을 가져올 때는 항상 `index.ts`를 거친다.
- `common/`의 조각에 module의 화면이 필요하면, 쓰는 쪽(Feature·SubFeature의 `containers/` 등)이 module을 가져와 `children`이나 props로 넘긴다.

```tsx
// features/Post/Write/modules/LinkPicker/containers/PostWriteLinkPickerContainer.tsx
import { PostCommonBadge } from '@/features/Post/common/components/PostCommonBadge'; // ✅ 위층
import { Comment } from '@/features/Post/modules/Comment';                            // ✅ 위층 module
import { ShareContainer } from '@/modules/Share';                                    // ✅ modules 레이어
import { ShareButton } from '@/modules/Share/components/ShareButton';                // ❌ module 안의 파일
import { Preview } from '@/features/Post/Write/modules/Preview';                      // ❌ 같은 층 module
import { PostWriteHeader } from '@/features/Post/Write/components/PostWriteHeader';   // ❌ 자기 층의 폴더
```

## common, modules, shared 고르기

| 질문 | 자리 |
|---|---|
| 혼자 완결되는 기능이다 | [승격 기준](#승격-기준)에 따라 `modules/` |
| 완결되지 않은 조각이고 여러 SubFeature가 쓴다 | `{Feature}/common/`의 역할 폴더 |
| 완결되지 않은 조각이고 Feature·`src/modules/` 2곳 이상이 쓴다 | `shared/`의 역할 폴더 |

## 네이밍 규칙

| 요소 | 패턴 | 예시 |
| ---- | ---- | ---- |
| 폴더 | PascalCase 기능 이름 | `LinkPicker/` |
| 컴포넌트 (Feature 안) | `{Feature}{SubFeature}{Module}{역할}` | `PostWriteLinkPickerContainer` |
| 컴포넌트 (`src/modules/`) | `{Module}{역할}` | `ShareContainer` |

> Feature 바로 아래 module은 SubFeature 자리를 생략한다. 자식이 있어도 `Common`을 넣지 않는다 — `PostCommentContainer`.

## 참조

- [folder-conventions.md](./folder-conventions.md)
- [folder-structure.md](./folder-structure.md)
- [glossary.md](./glossary.md)
