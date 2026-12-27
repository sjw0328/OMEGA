<img src="https://raw.githubusercontent.com/sjw0328/OMEGA/main/docs/banner.svg" width="100%" alt="게임하자. 게임 커뮤니티.">

<div align="center">

**게임별 클럽을 찾고 클럽원과 대화하는 게임 커뮤니티입니다.**

Korean gaming community with clubs and club battles, installable as an app.

만든 사람 [Juwon Seo (서주원)](https://github.com/sjw0328) · [English](https://github.com/sjw0328/OMEGA/blob/main/README.md)

[![Website](https://img.shields.io/badge/Website-%EA%B2%8C%EC%9E%84%ED%95%98%EC%9E%90.kro.kr-111111?style=flat-square)](https://게임하자.kro.kr)
[![Email](https://img.shields.io/badge/Email-seodes105%40gmail.com-111111?style=flat-square)](mailto:seodes105@gmail.com)

</div>

<table>
<tr>
<td width="250" align="center"><h3>클럽</h3>게임별로 찾기</td>
<td width="250" align="center"><h3>채팅</h3>클럽원과 대화</td>
<td width="250" align="center"><h3>PWA</h3>홈 화면 설치</td>
<td width="250" align="center"><h3>Supabase</h3>데이터 저장</td>
</tr>
</table>

## 구성

GitHub Pages로 배포하는 정적 사이트이고, 데이터는 Supabase에 저장합니다.

<table>
<tr>
<th width="300" align="left">파일</th>
<th width="700" align="left">역할</th>
</tr>
<tr><td><code>index.html</code></td><td>앱 본체 (홈 · 클럽 · 채팅 · 프로필 전부 포함)</td></tr>
<tr><td><code>support.js</code></td><td>앱 실행 런타임 — 없으면 흰 화면</td></tr>
<tr><td><code>manifest.json</code></td><td>PWA 설치 정보 (앱 이름 · 아이콘 · 테마색)</td></tr>
<tr><td><code>sw.js</code></td><td>서비스 워커 — 오프라인 캐시 + 홈화면 설치</td></tr>
<tr><td><code>icon-192.png</code> <code>icon-512.png</code> <code>icon-512-maskable.png</code></td><td>홈화면 아이콘</td></tr>
<tr><td><code>robots.txt</code> <code>sitemap.xml</code></td><td>검색엔진 수집용 (게임하자.kro.kr 기준)</td></tr>
</table>

## 배포 안내

관리자 페이지(`admin.html`)와 모바일 미리보기(`mobile.html`)는 **일부러 뺐습니다.** 본인만 쓰는 도구라 프로젝트 루트에서 열어서 쓰세요.

<details>
<summary><b>올리는 방법</b></summary>
<br>

1. GitHub에서 새 저장소를 만듭니다 (public).
2. 이 폴더 안의 파일 전부를 저장소 **최상단**에 업로드합니다. (`deploy` 폴더째로 올리면 경로가 어긋납니다.)
3. 저장소 → Settings → Pages → Source를 `Deploy from a branch`, 브랜치 `main` / 폴더 `/ (root)`로 저장합니다.
4. 1~2분 뒤 `https://<아이디>.github.io/<저장소이름>/` 에서 열립니다.

</details>

<details>
<summary><b>확인 체크리스트</b></summary>
<br>

- [ ] 주소 열면 홈 화면이 뜬다 (흰 화면이면 `support.js`가 빠진 것)
- [ ] 글 쓰기 · 클럽 만들기 · 채팅이 실제로 저장된다 (Supabase 연결 확인)
- [ ] 휴대폰 브라우저에서 "홈 화면에 추가"가 뜬다
- [ ] 아이콘이 초록 로고로 나온다

</details>

<details>
<summary><b>앱을 수정한 뒤 다시 올릴 때</b></summary>
<br>

1. 프로젝트에서 `home.dc.html`을 수정합니다.
2. 그 내용을 `deploy/index.html`로 다시 복사합니다. (Claude에게 "배포본 갱신해줘"라고 하면 됩니다)
3. `sw.js` 첫 줄의 `gz-shell-v3` 숫자를 하나 올립니다 → 기존 방문자의 캐시가 갱신됩니다.
4. 바뀐 파일만 GitHub에 다시 업로드합니다.

</details>

<details>
<summary><b>Supabase</b></summary>
<br>

- 프로젝트: `fiphfdlhgnprkwllriml.supabase.co`
- `index.html`에 들어 있는 키는 **publishable(공개용) 키**라 노출돼도 안전합니다. `service_role` 키는 절대 넣지 마세요.
- 스키마는 프로젝트 루트의 `supabase-setup-v8.sql`이 최신입니다. 새 Supabase 프로젝트로 옮길 땐 이 파일을 SQL Editor에 붙여 실행하세요.

</details>

---

<sub>이 저장소는 "있는 그대로(AS IS)" 제공됩니다. 기능과 운영 방식은 예고 없이 바뀔 수 있습니다.</sub>
