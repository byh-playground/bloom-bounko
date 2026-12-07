# BOUNKO · 바운코

잔상으로 조준하고 몸체를 튕겨 적과 충돌하는 탑다운 2D 물리 액션 게임입니다. 적을 처치하며 기술을 성장시키고 다양한 동행을 모아 더 강한 보스에게 도전합니다.

**[바로 플레이](https://byh-playground.github.io/bloom-bounko/)** · **[소개 영상](https://byh-playground.github.io/bloom-bounko/#/showcase)** · [BLOOM PLAYGROUND](https://byh-playground.github.io/bloom-world/playground/)

## 주요 특징

- 조준·충전·돌진·구르기를 활용한 물리 전투
- 속성과 기술 계열을 조합하는 성장
- 알을 발견하고 부화시켜 동행을 모으는 플레이
- 한국어·영어 UI와 PC·터치 조작

## 플레이 방법

게임 시작 후 잔상으로 공격 방향을 정하고 몸체를 돌진시킵니다. 전장에서는 구르기로 공격을 피하고 보상을 회수합니다. 상세 기술과 조작은 인게임 도움말에서 확인할 수 있습니다.

웹 브라우저에서 원본 HTML·JavaScript 모듈을 실행합니다. 외부 라이브러리를 처음 불러올 때 인터넷 연결이 필요합니다.

## 로컬 실행

저장소 루트에서 다음 명령을 실행하고 터미널에 표시된 주소 또는 `http://localhost:8000/`을 엽니다.

```sh
npx --yes http-server . -p 8000 -c-1
```

게임은 별도 번들 없이 원본 HTML과 모듈을 HTTP 서버에서 읽습니다.

## 관련 문서

- [개발 지침](AGENTS.md)
- [이전 README 기록](docs/readme-archive.md)
- [공통 개발 규칙](https://github.com/byh-playground/bloom-reference)

