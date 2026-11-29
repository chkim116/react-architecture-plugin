# Feature Modules

Feature 안에서 **혼자서 완결되는 기능 하나**를 `modules/`에 모으는 규칙을 정한다. (`useLoading` 같은 재사용 코드는 [shared-modules.md](./shared-modules.md))

## 원칙

- module은 화면 조각, 상태, 데이터 호출이 한 폴더에 있다. **폴더를 지우면 그 기능 전체가 사라진다.**
- module 안의 폴더 구조는 Feature와 같다 (`index.tsx`, `containers/`, `components/`, `queries/` 등).
- **자식 SubFeature가 있으면 `common/modules/`, 없으면 바로 아래 `modules/`** 에 둔다.
- 참조는 **위는 전부 허용, 같은 층과 아래는 전부 금지**다.
- 자기를 담은 층의 폴더(`containers/`, `components/`, `common/` 등)는 가져오지 않는다. 필요한 값과 동작은 props로 받는다.
- module 안에 module이나 SubFeature를 두지 않는다. 중첩하면 A의 안쪽 module이 위층의 B를 가져와 A → B가 되므로 같은 층 금지를 우회한다.

## 위치

| 층 (위가 상위) | 자식 있음 | 자식 없음 |
|---|---|---|
| shared | `shared/common/modules/` | - |
| Feature | `features/{Feature}/common/modules/` | `features/{Feature}/modules/` |
| SubFeature | `{SubFeature}/common/modules/` | `{SubFeature}/modules/` |

```
src/
├── shared/common/modules/Share/       # 여러 feature가 쓰는 기능
└── features/
    ├── Home/                          # 자식 없음
    │   ├── index.tsx
    │   ├── containers/
    │   └── modules/Banner/
    └── Post/                          # 자식 있음
        ├── common/modules/Comment/    # Detail과 Write가 함께 쓰는 기능
        ├── Detail/
        └── Write/                     # 자식 없음
            ├── index.tsx
            ├── containers/
            └── modules/LinkPicker/
```

## 참조 규칙

| 가져오는 쪽 | 가능 | 금지 |
|---|---|---|
| Feature·SubFeature의 폴더 (`index.tsx`, `containers/` 등) | 자기 층과 위층의 module | 아래층, 다른 Feature·SubFeature의 module |
| `common/`의 조각 (`common/components/` 등) | 자기 층과 위층의 module | 아래층의 module |
| module | 위층의 module과 조각, shared의 폴더, external, core | 같은 층과 아래층의 module, 자기 층의 폴더 |
| `shared/common/modules/`의 module | external, core | 다른 shared module, shared의 다른 폴더 |

- 가져올 수 있는 module이면 `index.tsx`뿐 아니라 안의 파일도 직접 가져올 수 있다.

```tsx
// features/Post/Write/modules/LinkPicker/containers/PostWriteLinkPickerContainer.tsx
import { PostCommonBadge } from '@/features/Post/common/components/PostCommonBadge'; // ✅ 위층
import { Comment } from '@/features/Post/common/modules/Comment';                     // ✅ 위층 module
import { Preview } from '@/features/Post/Write/modules/Preview';                      // ❌ 같은 층 module
import { PostWriteHeader } from '@/features/Post/Write/components/PostWriteHeader';   // ❌ 자기 층의 폴더
```

## common, modules, shared 고르기

| 질문 | 자리 |
|---|---|
| 혼자 완결되고 한 곳에서만 쓴다 | 쓰는 곳의 `modules/` |
| 혼자 완결되고 여러 SubFeature가 쓴다 | `{Feature}/common/modules/` |
| 혼자 완결되고 Feature 2개 이상이 쓴다 | `shared/common/modules/` |
| 완결되지 않은 조각이고 여러 SubFeature가 쓴다 | `{Feature}/common/`의 역할 폴더 |
| 완결되지 않은 조각이고 Feature 2개 이상이 쓴다 | `shared/`의 역할 폴더 |

## 네이밍 규칙

| 요소 | 패턴 | 예시 |
| ---- | ---- | ---- |
| 폴더 | PascalCase 기능 이름 | `LinkPicker/` |
| 컴포넌트 | `{Feature}{SubFeature}{Module}{역할}` | `PostWriteLinkPickerContainer` |

## 참조

- [folder-conventions.md](./folder-conventions.md)
- [folder-structure.md](./folder-structure.md)
- [glossary.md](./glossary.md)
