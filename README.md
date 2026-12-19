# my-portfolio

의상 디자이너 **자기소개서** 정적 사이트 (HTML / CSS / JavaScript).  
콘텐츠 원본: [`자기소개서.md`](자기소개서.md) · 디자인: `fluid-dark-web-design` 스킬 기준.

## 로컬에서 미리보기

터미널에서 프로젝트 폴더로 이동한 뒤 로컬 서버를 실행하세요.

```powershell
Set-Location "c:\Users\User\Desktop\Grok-exam\my-portfolio"
npx --yes serve
```

기본 포트는 **3000**입니다. 포트를 바꿀 때는 **`-l`(소문자 엘)** 을 쓰세요. `-1`(숫자 1)이면 오류가 납니다.

```powershell
npx --yes serve -l 3000
```

브라우저에서 [http://localhost:3000](http://localhost:3000) 을 엽니다. **서버를 실행한 터미널은 닫지 마세요.**  
`ERR_CONNECTION_REFUSED` 는 서버가 꺼져 있을 때 발생합니다.

대안 (Python):

```powershell
python -m http.server 3000
```

## 파일 구조

| 경로 | 설명 |
|------|------|
| `index.html` | 단일 페이지 자기소개서 |
| `css/styles.css` | 다크 테마 스타일 |
| `js/main.js` | 네비, 스크롤, FAQ, 등장 애니메이션 |
| `assets/` | 이미지 등 정적 파일 (선택) |

플레이스홀더 `[성명]`, `[이메일]` 등은 `index.html`과 `자기소개서.md`에서 함께 수정하는 것을 권장합니다.

## GitHub Pages 배포

1. GitHub에 저장소를 만들고 이 폴더를 `main` 브랜치에 push합니다. `index.html` 이 **저장소 루트**에 있어야 합니다.
2. 저장소 **Settings → Pages**
3. **Build and deployment → Source:** Deploy from a branch
4. **Branch:** `main` · **Folder:** `/ (root)`
5. 1–2분 후 `https://<GitHub사용자명>.github.io/<저장소이름>/` 에서 확인합니다.

이후 `main`에 push할 때마다 사이트가 자동으로 갱신됩니다.