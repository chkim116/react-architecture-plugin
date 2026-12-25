# Glossary (용어집)

컨벤션 문서에서 쓰는 구조 용어의 뜻을 정한다.

## 원칙

- 코드, 문서, 리뷰에서 같은 말을 쓴다.
- 서비스의 도메인 용어는 각 프로젝트의 용어집에 둔다.

## 층

| 용어 | 위치 | 뜻 |
|---|---|---|
| feature | `src/features/{Feature}/` | 사용자가 하는 일의 큰 묶음 |
| modules | `src/modules/` | feature 2개 이상이 쓰는 완결 기능(module)을 두는 레이어 |
| shared | `src/shared/` | feature·module 2곳 이상이 실제로 함께 쓰는 조각. 도메인을 알아도 된다 |
| external | `src/external/` | 바깥과의 입출력(API, 스토리지). React를 모른다 |
| core | `src/core/` | 도메인과 React를 모르는 기반 |

## feature 안

| 용어 | 위치 | 뜻 |
|---|---|---|
| SubFeature | `{Feature}/{SubFeature}/` | feature를 나눈 화면 단위 |
| Index | `{Feature}/Index/` | SubFeature가 있는 feature의 메인 화면 |
| module | `src/modules/{Module}/`, `modules/{Module}/` | 혼자서 완결되는 기능 하나. 지우면 그 기능 전체가 사라진다 |
| common | `common/` | 자식이 있는 층에서 함께 쓰는 조각 |
| 조각 | `common/`과 shared의 역할 폴더 | 혼자서는 완결되지 않는 컴포넌트, hook 등 |
| 층 (module의) | | module이 놓인 깊이. `src/modules/` > Feature > SubFeature 순으로 위다 |

## 파일의 역할

| 용어 | 위치 | 뜻 |
|---|---|---|
| Page Entry | `index.tsx` | 무엇을 그릴지 정하고 조립한다 |
| module 진입점 | `{Module}/index.ts` | module이 밖에 공개하는 것만 내보낸다 |
| Container | `containers/` | 데이터와 사이드이펙트를 가진 컴포넌트 |
| Component | `components/` | props로 동작하는 UI |
| Query | `queries/{도메인}.queries.ts` | GET의 `queryOptions` 모음 |
| Model | `models/` | 화면이 필요로 하는 데이터 모양과 변환 함수 |
| modelling | `queryFn` | API 응답을 model로 바꾸는 일 |
| select | 사용하는 곳 | model에서 필요한 데이터만 뽑는 react-query 옵션 |

## 헷갈리는 말

- **module과 공용 모듈**: module은 완결된 기능 하나, 공용 모듈은 `useLoading` 같은 재사용 코드다.

## 참조

- [feature-modules.md](./feature-modules.md)
- [shared-modules.md](./shared-modules.md)
