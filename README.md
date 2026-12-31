# Penny Chart

**내 차트는, 내 방식대로. Your chart. Your way.**

차트를 함께 보는 AI 동료 **Penny**가 있는 차트 앱입니다. Windows, 맥, 안드로이드에서 쓰고, 소스 코드를 공개한 오픈소스(AGPL-3.0)입니다.
이 저장소에는 4.0.20까지의 Windows 설치 파일이 있습니다. 최신 버전은 아래 표에서 받습니다.

A charting app with an AI companion for Windows, Mac and Android. It is open source (AGPL-3.0). This repository holds the Windows installers up to 4.0.20; get the latest version from the table below.

[홈페이지 · Homepage](https://penny-chart.dorytossy.workers.dev/) · [웹 차트 · Web chart](https://penny-chart.dorytossy.workers.dev/app/)

| | 다운로드 · Download | 소스 코드 · Source |
|---|---|---|
| Windows | [4.2.0](https://github.com/koala-1234/penny-chart-source/releases/latest) | [penny-chart-source](https://github.com/koala-1234/penny-chart-source) |
| Mac | [4.2.0](https://github.com/koala-1234/penny-chart-mac-source/releases/latest) | [penny-chart-mac-source](https://github.com/koala-1234/penny-chart-mac-source) |
| Android | [2.9.0](https://github.com/koala-1234/penny-chart-android-source/releases/latest) | [penny-chart-android-source](https://github.com/koala-1234/penny-chart-android-source) |

## 설치 · Install

1. 위 표에서 설치 파일을 내려받아 실행합니다.
2. Windows가 "알 수 없는 게시자" 경고를 띄우면 **추가 정보 → 실행**을 누릅니다. (설치 파일에 코드 서명이 없습니다.)
3. 앱 안의 `업데이트` 버튼은 지금 4.0.20까지 올려 줍니다. 4.2.0은 위 표에서 직접 내려받습니다. 업데이트 파일은 서명(ed25519)과 해시(sha512)가 맞지 않으면 설치하지 않습니다.
4. Beta(3.4.0 이하) 사용자는 앱 안의 업데이트 버튼으로 올립니다. 새 버전을 처음 켤 때 설정, API 키, 매매일지, 차트 자료, 사용자 스크립트를 가져옵니다. 4.0.0~4.0.2 사용자는 한 번만 설치 파일을 직접 내려받아 실행합니다.

안드로이드 앱은 Android 8.0 이상을 지원합니다.

## 특징

- 차트 + AI 분석(Penny), 자리 판정 점수, 조건 검색(스크리너), 백테스트
- 스크립트로 만드는 사용자 지표, 그림 도구, 다중 차트 분할
- 가격·지표 조건 알림(Discord 웹훅), 차트 캡처·화면 녹화
- 회원가입 없이 씁니다. API 키는 이 PC에만 저장되며, 원하면 비밀번호로 잠글 수 있습니다(AES-256-GCM + scrypt).

## 유의

- 투자 자문이 아니며, 매매 결과에 대한 책임은 사용자에게 있습니다.
- 증권사·시세 API 키는 사용자가 직접 발급해 연결합니다.
- 실제 주문 전송은 기본으로 꺼져 있습니다. 사용자가 증권사 연결 설정에서 직접 켜야 나갑니다.

## 문의 · 라이선스

문의: x.com/dorytossy

Copyright 2026 dorytossy. 4.2.0(안드로이드 2.9.0)부터 AGPL-3.0으로 공개합니다. 자세한 내용은 각 소스 저장소의 `LICENSE`에 있습니다.

이 프로그램은 OpenAlgo Charts(Apache License 2.0)와 Tauri(MIT 또는 Apache License 2.0)를 사용합니다. 화면 표시에는 Windows의 Microsoft Edge WebView2를 사용합니다. OpenAlgo Charts 라이선스와 고지는 설치 폴더의 `app` 폴더에 있는 `LICENSE-OpenAlgo-Apache-2.0.txt`, `NOTICE.txt`에 들어 있습니다.

## VirusTotal 검사 결과

이 저장소에 있는 Windows 설치 파일의 검사 결과와 SHA-256은 [해당 릴리스](../../releases/latest)에서 확인할 수 있습니다. 릴리스 발행 시 [자동 검사 워크플로](../../actions/workflows/virustotal.yml)가 결과를 릴리스 설명에 추가합니다. 탐지 0건은 안전을 보증하지 않습니다. [설정 안내](VIRUSTOTAL_KO.md)
