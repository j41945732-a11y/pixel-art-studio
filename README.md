# 도트 픽셀 아트 스튜디오 · PIXEL ART STUDIO

도트 캐릭터·아이콘·스프라이트를 그리고 바로 PNG / 스프라이트시트로 내보내는 단일 파일 웹 에디터.
외부 CDN·라이브러리 없이 `index.html` 하나로 동작하며, 모바일(390×844)과 데스크톱을 함께 지원합니다.

- 라이브: https://j41945732-a11y.github.io/pixel-art-studio/
- 배포: `main`(소스) / `gh-pages`(서빙) 두 브랜치에 같은 파일을 올려 GitHub Pages로 서빙

## 기능
- 캔버스 16×16 / 32×32 / 64×64 (크기 변경 시 그림은 가운데 정렬로 보존)
- 도구: 연필, 지우개, 채우기(Flood Fill), 스포이드, 직선, 사각형, 이동(팬) + 좌우/상하 대칭
- 실행 취소 / 다시 실행 30단계 (`Ctrl+Z`, `Ctrl+Shift+Z`)
- 팔레트 프리셋 4종(PICO-8, 게임보이, 네온 사이버, 파스텔) + 컬러피커 + 최근 색 12개
- 도트 템플릿 3종(우주선·슬라임·코인)
- 프레임 추가/복제/삭제, 2~12 FPS 미리보기 재생, 어니언 스킨
- `localStorage` 자동 저장, 프로젝트 JSON 내보내기/불러오기
- PNG(원본/8x/16x) 다운로드, 가로 스프라이트시트 PNG 다운로드

## 단축키
`B` 연필 · `E` 지우개 · `F` 채우기 · `I` 스포이드 · `L` 직선 · `R` 사각형 · `H` 이동 · `G` 격자 · `X`/`Y` 대칭 · `Space` 재생 · `←/→` 프레임

## 스크린샷
| 데스크톱 | 모바일 390×844 (그리기) | 모바일 (애니메이션 재생) |
|---|---|---|
| ![desktop](shots/desktop.png) | ![mobile](shots/mobile-canvas.png) | ![anim](shots/mobile-anim.png) |

템플릿: ![coin](shots/template-coin.png) ![slime](shots/template-slime.png)
