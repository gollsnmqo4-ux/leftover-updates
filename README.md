# LEFTOVER ROOMS

바탕화면 한쪽에 작은 방을 띄워 두는 픽셀아트 앱이에요. 수영장, 설원, 서재, 첨탑… 방마다 불빛이 흔들리고, 눈이 내리고, 소리가 나요. 내 캐릭터 그림을 넣어 방을 꾸미고 사진도 찍을 수 있어요.

## 설치 (Windows 10 / 11)

1. **[LEFTOVER-ROOMS-Setup-0.19.1.exe 내려받기](https://github.com/gollsnmqo4-ux/leftover-updates/raw/main/releases/LEFTOVER-ROOMS-Setup-0.19.1.exe)** (약 9 MB)
2. 받은 파일을 실행하세요.
   - "Windows의 PC 보호" 파란 창이 뜨면 **추가 정보 → 실행**을 누르세요. 개인이 만든 앱이라 마이크로소프트 인증서가 없어서 뜨는 안내예요.
3. 설치가 끝나면 바로 실행돼요. 처음 켜면 최신 버전을 스스로 받아서 잠시 뒤 새 화면으로 바뀌어요.

## 업데이트

따로 할 일은 없어요. 앱이 켜져 있으면 새 버전을 스스로 받아 조용히 바꿔요. 바뀐 내용은 "새로워진 점"으로 알려 줘요.
모든 업데이트는 서명돼 있어서, 서명이 맞지 않는 파일은 앱이 받지 않아요.

## 지우기

Windows 설정 → 앱 → 설치된 앱에서 **LEFTOVER ROOMS**를 찾아 제거하세요.

---

<details>
<summary>관리용 메모 (이 저장소의 구조)</summary>

- `leftover-share/` — LEFTOVER ROOMS(배포용)의 업데이트. 앱이 `leftover-share/latest.json`을 읽어요.
- `leftover/` — 개인용 LEFTOVER PARTY의 업데이트.
- `releases/` — 처음 설치용 파일(각 판의 최신 설치본만 둬요. 예전 설치본은 git 기록에 남아 있어요).
- 이 저장소의 파일은 손으로 고치지 마세요. 업데이트는 `scripts/publish.mjs`로 서명해서만 올려요.

</details>
