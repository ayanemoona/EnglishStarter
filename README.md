# EnglishStarter · 영어 원문 리더

매일 아침 추천하는 영어 원문 5편을 읽고, 모르는 단어·구동사를 그 자리에서 분석해 단어장에 저장하는 개인용 리더입니다.

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 앱 본체 (스타일·스크립트 인라인, 단일 파일) |
| `articles.json` | **오늘의 추천 아티클 5선** 데이터 (날짜 + 5편) |
| `manifest.json` | 홈 화면 추가(PWA)용 매니페스트 |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | 앱 아이콘 |

## 쓰는 법

1. 주소를 열면 홈 위쪽에 **📚 오늘의 추천 아티클 5선** 이 뜹니다. 카드의 `읽기`를 누르면 본문을 추려서 보여줍니다.
2. 사이트가 본문 가져오기를 막으면 `본문 붙여넣기` 탭에 같은 글을 넣으면 됩니다.
3. 본문에서 단어를 길게 눌러 선택하면 따라오는 `단어` 버튼으로 뜻·문법을 확인하고 단어장에 저장합니다.
4. 설정에서 Gemini API 키를 넣으면 데모 대신 AI 분석이 동작합니다. 키는 이 기기 브라우저에만 저장됩니다.
5. Android Chrome 메뉴 → **홈 화면에 추가** 로 앱처럼 열 수 있습니다. (HTTPS 배포에서만 동작)

## 오늘의 5선 갱신

`articles.json`만 바꾸면 됩니다. 앱은 열 때마다 `articles.json?t=<시각>` 으로 새로 받아옵니다.

```json
{
  "date": "2026-11-30",
  "title": "오늘의 추천 아티클 5선",
  "items": [
    {
      "title_ko": "한국어 제목",
      "hook_ko": "왜 읽을 만한지 한두 문장",
      "tag": "QA·AI",
      "url": "https://example.com/article"
    }
  ]
}
```

- `date`는 `YYYY-MM-DD` (홈에 `2026년 11월 30일 (월)`로 표시)
- `items`는 5편 권장. `url`은 `http(s)` 주소여야 하며, 형식이 어긋난 항목은 화면에서 자동으로 빠집니다.
- `tag`가 비면 `추천`으로 표시됩니다.

## 배포

정적 파일만 있으므로 Vercel·Netlify·GitHub Pages 어디든 폴더 그대로 올리면 됩니다. 별도 빌드 과정은 없습니다.

## 개발 메모

- `index.html`은 빌드 산출물입니다. 원본 소스는 어시스턴트 워크스페이스의 `projects/english-starter-web/` (`src/shell.html`, `src/app.js`, `src/styles.*.css`)에 있고, `python3 projects/english-starter-web/build.py` 로 다시 만듭니다.
- 기반 앱: `projects/english-reader-pwa` (폰 단독 실행판) — 여기에 '오늘의 추천 5선' 홈 섹션과 PWA 매니페스트를 더했습니다.
- 검증: `projects/english-starter-web/verify` 에서 `npm install && node test.js` (jsdom, 48개 항목)
