# LEFTOVER PARTY — 업데이트 저장소

개인용 데스크톱 앱 **LEFTOVER PARTY**의 업데이트 파일을 두는 곳입니다.

- **새로 설치 / 실행 파일 교체:** `releases/` 폴더의 zip을 받아 압축을 풀고 `LeftoverParty.exe`를 실행하세요.
- **자동 업데이트:** v0.10.0부터는 실행 파일까지 앱이 스스로 받아 설치합니다. 앱이 `leftover/latest.json`을 읽어 새 버전을 확인합니다. 모든 업데이트는 서명돼 있어서, 서명이 맞지 않는 파일은 앱이 받지 않습니다.

이 저장소의 파일은 손으로 고치지 마세요. 업데이트는 `scripts/publish.mjs` → `scripts/push-update.sh`로만 올립니다.
