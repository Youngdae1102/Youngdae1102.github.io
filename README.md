# youngdaekim.com

[al-folio](https://github.com/alshedivat/al-folio) 템플릿으로 만든 개인 홈페이지입니다. `main` 브랜치에 변경 사항을 올리면 GitHub Actions가 사이트를 다시 만듭니다.

## 어디를 고치면 되나요?

| 바꿀 내용              | 파일                                                      |
| ---------------------- | --------------------------------------------------------- |
| 소개글, 주소, 사진     | `_pages/about.md`                                         |
| 논문 추가              | `_bibliography/papers.bib`                                |
| 연구 소개              | `_pages/research.md`                                      |
| CV 페이지              | `_data/cv.yml`                                            |
| 이메일, Scholar, ORCID | `_data/socials.yml`                                       |
| 링크 색상              | `_sass/_themes.scss`의 `--global-theme-color`             |

첫 화면의 배치는 `_layouts/about.liquid`, 간격과 정렬은 `_sass/_themes.scss` 맨 아래에 있습니다.

## 사진 바꾸기

새 사진을 같은 이름(`assets/img/prof_pic.jpg`)으로 덮어씁니다.

## 논문 추가하기

`_bibliography/papers.bib`에서 같은 종류의 논문 맨 위에 추가합니다. 사이트는 파일에 적힌 순서대로 보여 줍니다.

- `category`: `journal`, `korean`, `conference`, `report` 중 하나를 꼭 적습니다. 없으면 목록에 나오지 않습니다.
- `selected = {true}`: 첫 화면에도 표시합니다.
- 교신저자는 성 뒤에 `*`를 붙입니다. 예: `Kim*, Y.`
