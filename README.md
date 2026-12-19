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

## GitHub 인증 (로그인 방식)

`git push` / `git pull` 은 **Git Credential Manager** 로 GitHub 계정에 로그인합니다 (브라우저 또는 기기 코드).

```powershell
git credential-manager github login
```

로그인 후 자격 증명이 Windows에 저장되어, PAT를 URL에 넣지 않아도 됩니다.  
원격은 HTTPS 그대로 사용합니다.

```text
https://github.com/snobkid1957-dot/my-portfolio.git
```

## GitHub Pages 배포

**원격 저장소:** https://github.com/snobkid1957-dot/my-portfolio  
**사이트 URL:** https://snobkid1957-dot.github.io/my-portfolio/

### 404 (`There isn't a GitHub Pages site here`) 가 나올 때

저장소에 **Pages가 아직 켜지지 않은 상태**입니다. 코드만 push해서는 사이트가 생기지 않고, **아래 설정을 한 번** 해야 합니다.

1. GitHub에 **로그인** (계정: `snobkid1957-dot`)
2. **Settings → Pages** 열기  
   https://github.com/snobkid1957-dot/my-portfolio/settings/pages
3. **가장 빠른 방법 (추천)**  
   - **Build and deployment → Source:** `Deploy from a branch`  
   - **Branch:** `main` · **Folder:** `/ (root)` · **Save**  
   - 1~3분 후 위 사이트 URL을 새로고침
4. **GitHub Actions로 배포하려면**  
   - Source를 **GitHub Actions**로 선택  
   - **Actions** 탭에서 `Deploy to GitHub Pages` → **Re-run all jobs**  
   - (처음 한 번은 Source를 Actions로 바꾼 뒤에야 워크플로가 성공합니다)

Actions **Deploy to GitHub Pages #1** 이 실패한 이유도, 당시 Pages 소스가 설정되지 않았기 때문입니다.

이후 `main`에 push할 때마다 사이트가 갱신됩니다 (Actions 소스일 때는 워크플로가 배포).