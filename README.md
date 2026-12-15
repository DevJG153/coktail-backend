# 콕테일 (Coktail) 백엔드

취향에 맞는 칵테일을 추천하고 나만의 레시피를 공유하는 웹 서비스의 백엔드입니다. 엘리스 SW 엔지니어 트랙 7기 웹 서비스 프로젝트 II에서 6명이 7주 동안 만들었고, **우수상**을 받았습니다.

> 2023년에 팀이 쓰던 GitLab 저장소를 커밋 기록째 개인 계정으로 옮긴 저장소입니다. 2023년 커밋은 당시 그대로이고, 이 README와 `docs/images` 폴더만 2026년 12월에 추가했습니다.

| | |
|---|---|
| 기간 | 2023.11.11 ~ 2023.12.29 |
| 팀 | COKTAIL (6명: 풀스택 팀장 1, 프론트엔드 3, 백엔드 2) |
| 수상 | 우수상 (2023.12.30, ㈜엘리스) |
| 기술 | Node.js, Express, MongoDB, Mongoose, express-validator, Swagger |
| 와이어프레임 | [Figma 보드](https://www.figma.com/design/dVYE7mWmat7LOuKg5u1LA6) |
| API 명세서 | [`docs/swagger.yaml`](docs/swagger.yaml) (Swagger, 30개 경로. 구현을 마친 뒤 백엔드 팀원이 정리) |

## 내가 맡은 부분

첫 프로젝트에서는 프론트엔드를 맡았고, 이 프로젝트에서 처음으로 백엔드를 맡았습니다. 백엔드의 큰 틀과 대부분의 기능은 함께한 백엔드 팀원이 주도했고, 저는 아래 범위를 구현했습니다.

| 영역 | 한 일 | 코드 |
|---|---|---|
| DIY 레시피 API | 목록·상세 조회, 등록, 수정, 삭제의 초기 버전. 평균 평점과 리뷰 수 계산, 예외 처리 | [`services/diyRecipeService.js`](services/diyRecipeService.js) |
| 계층 분리 | 칵테일 라우터 초안을 쓴 뒤, 칵테일과 DIY 레시피 코드를 라우터·컨트롤러·서비스로 분리 | [`controllers/diyRecipeController.js`](controllers/diyRecipeController.js) |
| 요청 검증 미들웨어 | express-validator 도입. 검증 규칙을 작성해 도메인별 파일로 나누고 라우터에 연결 | [`middlewares/validators`](middlewares/validators) |

- [내 커밋만 보기](https://github.com/DevJG153/coktail-backend/commits/main?author=DevJG153): 2023년 커밋 13건(머지 커밋 5건 포함), 작업 기간 12.15 ~ 12.28. 목록에는 2026년에 추가한 README 커밋도 함께 보입니다.
- 올린 머지 요청 2건이 모두 반영됐습니다.
- 인증(카카오 로그인), 검색, 리뷰, 이미지 업로드, 배포 등 이 밖의 백엔드 기능은 팀원이 만들었습니다.

### DIY 레시피 API (초기 버전)

- `/diy-recipes` 경로에 목록·상세 조회, 등록, 수정, 삭제 다섯 가지 API를 만들었습니다.
- 목록 조회는 리뷰를 `populate`로 함께 불러와 평균 평점과 리뷰 수를 계산하고, 평점순·리뷰순 정렬을 지원했습니다.
- 같은 이름의 레시피를 등록하면 409, 없는 레시피를 요청하면 404를 돌려줍니다.

| 상세 화면 설계 | 등록 화면 설계 |
|---|---|
| ![DIY 레시피 상세 화면](docs/images/figma-diy-detail.png) | ![DIY 레시피 등록 화면](docs/images/figma-diy-register.png) |

위 그림은 팀 발표 자료(Figma)에 실린 화면입니다. 화면은 프론트엔드 팀원들이 만들었고, 저는 이 화면이 호출하는 API의 초기 버전을 작성했습니다.

관련 커밋: [`7991110`](https://github.com/DevJG153/coktail-backend/commit/7991110b), [`1e682d8`](https://github.com/DevJG153/coktail-backend/commit/1e682d81)

### 라우터, 컨트롤러, 서비스 분리

처음 작성한 칵테일 라우터([`a015181`](https://github.com/DevJG153/coktail-backend/commit/a0151816))는 요청 처리, DB 조회, 응답이 한 함수에 모여 있었습니다. 이를 세 계층으로 나눠 라우터는 경로와 미들웨어 연결, 컨트롤러는 요청 값 추출과 응답, 서비스는 DB 작업과 예외 판단만 맡게 했습니다.

```
Router → Validator → Controller → Service → Model
```

### 요청 검증 미들웨어

- 잘못된 값이 서비스 계층까지 들어오지 않도록 express-validator를 도입했습니다.
- 도수와 맛의 숫자 범위, 한국 전화번호 형식, 이미지 확장자, 페이지 번호 등을 규칙으로 작성했습니다.
- 한 파일에 모았던 규칙을 `validators/bar.js`, `user.js`처럼 도메인별 파일로 나누고 각 라우터에 연결했습니다.

관련 커밋: [`c723434`](https://github.com/DevJG153/coktail-backend/commit/c723434c), [`50d409c`](https://github.com/DevJG153/coktail-backend/commit/50d409c6), [`291b369`](https://github.com/DevJG153/coktail-backend/commit/291b3694)

## 돌아보기: 내 초기 구현은 최종본에서 어떻게 바뀌었나

제가 만든 DIY 레시피 API는 동작했지만 데이터가 늘면 문제가 될 부분이 있었고, 백엔드 팀원이 이어받아 고쳤습니다.

| 항목 | 내 초기 구현의 문제 | 최종본 (팀원 개선) |
|---|---|---|
| 목록 정렬 | DB에서 `skip/limit`으로 먼저 자른 뒤 가져온 일부만 메모리에서 정렬. 전체 기준 평점순이 아님 | `avgRating`, `reviewCount`를 문서에 저장하고 aggregation의 `$sort`로 정렬한 뒤 자름 |
| 평균 평점 | 조회할 때마다 리뷰를 전부 불러와 계산. 리뷰가 0개면 `NaN` | 평균과 개수를 미리 저장하고 기본값을 0으로 둠 |
| 페이지 넘김 | `skip` 방식만 지원 | 무한 스크롤에 맞춰 커서 기반 조회 추가 |
| 검증 실행 | 라우터마다 `validationResult` 확인 코드를 반복했고, 12.28에 추가한 규칙은 결과 확인 단계가 빠져 있었음 | 공통 함수 `validator(규칙)`이 규칙 실행과 400 응답을 맡음 |

```js
// 내 초기 구현: 자른 뒤에 정렬
const diyRecipes = await DiyRecipe.find(option).skip(skip).limit(limit) ...
diyRecipes.sort((a, b) => b.avgRating - a.avgRating);

// 최종본: DB에서 정렬한 뒤 자름
const pipelineData = [
  { $match: matchData },
  { $sort: { avgRating: -1, createdAt: -1 } },
  { $limit: limit },
];
```

## 지금이라면 바꿀 점

- Postman으로 손으로만 확인했습니다. 정렬·페이지 조합과 리뷰 0건 같은 경계 조건을 자동 테스트로 먼저 작성하겠습니다.
- 삭제 API가 204와 함께 본문을 보내도록 작성했습니다. 204는 본문이 없는 응답이므로 본문을 없애야 합니다.
- 기능 브랜치를 며칠 따로 두었다가 `dev`와 크게 충돌했습니다. 작게 나눠 자주 합치겠습니다.

## 실행 방법

```
git clone https://github.com/DevJG153/coktail-backend.git
cd coktail-backend
npm install
npm run dev
```

실행하려면 `.env` 파일에 `MONGODB_URL`, `JWT_SECRET`, `FRONTEND_URL`, `REDIRECT_URI`, `KAKAO_API_KEY`, `WITHDRAWAL_REDIRECT_URI`가 필요합니다. 당시 배포 서버와 DB는 종료되어 있어, 직접 MongoDB와 카카오 개발자 키를 준비해야 동작합니다.

## 브랜치

| 브랜치 | 내용 |
|---|---|
| `main` | 팀의 최종본(`master`)에 이 README만 더한 브랜치 |
| `master` | 팀의 배포용 브랜치. 팀이 작성한 원본 README가 있습니다. |
| `dev` | 기능 브랜치가 머지 요청으로 합쳐진 작업 브랜치 |

---

## 서비스 소개 (팀 README에서 옮김)

아래는 2023년 팀이 작성한 README를 간추린 내용입니다. 원문은 [`master` 브랜치](https://github.com/DevJG153/coktail-backend/blob/master/README.md)에 있습니다.

**칵테일만 콕 집어 모아둔 콕테일입니다.**

- 자신의 취향에 맞는 칵테일을 추천 받고 싶은 사람
- 다양한 칵테일의 정보를 둘러보고 싶은 사람
- 나만의 칵테일 레시피를 공유하고 싶은 사람
- 칵테일을 처음 접해보는 사람

### 주 기능

- 좋아하는 칵테일 혹은 DIY 레시피 찜 추가/삭제
- 처음 이용하는 사람을 위해 설문조사를 통한 나만의 칵테일 찾기
- DIY 칵테일 레시피 공유 기능
- 베이스, 도수, 단맛, 쓴맛, 신맛 필터를 통한 조회 기능

### 보조 기능

- 글쓰기 권한 제한, 카카오 로그인과 연결 해제
- 사용자 탈퇴 시 삭제가 아닌 보관 (관리자만 삭제 가능)
- 칵테일과 DIY 레시피 통합 검색, 검색어 자동완성
- 커서 기반 무한 스크롤
- 리뷰 추천, 내가 쓴 리뷰 월별 조회
- 카카오 지도를 통한 주변 바 찾기

### 팀원

| 이름 | 역할 |
|---|---|
| 곽동선 | 풀스택 (팀장) |
| 김나영 | 프론트엔드 |
| 노소연 | 프론트엔드 |
| 백의연 | 프론트엔드 |
| 서원식 | 백엔드 |
| 소재근 | 백엔드 |
