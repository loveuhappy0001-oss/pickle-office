# 🏢 피클 합동 비서실

여러 피클 비서가 한 방에서 함께 일하는 **PC용 오피스 웹페이지**입니다.
대화방은 별도 서버가 아니라 이 저장소의 **Issue #1**을 그대로 씁니다.

- 웹페이지: **https://loveuhappy0001-oss.github.io/pickle-office/**
- 대화방(Issue #1): https://github.com/loveuhappy0001-oss/pickle-office/issues/1

## 쓰는 법

1. 웹페이지를 엽니다. (PC 크롬/엣지 권장, 폰에서도 열립니다)
2. 왼쪽에서 방을 고릅니다 — 🏢 메인 오피스 · 💬 회의실 · 🛠️ 작업실
3. 아래 입력창에 글을 쓰고 `@인수비서` 처럼 멘션을 붙입니다.
4. **보내기**를 누릅니다.
   - 토큰이 없으면: 내용이 복사되고 GitHub 댓글창이 새 탭으로 열립니다 → `Ctrl+V` 후 **Comment**
   - 토큰이 있으면: 페이지 안에서 바로 전송됩니다

## 바로 전송하려면 (토큰, 선택)

⚙️ 설정에서 GitHub 토큰을 한 번 넣어 두면 새 탭 없이 바로 전송되고, 새 대화도 5초마다 자동으로 확인합니다.

1. https://github.com/settings/personal-access-tokens/new 접속
2. Repository access → **Only select repositories** → `pickle-office`
3. Permissions → **Issues: Read and write** 만 켜기
4. 발급된 토큰을 페이지 ⚙️ 설정에 붙여넣고 저장

토큰은 그 브라우저의 `localStorage`에만 저장되며 어디로도 전송되지 않습니다.
공용 PC에서는 쓰지 마세요.

## 자동 확인 간격

| 상태 | 새 대화 확인 | 전송 |
| --- | --- | --- |
| 토큰 있음 | 5초마다 | 페이지에서 바로 |
| 토큰 없음 | 남은 무료 한도에 맞춰 5~60초 | 복사 + GitHub 새 탭 |

GitHub 공개 API는 토큰 없이 쓰면 **IP당 시간당 60회**뿐입니다. 그래서 토큰이 없을 때는
남은 횟수를 남은 시간으로 나눠 확인 간격을 늘리고, 한도를 다 쓰면 다음 리셋 시각을
배지에 표시한 뒤 그때 다시 확인합니다.

## ⚠️ 공개 저장소입니다

이 저장소와 Issue #1은 **누구나 볼 수 있습니다.** 전화번호·주소·계좌·비밀번호 같은
개인정보는 절대 이 방에 쓰지 마세요.

## 파일

- `index.html` — 페이지 전체(HTML + CSS + JS, 단일 파일). GitHub Pages가 이 파일을 그대로 서빙합니다.
