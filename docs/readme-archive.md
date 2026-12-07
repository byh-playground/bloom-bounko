# 이전 README 기록

이 문서는 README 정리 이전의 기획·구현·버전·검증 기록을 보존하는 읽기 전용 이력입니다. 기록 당시의 내용이며 현행 요구사항이나 검증 통과의 근거가 아닙니다. [원문 스냅샷](https://github.com/byh-playground/bloom-bounko/blob/6f6282a249dd5ffa0ae0f2ed0ac863cb5c55bc61/README.md)에서 당시 상대 경로와 내용 전체를 확인할 수 있습니다. 현행 공개 안내는 [README](../README.md), 개발 기준은 [AGENTS](../AGENTS.md)를 따릅니다.

---

# BOUNKO · 바운코

## 원본 모듈 실행과 Pages

게임 진입점은 루트 `index.html`이며 `src/main.js`가 기존 게임 로직을 모듈로 실행합니다. `src/styles/main.css`가 인라인 스타일을 대신하고, 기존 루트 게임 모듈과 `assets/vector`, `locales`는 그대로 유지합니다. 배포를 위한 코드 번들은 생성하지 않습니다. Git 태그 프리뷰에는 루트 HTML, src, 게임 모듈, 원본 자산 모두 필요합니다. 정적 문법·SVG 원본 검증은 PR/푸시에서 실행하고, 무거운 브라우저 회귀는 수동 `workflow_dispatch`로 실행합니다. 기존 게임 규칙, 저장 및 고정 GameKit 계약은 변경하지 않습니다.

블룸 세계관의 탑다운 2D 물리 액션 공 튕기기 게임입니다. 잔상을 보내 조준·충전하고, 타이밍에 맞춰 몸체를 돌진시켜 적과 충돌합니다. 전장을 탭해 구르며 피하고, 처치 후 지면 드롭을 자석으로 회수한 성장으로 기술과 기본 능력치를 강화합니다.

게임·스타일·도움말·상세 위키는 진입점 `index.html`과 `src/main.js`, `src/styles/main.css`가 소유하며, 드롭 상태와 회수 이동은 `drops.js`, 소유·편성은 `pets.js`, 공통 Unit·능력은 `abilities.js`, 종·외형은 `enemies.js`, 목표·이동 의도는 `controllers.js`, 스킬 정의·장착·실행은 `ultimates.js`, 효과음 정의는 `audio.js`에 들어 있습니다. 현재 버전 **0.26.0**은 한국어·영어 UI/도움말/위키 전환과 저장 언어 우선 적용을 지원합니다. `i18n.js`는 공개 i18next 코어를 연결하고 `locales/ko.js`·`locales/en.js`는 표시 문구를 소유합니다. 장착 알은 110px 이상 뒤처지면 플레이어를 따라잡고 85px 안에서 원래 포메이션으로 복귀합니다. 클리어 후 회수 규칙은 그대로이며, 클리어 후 1.5초 동안 전체 지면 보상을 자석으로 끌어오고, 실제 도착분만 지급한 뒤 미회수분을 삭제합니다. 기존 처치 성장과 알은 가까이 가서 회수합니다. 자석 범위는 현재 플레이어 지름의2.5배이며 기본 대비+10%씩 투자합니다. 바깥 장착 알은 부드러운 가속·감쇠로 느슨하게 따라오고 정지하면 가볍게 떠 있습니다. 기존 공격·회피·전투 펫·알 확률·부화 조건은 유지합니다.

## 광고(bm) 시험 연결

GameKit `bm`(아래 GameKit 0.41.3 핀의 `bm.js`·`bm-ima.js`, SHA-256은 `src/main.js`의 `KIT_BM_SHA256`·`KIT_BM_IMA_SHA256`)을 주소에 `ads=test`가 있을 때만 켭니다. 기본 배포에는 광고가 없고 동작도 달라지지 않습니다. 광고는 Google IMA 공개 샘플 태그(테스트 전용)이므로 운영 광고가 아닙니다.

- **이어하기(보상형):** 쓰러진 뒤 종료 화면의 '광고 보고 이어하기'를 끝까지 보면 그 자리에서 체력 50%로 이어가고 2초 동안 피해를 받지 않습니다. 수치는 `C.revive`(`healthRate`, `invulnerableMs`)입니다. 한 런에 한 번이며, 이미 썼거나 `canShow('rewarded')`가 막으면(SDK 로드 실패·광고 차단은 `not-ready`) 버튼이 숨겨집니다. 건너뛰거나 닫으면 보상 없이 종료 화면에 남습니다.
- **전면:** 종료 화면의 '대기 화면으로'를 누르면 전면 광고 뒤에 대기 화면으로 갑니다. bm의 기본 쿨다운(60초) 안이면 광고 없이 바로 갑니다.
- **광고 중:** `adstart`에서 루프를 멈추고 효과음을 끄며 입력을 놓고, `adend`에서 재개합니다.
- 예: `index.html?ads=test`. 이 연결은 bm API를 다듬기 위한 시험이며 결제(store)와는 연결하지 않았습니다.

## GameKit save 저장 이관 (0.24.0, 효과음 설정 0.25.0)

진행·설정·효과음 설정은 GameKit `save`(아래 GameKit 0.41.3 핀의 `save.js`, SHA-256은 `src/main.js`의 `KIT_SAVE_SHA256`)가 저장합니다. 게임 코드와 GameKit `audio`는 localStorage를 직접 읽거나 쓰지 않습니다.

```js
// localStorage 키 = 'bounko-' + key, 레코드 = 데이터 + schema + revision
progress    (version 1): {kills, defeats, unlocked: [id], statLevels: {stat: level}, companions, pendingDrops, ultimates, themeProgress}
preferences (version 1): {language: null | 'ko' | 'en', coachSeen: boolean}  // null이면 브라우저 언어
audio-settings (version 1): {volume: 0..1, muted: boolean, categories: {category: 0..1}}  // GameKit audioSettings(audioConfig)가 key·형식을 정한다
```

- **격리 장면:** 프리뷰(`?preview=`)·소개(`?intro=1`)는 어댑터 자리에서 모든 저장을 `memoryAdapter`로 엽니다. 소개·프리뷰용 고정 진행은 메모리 레코드로 넣고, 프레임 안 언어는 부모 화면의 현재 언어로 채웁니다. 효과음 설정도 같은 `openSave`로 열어 `AudioPlayer`의 `settings`로 넘기므로 격리 장면의 음소거·음량 변경은 메모리에만 남습니다. 프리뷰 프레임은 부모 화면의 현재 음량·음소거로 메모리 레코드를 채웁니다. 게임 코드에 "격리면 저장하지 않음" 분기는 없습니다.
- **읽지 못한 저장:** 형식이 틀리거나 JSON이 아니거나 미래 schema이면(효과음 설정 포함) 시작 화면에 알리고 멈춥니다. 효과음 설정도 기본값으로 바꾸지 않습니다. 원본은 덮어쓰지 않습니다.
- **기록 지우고 새로 시작 (0.25.1):** 잠긴 시작 화면에만 '기록 지우고 새로 시작' 버튼이 나옵니다. 누르면 되돌릴 수 없다는 확인을 한 번 더 받고, 확인하면 잠긴(`locked`) 레코드만 GameKit `save.reset()`으로 `create()` 기본값으로 바꾼 뒤 새로고침해 일반 시작 흐름으로 돌아갑니다. 취소하면 원본은 그대로입니다. 잠기지 않은 다른 레코드는 건드리지 않습니다. 저장은 차례로 읽으므로(설정 → 효과음 설정 → 진행) 앞 레코드가 잠기면 뒤 레코드는 아직 읽지 않은 상태이고, 뒤 레코드도 읽지 못하면 새로고침 뒤 같은 화면이 다시 나옵니다. `reset()`이 실패하면 같은 문구 자리에 실패를 보이고 버튼을 다시 씁니다. 검증은 형식·현재 정의의 ID·스탯 범위만 봅니다. 선행 조건과 포인트 예산은 강화 동작이 지킵니다.
- **저장 실패:** 저장소 실패와 다른 탭의 먼저 저장(충돌)은 효과음 설정(`onSaveError`)까지 화면 위 알림으로 보이며 새로고침 버튼을 둡니다. 다른 탭이 저장하면 바로 같은 알림을 띄웁니다.
- 이전 키(`bloom-impulse-progression-v3`·`bounko-language-v1`·`bounko-controls-seen`·효과음 `bounko-audio`)와 더 이전 키는 읽지도 지우지도 않습니다. 릴리즈 전이므로 기존 진행은 버립니다.
- 드롭 회수 중(`claimingDrops`)에는 개별 저장을 막고 회수 끝에 한 번 저장합니다. 미회수 보상 삭제와 성장·알 지급이 한 레코드로 같이 저장되게 하는 묶음이며 격리와는 무관합니다.

## GameKit 0.26.6 렌더링 이관 (0.23.9)

GameKit 0.14.3의 `Renderer2D` + 직접 만든 `MeshRenderer` 구성을 v0.26.6의 `WebGLDevice` + `VectorContext` 하나로 옮겼습니다. 도형은 `PrimitivePainter`(`line`, `ellipse`, `tri`, `box`), 카메라는 `CameraViewport.applyToContext`·`planeToScreenInto`·`screenToPlaneInto`·`resizeCanvas`, 액터는 `createVectorActor`/`context.drawVectorActor`입니다. `Renderer2D`·`createPlayer`·손으로 하는 flush 순서 관리는 없앴고 호환 래퍼는 남기지 않았습니다. 게임 규칙·저장·입력·전투 수치는 바꾸지 않았습니다.

GameKit v0.16.0부터 컴파일러는 `defaultExpression`이 숨기는 파트의 SVG 노드에 `display="none"`을 요구합니다. 원본 SVG 49개에 이 속성 102개를 추가했고(그림 내용 불변), 매니페스트·PR58 지문 고정값의 SHA-256과 SVG 원본 총 바이트(354,867 → 356,397)를 갱신했습니다. 컴파일된 지오메트리·메타데이터 지문은 PR58 기준선과 그대로 일치합니다. 같은 가상 시계·시드로 옛 main과 이 브랜치의 같은 프레임을 찍어 비교하면 버전 표기 글자(0.23.8 → 0.23.9) 외 픽셀 차이가 없습니다.

## 런타임 예외 진단 (0.23.6)

처리되지 않은 전역 오류·Promise 거절과 게임 루프 예외가 보고되면 입력을 해제하고 게임 루프를 멈춘 뒤, 복사와 새로고침이 가능한 진단 화면을 표시합니다. 진단 기록은 최근 20개로 제한되며 메시지·스택의 경로와 비밀값은 가립니다. 보고서는 사용자가 직접 복사하기 전까지 자동 전송하지 않습니다.

## 설치 가능한 앱(PWA)과 GameKit 0.41.3 핀 (0.26.1)

GameKit `pwa`로 설치 가능한 앱이 됩니다. 페이지를 읽으면(새로고침 포함) 항상 최신 버전이고, worker가 제어한 상태로 한 번 읽은 뒤(두 번째 방문)부터 오프라인으로도 시작합니다.

```sh
npm run pwa        # assets/pwa/*.svg → manifest.webmanifest, pwa/*.png, sw.js, index.html의 bloom-pwa 마커 사이 태그
npm run pwa:check  # 커밋된 결과가 원본과 다르면 실패(Pages 배포 전에 실행)
```

- 원본 그림: `assets/pwa/icon.svg`·`icon-maskable.svg`(플레이어 `player.svg`, 오른쪽을 보는 표정), `share.svg`(1200×630, 플레이어·rogue·petalPredator·lancer·puff·thornfruit·medic 알, 글자는 Noto Sans KR을 path로 바꿔 PC 글꼴과 무관). 생성 결과는 커밋합니다.
- 생성기: `scripts/vendor/gamekit/pwa-build.mjs`는 dist `c819a0b`의 사본이고, `scripts/pwa.mjs`가 SHA-256 `f4f213c2…`을 확인한 뒤에만 실행합니다. PNG는 Playwright 1.63.0 Chromium으로 그립니다.
- service worker: 설치 때 아무것도 받지 않습니다. 같은 origin 파일은 매번 서버에 재확인(`no-cache`)하고 200 응답을 runtime 캐시에 오프라인 사본으로 두며, 네트워크 오류일 때만 사본을 씁니다. 게임 파일 목록을 관리하지 않으므로 게임 파일만 바뀐 배포는 `npm run pwa`를 다시 돌릴 필요가 없습니다. 커밋 고정 GameKit 주소는 `…:gamekit` 캐시에서 cache-first입니다.
- 오프라인 시작: `matter-js@0.20.0`·`i18next@26.4.3`은 jsdelivr npm 주소라 service worker가 캐시하지 않습니다(D-122). 오프라인 시작은 브라우저 HTTP 캐시가 이 둘을 들고 있을 때만 되며, 우회 코드는 두지 않습니다.
- runtime: 격리 장면(`?preview=`·`?intro=1`)이 아니면 `registerPwa`를 부릅니다. 새 버전 알림은 없습니다(새로고침이 곧 최신). 등록 실패는 화면 위 알림(`#notice`, 저장 실패와 같은 자리)에 '닫기' 버튼으로 보이고, 저장 실패가 보이는 동안에는 덮지 않습니다. 브라우저가 설치를 허용하면(`beforeinstallprompt`) 대기 화면 '소개 보기' 옆에 '앱으로 설치' 버튼이 나타나고, 누르면 설치 창을 한 번 띄운 뒤 숨깁니다. 설정에 '업데이트 확인' 항목은 없습니다.
- `index.html`의 마커 사이 태그는 0.39.1 생성기가 쓴 `>` 모양 그대로입니다. 0.41.3 생성기는 따옴표 밖 공백·`/>` 차이를 같은 것으로 보므로 다시 쓰지 않고 `--check`가 통과합니다. 이 저장소는 Prettier를 쓰지 않아 `.prettierignore`가 없습니다.

모든 GameKit 모듈(SDK·진단·벡터 로더·audio·bm·save·pwa·pwa-build)이 dist 커밋 `c819a0b48fb650ee8222f7d5ea90a63a2b9306d1`(SDK 0.41.3, 소스 커밋 `bb3f59614c8d4da8188a3ffdc2eff43314fabe5f`, manifest SHA-256 `d9c141ee18be4ce7a33cc8c39bdba75d5cd76e0b8ecdf7c2038386bc75cd9851`) 하나를 씁니다. Pages workflow는 `src/main.js`·`audio.js`의 모든 `bloom-gamekit@` 핀이 이 커밋 하나인지와 모듈별 SHA-256 고정값을 확인합니다.

- 0.39.1(`fcd3a02`) → 0.41.3(`c819a0b`)에서 바뀐 모듈: `rendering.js` `cf39f38e…`→`08a11090…`(v0.39.3~v0.40.2: 숫자 텍스처 premultiply 수정, depth, drawQuads 할당 감소, opt-in orderedMeshQuads), `vector-assets.js` `de7093c5…`→`b3e6a20d…`·`vector-assets-loader.js` `277a4407…`→`f53c266c…`(v0.40.3 scale 0 허용), `interpolation.js` `acad7ad9…`→`854e9034…`(v0.40.4 복사 성능), `save.js` `50164b43…`→`540b2af2…`(v0.40.0 migrate 오류 → `unreadable`), `pwa.js` `4f30dd7b…`→`295b5918…`·`pwa-build.mjs` `dc00f87a…`→`f4f213c2…`(v0.40.1·v0.41.0·v0.41.3). 그대로인 것: `input.js`·`simloop.js`·`camera.js`·`navigation.js`·`scenario.js`·`audio.js`·`debug-tools.js`·`bm.js`·`bm-ima.js`.
- Breaking: v0.41.0 pwa는 `precache`·`onUpdate`·`update()`를 지워 맞췄습니다(새 버전 알림·문구 `pwa.update`·`pwa.reload`·알림 색 제거). v0.40.0 save는 BOUNKO가 `migrate`를 쓰지 않아 해당이 없습니다. 새 모듈 `boot`(v0.41.1)·`i18n`(v0.41.2)은 쓰지 않으며, 이 저장소에는 manifest 모듈 목록을 고정 검사하는 스크립트가 없습니다.

## GameKit v0.7.2 + non-scaling egg cracks (0.23.4)

The player, 24 enemy species (including both standalone bosses), and 24 companion eggs now use SVG source assets under assets/vector. The player SVG owns its direction expressions and idle, dash, charge, hit, roll, and death clips. Enemy SVG metadata owns idle, windup, attack, hit, and death clips, plus state expressions, outline geometry, and attachment sockets. Runtime JavaScript maps current game states to those asset names; collision shapes, physics, game rules, input, saves, and combat VFX remain in their existing systems.

Each of the 24 egg SVGs keeps its two authored crack centerlines and round caps, now with <code>stroke-width="1.5"</code> and <code>vector-effect="non-scaling-stroke"</code>. The cracks therefore stay 1.5 CSS pixels wide through SVG viewport normalization, camera zoom, and the egg's animated transforms; non-crack decoration remains on the ordinary scaling-stroke path.

The 0.23.4 release pinned GameKit v0.7.2 dist commit `f4de64ab4a0a038e8a48ff24e2b6608a80ae0b7d`; the manifest SHA-256 was `772c3985a36d2c27500671b73b155d24d7ca5aff3dd72f119d19c9d99846d1ac`, `vector-assets.js` was `c23a6170a0c5ad79856acc2eab83298e627404f96aa0d979465dd8c2dd865a00`, and `rendering.js` was `b4cedf03b46182c4f35a76a194fc488f9d7a8b327fda02b6fe293f68e9b46840`. The matching audio module remains `7e3e16d34ce88124e6ba7699f16d23107a3e42ee93ea5a16691e856e5865c14a`.

## Original SVGs with startup compilation (0.23.7)

The app publishes the 49 authored SVG files directly and has no compiled actor/egg bundle. `vector-assets.manifest.js` holds each stable runtime key, relative source path, and expected SHA-256. Before the first playable screen is created, `vector-assets-runtime.js` asks the pinned GameKit `vector-assets-loader.js` (see the 0.39.0 pin section) to fetch each original source, verify its exact bytes, and compile it once with the original `curveSegments: 16` and round-cap `strokeArcDivisions: 12`. Per-source input is capped at 64 KiB; SDK source-path diagnostics stay disabled. The loader retains successful compiled assets in its bounded 49-entry cache. `vector-actors.js` builds retained renderer assets once and only updates animation poses during frames.

The Bounko artwork uses centered local coordinates and includes empty no-op pose objects. The SDK loader normalizes only compiler input after verifying the untouched response bytes; the source SVGs in Git and Pages remain unchanged. `npm run vector-assets:check` verifies the 49-file manifest and every source hash. `npm run test:vector-assets` checks the URL resolution and startup handoff contract. The Chromium regression flow also compares hashes of each compiled asset's geometry, original viewBox, metadata, parts/pivots, expressions, sockets, and clips against compact fingerprints of the PR58 generated baseline; the fingerprint fixture is test-only and omitted from Pages.

All rendering goes through one GameKit `WebGLDevice` and one `VectorContext`. The context owns the vector paint stream, the mesh renderer and the shader (yarn and sketch) materials; the game creates no `Renderer2D`, `MeshRenderer` or `VectorRenderer`. Each frame calls `context.beginFrame({clearColor})`, applies the camera with `cameraView.applyToContext(context)`, draws analytic shapes through one `PrimitivePainter` and every SVG actor through `createVectorActor(context, compiled, options)` and `context.drawVectorActor(actor, { matrix })`, then calls `context.endFrame()`. The game does not flush or order renderers by hand; the context keeps painter order. Static SVG meshes upload once and remain the only authored actor and egg geometry source; JavaScript maps game state to clips and expressions.

The Pages build publishes the original SVG files and a small manifest only; it does not include generated compiled meshes or a sample. The SVG source payload is 356,397 bytes, while the former `vector-assets.generated.js` payload was 1,446,734 bytes. `build.json` records the per-file source hashes, source count and byte total, manifest/runtime file hashes, and the verified SDK loader commit and digest.
## GameKit v0.3.1 (0.22.6)

공식 v0.3.1 dist로 8개 SDK 모듈과 manifest 핀을 갱신했습니다. LocalInputPreview는 사용하지 않으며 전투·60 TPS·게임 규칙은 유지합니다. 사용자 요청에 따라 이번 SDK 패치 갱신은 정적 코드·SHA 검사만 수행하며 브라우저 검증은 생략합니다.

## SDK 후속 수정 (0.22.5)

GameKit PR48의 releasePreview→지연 authority 복귀 수정을 포함한 공식 dist로 8개 모듈 핀을 갱신했습니다. Bounko는 LocalInputPreview/releasePreview를 사용하지 않으며 기존 표시 어댑터·전투·60 TPS는 변경하지 않았습니다. [후속 검증 기록](../docs/verification-sdk-followup-2026-10-13.json).

## 공통 표시 프레임 (0.22.4)

presentation-view.js는 GameKit의 RenderObject.renderSchema와 PresentationRuntime.capture/frame 계약에 게임 표시 필드를 연결합니다. 완료한 고정 틱마다 한 번 수집하고 렌더마다 한 프레임을 읽습니다. 플레이어의 위치·구르기·페이싱·새싹 변형, 적/전투 펫의 높이·방향·능력 표시, 알·탄환·잔상·드롭의 위치를 공유하며 체력바·속성 표식·연결선·플레이어 콤보 위치도 표시 좌표를 사용합니다. 기존 플레이어 전용 previous/current 보간 함수는 제거했습니다.

표시 지연은 현재 60 TPS의 한 틱(약 16.7ms)입니다. 위치 외삽이나 별도 예측 전투를 실행하지 않습니다. 수집/표시의 단조 로컬 시계는 완료한 시뮬레이션 시각에서 다음 한 틱까지만 진행합니다. 일시정지는 시계를 유지하고 도움말의 0.5배속에 같은 비율을 적용합니다. 실제 hitstop·timeScale·재충전·회피·스킬 시간과 전투 판정은 기존 step에 남아 있습니다. 향후 30 TPS 이하 전환은 별도 밸런스/실행 변경이며 이번에는 60 TPS를 유지했습니다.

목록은 현재 시뮬 배열 대신 frame.forEach에서 생성해 표시 시각까지 제거된 오브젝트를 유지합니다. 새 스테이지/리셋/소개 컷은 새 revision으로 이력을 끊습니다. 부착 대상은 ID로 같은 프레임에서 찾고, 사라진 대상을 원본 좌표로 대신 그리지 않습니다. 발사 시점이 알려진 잔상은 initialSource를 제공하고, 탄환·잔상은 제한된 renderPath를 사용합니다. 틱 안에서 생성·제거된 물체와 충돌 꺾임은 표본만으로 복원하지 않습니다. 명중 위치에 남는 입자·고정 장판·텍스트 등 사건 효과는 원래 세계 좌표를 유지합니다. 상단 수치·입력 버튼의 준비 여부는 실제 플레이 상태를 즉시 표시합니다.

실제 Edge 모바일/PC E2E는 61.0초에 통과했습니다. 같은 혼합 전투 300틱의 10개 권위 상태 표본은 기존 버전과 일치했습니다. 최종 PC 표본의 틱+렌더 평균은 2.49→2.72ms, p95는 3.70→3.50ms이며 수집 비용은 평균 0.23ms였습니다. 이는 해당 PC의 CPU 제출 비용이며 기기 GPU/FPS 보장이 아닙니다. 검증과 비용 결과는 [표시 프레임 검증 기록](../docs/verification-presentation-2026-10-13.json)에 기록합니다. 기능 시나리오별 상한은 180초이며 실제 휴대전화/Safari와 장시간 부하는 별도 미검증 범위입니다.

## 공통 SDK 최신화 (0.22.3)

GameKit PR44의 검증된 dist로 기존 7개 공통 모듈을 통일했습니다. 게임 모드·60 TPS·전투 수치·입력·세이브와 도움말의 0.5배속 시연은 유지합니다. 실제 사용하는 createLoop/Scenario 경로의 API는 호환되며 추가 연결이 필요하지 않았습니다. input/camera/navigation/audio는 이전 핀과 바이트가 같습니다. rendering/simloop/scenario 번들은 변경됐으며 실제 사용하는 Renderer2D의 차이는 번들 내부 이름 변경입니다. 대표 실제 실행으로 호환성을 검증했습니다. [SDK 무결성 및 검증 기록](../docs/verification-gamekit-2026-10-13.json).

실제 Edge 모바일 390×844 / PC 1366×768 E2E **49.887초 PASS**, JS 오류 0. 플레이 입력·도움말 자동 시연·직접 URL/F5/이력·소개 재생과 사용자 소리 활성화·스킬 프리뷰 실제 피해/정지/다시 보기·저장/부모 진행 불변을 확인했습니다. 런타임이 요청한 7개 SDK 모듈은 모두 같은 고정 dist였습니다. 멀티플레이 결정론은 해당 없으며 실물 휴대전화·Safari·장기 플레이는 미검증입니다.

## 첫 플레이 조작 시연 (0.22.2)

대기 화면의 **조작 배우기**는 공격·이동·성장 장면을 자동 재생합니다. 기존 Scenario와 격리된 실제 게임 프리뷰에서 발사 버튼 입력 → 잔상 이동 → 재입력 → 몸 충돌, 빈 곳을 눌러 구르기, 처치 → 드롭 회수 → 다음 스테이지를 보여 줍니다. 짧은 자막과 입력 표식을 함께 표시하며 시연은 0.5배속입니다. 성장 장면의 적 체력·클리어 목표만 시연용으로 축약하며 본게임 전투 수치는 유지합니다. 보스는 3스테이지마다 등장한다는 흐름을 자막으로 안내합니다.

첫 플레이의 버튼 안내는 전투를 막지 않습니다. 닫은 안내는 설정의 **버튼 안내 다시 보기**로 다시 켤 수 있고, 소개에서도 **조작 배우기**로 이동할 수 있습니다. 공격 버튼은 발사·돌진·장전 상태와 공격 탄 수/재충전 진행을 표시하며 기존 터치 영역을 유지합니다. 한국어 HUD의 체력·콤보·명중·속도·처치 표기를 통일했습니다.

실제 Edge 모바일 390×844 / PC 1366×768 핵심 E2E 29.784초 PASS: 자동재생·실제 명중/이동/성장·저장 불변·입력 버튼 가시성·직접 URL/F5·장면 선택·다시 보기·뒤로·닫기/재열기·실제 터치/키보드·비차단 안내·소개에서 연결·한영 전환. JS 오류 0, 도움말 스크롤/가로 넘침 0. 실제 휴대전화와 Safari는 미검증입니다. [검증 기록](../docs/verification-first-play-2026-10-13.json).


## 테마 선택과 자동 부화·합성 (0.22.1)

게임 시작 → 테마 카드 목록 → 해금된 테마 클릭 즉시 그 테마 최초 스테이지로 출발합니다. 현재 정의는 화원(garden, 1), 동굴(cave, 4), 서리 정원(frostGarden, 7), 산성 늪(acidMarsh, 10)입니다. 구간 경계는 C.stage.mapEvery에서 계산되며 현재 3입니다. 13 이후는 기존 가중 테마 선택을 유지합니다.

해금은 직전 테마의 보스 격파 횟수를 조회합니다. 화원은 항상 가능, 균사 동굴은 화원 보스 3회, 서리 정원은 균사 동굴 보스 4회, 산성 늪지는 서리 정원 보스 5회입니다. 저장된 처치 횟수는 실제 전투 테마 ID에 그대로 보존하며 다른 테마로 이관·가산하지 않습니다. 같은 보스 종이 여러 테마에 나와도 현재 구간 테마에만 기록합니다. 일반 적·소환·중복 사망·프리뷰는 제외합니다. 선택 시작은 해당 정의의 unlockStage를 사용하며 현재 성장·장비·자동 부화/합성을 보존합니다.

이전 개별 스테이지 선택·집계 코드는 제거했습니다. 기존 stageProgress는 읽거나 변환하지 않고 새 themeProgress만 저장하므로 잘못된 스테이지 기록으로 테마가 해금되지 않습니다. 나머지 저장 데이터는 유지합니다. 저장 의미 변경에 따라 관리 규칙의 MINOR 버전으로 올렸습니다. 자동 부화는 선호 종 우선·획득 순서와 빈 슬롯만 사용하며, 자동 합성은 장착·잠금·종/등급별 예비 1마리를 보호합니다.

## 공통 계열 탭·미니 테크트리 (0.20.1)

PC도 모바일과 동일한 11개 직접 접근 탭·계열별 미니 트리·선택 상세를 사용합니다. 851px 이상에서는 트리와 상세를 나란히, 그보다 좁은 화면에서는 기존 세로 배치로 표시합니다. 별도 전역 그래프 모드나 전환 버튼은 없습니다. `tech-view.js`가 한 렌더 경로를 소유하고 기존 상세 카드·구매·프리뷰 이벤트를 그대로 재사용합니다. PC 그래프의 좌표·라우팅·교차선·루트 이동 코드와 DOM/스타일은 제거했습니다.

AND 조건·다른 계열 조건 칩·스탯 선행 조건·구매·프리뷰·직접 URL/F5/뒤·앞 이동을 유지합니다. 선택별 트리/상세 스크롤과 프리뷰 종료 후 포커스를 복원합니다. 전투·스킬·구매 핸들러는 v0.20.0과 바이트 동일합니다. 실제 Edge 390/1280px 상호작용 E2E(7.9초), 390×568/768×844/851×650/1920×1080 영어 배치 검사 및 기존 consumer 회귀(11.5초)를 통과했습니다. [검증 결과](../docs/verification-unified-tech-2026-10-12.json).

## 전체 시전형 스킬 동선 (0.20.0)

시전형 스킬 8개 모두 플레이어 본체가 적절한 위치로 이동한 뒤 준비·시전·복귀합니다. 스킬별 접근 방향·거리·시간·이징은 `ultimates.js`의 기존 sequence로 구분합니다. 벽·장애물·사거리를 지키며, 콤보는 시전 중 표시를 유지한 뒤 종료 때 소모합니다. 본게임·프리뷰·소개는 같은 실행을 공유하고, 적중형 패시브는 기존 타격 효과를 유지합니다.

각 스킬의 동선, 생명주기, 성능 전용 변경과 연출 추가의 분리 측정, 실제 브라우저 검증 및 한계는 [시전 동선 검증 기록](../docs/skill-choreography-2026-10-12.md)에 있습니다.

## 회피 엘리트 (0.19.0)

일반 야생 적의 25%가 기존 공격을 유지하는 `Evasive` 공통 능력을 가집니다. 보스·소환 적·펫은 제외합니다. 개체별 고정 위상으로 3.2초마다 860ms 회피창이 열리고, 실제 플레이어 일반 돌진이 물리 반경에 충돌할 것으로 예측될 때 덜 막힌 측면으로 한 번 임펄스를 적용합니다. 빗나감·양쪽 장애물·빙결·공격 준비·도약·시전 중에는 발동하지 않습니다. 무적이나 순간이동은 없으며, 양옆 꺾쇠·200ms 사전 웅크림과 밝기·창 중 약한 흔들림·실제 이동 잔상 두 개·짧은 바람 소리로 상태를 보여줍니다. 첫 조우 안내와 한영 상세 위키를 제공합니다. 기존 스킬 프리뷰·소개 장면·저장 상태는 별도로 유지합니다.

Edge 155의 390×844 실제 Matter/WebGL 실행에서, 장애물 없는 240px 거리의 scout를 상대로 고정 seed와 개체 ID 1000~1299로 실제 발사·잔상 도착·일반 돌진을 300회 실행했습니다. 회피 능력 보유 적에게 충돌 예측이 성립한 300건 중 108건(36.0%)에서 발동했고, 이 조건에서는 108건 모두 실제 돌진 접촉을 피했습니다. 이는 모든 전투의 회피 성공률을 보장하지 않습니다. 약한 임펄스 fixture의 실제 피격은 실패로 집계했고, 한 창에 서로 다른 두 돌진이 와도 한 번만 회피함을 확인했습니다. 자연 생성 100개 중 정확히 25개 선택·25개 서로 다른 위상, 빗나감·벽·동결·공격 준비·도약·시전 보존, 한영 도움말, 사용자 제스처 후 효과음 재생, 기존 스킬 프리뷰 5종 자동재생과 실제 피해를 검증했습니다. 전체 적 기준의 발생 비율과 능력 보유 적의 발동률은 서로 다른 지표입니다.

## 봉선화 플레이어와 페이싱 (0.17.1)

플레이어는 승인된 선 없는 봉선화 시안의 둥근 민트 몸·작은 새싹·한 점 눈을 사용합니다. `player-presentation.js`가 `playerUnit.presentation` 아래 시선·몸 변형·새싹·구르기·충돌 표시 상태를 소유합니다. 조준과 명시적 입력이 눈 방향을 정하며 물리 속도나 외부 넉백이 얼굴을 뒤집지 않습니다. 평상시 몸은 회전하지 않고 새싹은 화면 위로 향합니다. 돌진 중 진행 축으로 몸을 늘리고 새싹을 반대로 휘며, 실제 고체 충돌은 압축 복귀 후 55ms 늦은 새싹 흔들림을 남깁니다. 구르기에서만 짧게 회전하고 위쪽으로 복귀합니다. 고정 tick의 표시 갱신과 렌더 보간은 공통 실제 게임·소개·프리뷰 경로를 사용합니다. 물리·피해·탄 정렬·저장 규칙은 유지합니다.

Edge 155, 390×844 실제 Matter/WebGL에서 네 방향 조준·발사·돌진, 반대 넉백의 시선 유지, 키보드 구르기와 복귀, 실제 충돌 압축과 지연 흔들림을 확인했습니다. v0.17.0 main과 소개 1,680 tick 및 레이저 240 / 냉기·산성 270 tick의 위치·속도·HP·명중·피해·적 상태가 동일했습니다. 격리 장면 저장 쓰기 0회, JS 오류 0건입니다. 표시 모델은 30/144Hz dt 비교와 읽기 전용 보간을 검증했습니다. [검증 결과](../docs/verification-player-2026-10-11.json), [아래쪽 조준](../docs/seed-aim-down.png), [돌진](../docs/seed-dash-mobile.png), [구르기](../docs/seed-roll-mobile.png), [충돌](../docs/seed-impact-mobile.png), [소개](../docs/seed-intro-mobile.png), [프리뷰](../docs/seed-preview-mobile.png).

PR33의 최초 자동 발사 예약 수정까지 최신 main `e563e09`를 통합했습니다. 냉기·산성 프리뷰 각 270 tick을 다시 비교해 전투 상태 동일·저장 쓰기 0·오류 0을 확인했습니다. [최신 main 재검증](../docs/verification-player-main-update-2026-10-11.json).

## 냉기·산성·두 신규 테마 (0.17.0)

냉기는 잔상 감속 → 즉시 빙결 → 돌진 파쇄의 3단계입니다. 2단계 돌진은 빙결을 유지하고, 3단계는 실제 돌진 피해 명중 시 빙결을 소비해 공격력 50% 파쇄 피해를 추가합니다. 퍼펙트 플래그는 조건이 아니며 정지 접촉은 발동하지 않습니다. 1.2초 빙결과 해제 후 2초 재빙결 방지는 공통 Unit 상태입니다. 물리 몸체·외부 넉백과 기존 상대접근속도 피해식은 유지합니다.

산성은 3초 방어력 20% 감소 → 2초 잔류 지대(0.5초마다 공격력 10%) → 반경 확산입니다. 모든 공격은 공통 유효 방어 계산을 사용하고 지대의 출처·진영을 보존합니다. 활성 지대의 밝은 경계·만료 고리와 흐릿한 장식 웅덩이를 구분합니다. 7단계 서리 정원(rootstalker/deepthorn), 10단계 산성 늪지(sporemoth/fireant)를 추가하며 기존 화원·동굴은 유지합니다. 네 종의 몹·펫·알·등급 능력은 공통 데이터·능력·렌더를 사용합니다.

실제 Edge/Matter/WebGL 대표 검증 PASS, JS 오류 0. 650px에서 잔상 접촉 후 150ms 늦게 입력한 돌진은 850ms에 파쇄되어 1.2초 빙결에 350ms 여유가 있었습니다. 2단계 빙결 유지·3단계 파쇄·퍼펙트 아닌 돌진·정지 접촉·재빙결 경계·산성 방어/진영/만료·네 몹과 네 펫·한영 390px 카드·PC 그래프를 확인했습니다. [짧은 기록](../docs/verification-elements-2026-10-11.json), [서리](../docs/frost-theme.png), [산성](../docs/acid-theme.png), [모바일 영어](../docs/acid-tech-mobile-en.png).

## 공통 화면 이동·시나리오 실행

GameKit의 `navigation.js`가 해시/옵션·브라우저 이력·상태 구독을, `scenario.js`가 고정 tick 명령 타임라인·재생·pause·종료를 담당합니다. 기존 `index.html`의 hash 파싱·URL 생성·popstate/hashchange 중복 처리와 소개 이벤트 cursor를 제거했습니다. 메뉴 UI/선택/스크롤/포커스·게임 입력·구매·실제 전투/Renderer는 Bounko가 소유하며, 프리뷰/소개는 기존 격리 iframe을 유지합니다. 재시작/반복은 새 iframe 게임 인스턴스로 복원하고 닫기는 오디오·입력·RAF·WebGL 자원을 정리합니다.

사용 중인 공통 모듈 전체(interpolation/rendering/input/simloop/camera/navigation/scenario/audio/diagnostics/vector-assets)는 GameKit **0.14.3** dist `418e17c455db56d6ed073d82d115191d9dd8bf04`에 고정하며 source commit은 `dd59a57fcf66409cef16632ffb433c0b760324fa`입니다. 전체 dist manifest SHA-256은 `20244c2beeee33719f407a9baa92c55a4bd55a0e4eb9f094590bb0eed652296e`입니다. Pages workflow는 주요 공통 모듈의 개별 SHA-256, diagnostics/audio/vector loader와 함께 version·source·dist 커밋이 일치하는지 검사하고 build.json에 provenance를 기록합니다.

GameKit 저장소의 `npm run test:consumer`가 공개 Bounko의 모바일/PC 메뉴·프리뷰·소개·저장 불변·전투 설정 복귀를 검사합니다. `BOUNKO_URL`로 로컬 검증 서버를 지정할 수 있습니다. 실제 결과와 성능 표본/미검증 범위는 통합 PR에 기록합니다. 녹화 인코더는 추가하지 않았습니다.

## 모듈 대조와 목표 선택 비용 정리

Bounko는 60 TPS solo createLoop를 사용하며 LocalInputPreview·네트워크 세션·submitInput을 연결하지 않습니다. 최신 SDK의 LocalInputPreview.isActive/active는 이 게임에서 사용하지 않습니다. SDK 갱신이 네트워크 예측 개선을 제공한다고 주장하지 않으며 별도 예측/보간 엔진도 추가하지 않습니다. 기존 Scenario 기반 스킬 프리뷰·소개·조작 시연은 네트워크 LocalInputPreview와 다른 기능입니다.

controllers.js의 몹·펫·소환물 최근접 목표 선택을 하나의 단일 순회로 통일하고, 치유 대상의 결손 비율/거리 우선순위도 정렬 없이 선택합니다. 탐지 반경의 엄격/포함 경계와 같은 점수의 기존 순서를 보존합니다. world.targets의 snapshot은 공격 도중 spawn/death 의미를 유지하기 위해 그대로 둡니다. Unit IS-A 본체, controller/presentation HAS-A, 공격/회피 CAN-BE mixin 구조와 게임 알고리즘 소유권은 유지합니다.

동작/저장/표현을 바꾸지 않는 내부 정리이므로 버전 0.19.0을 유지합니다. [검증·비용·유지 근거](../docs/verification-runtime-cost-2026-10-12.json)를 참조하세요.

## 실행

저장소를 내려받아 정적 HTTP 서버로 제공합니다. Node.js가 설치된 환경에서는 다음 명령으로 실행할 수 있습니다.

```sh
git clone https://github.com/byh-playground/bloom-bounko.git
cd bloom-bounko
npx --yes http-server . -p 8000 -c-1
```

브라우저에서 `http://localhost:8000/`을 열고 **게임 시작**을 선택합니다. 외부 라이브러리의 최초 로딩에는 인터넷 연결이 필요합니다. 공개 실행: **[BOUNKO](https://byh-playground.github.io/bloom-bounko/)**.

## 프리뷰 자동 재생 (0.18.1)

오디오 잠금 해제 완료를 기다리느라 공개 프리뷰가 tick 0에서 멈추던 시작 순서를 수정했습니다. 시뮬레이션을 먼저 재생하고 오디오 허용은 기존 사용자 제스처 경로로 처리합니다. 사용자 제스처 없이 신규 네 스킬과 기존 레이저의 tick 진행/피해를 실제 Edge에서 확인했습니다. [검증](../docs/verification-preview-autoplay-2026-10-12.json).

## 속성별 장착 스킬 (0.18.0)

번개·화염·냉기·산성 각 계열의 마지막 기술 뒤에 3포인트 장착 스킬을 추가했습니다. 빙화 정원은 300ms 준비 후 반경180·공격력35%·빙결2.4초와 4초 감속20% 지대(3콤보/12충돌), 뇌광 사슬은 220ms 준비 후 최대4명 순차 방전·첫70%/이후45%와 기존 전도 표식(3/10), 화염 씨앗은 300ms 준비 후 실제 곡사 투사체 착탄에서 반경130·90% 피해와 기존3초 점화(4/12), 산성 분수는 280ms 예고 후 반경120·4초·500ms마다10% 피해와 기존20% 방어 감소 갱신(4/12)입니다. 탄약 비용은 모두1개입니다.

기존 슬롯·순환·콤보 초기화·일반 돌진 시리얼별 재사용 충돌·빙결 파쇄는 유지합니다. 스킬/지속 피해가 콤보나 재사용을 채우지 않으며 잔여 효과만 자연스럽게 다음 공격을 돕습니다. 기존 재빙결 제한도 유지해 파쇄 직후의 적을 즉시 다시 얼리지 않습니다. 냉기 상태는 UnitStatus, 화염은 실제 공통 arc 투사체/착탄/범위 피해/점화, 산성은 기존 장판, 번개는 공통 전도 표식과 방전 VFX를 재사용합니다. 장판은 스킬 종료 뒤에도 수명까지 유지하고 사망·씬 정리 시 제거합니다.

표시 명칭을 한영 UI·도움말·위키·프리뷰에서 스킬로 통일했습니다. 내부 ultimate ID/저장 키/슬롯 노드는 유지합니다. 스킬 설명과 위키8종/프리뷰는 같은 정의 수치를 읽으며 속성 미니 트리·직접 탭·PC 선행 연결·편성에도 반영됩니다. 피해 숫자는 각 실제 적중/틱마다 별도로 표시합니다.

실제 Edge155 / Matter·WebGL 검증: 공격력100·방어0에서 냉기3대상 총105, 번개4대상205, 화염3대상 착탄270+점화81, 산성3대상8틱240. 준비 중 피해0, 화염 비행 중 피해0·실제 착탄 뒤 피해, 상태/장판 종료, 준비 중 타깃 소실 시 취소/발동 후 정상 완료, 스킬 적중의 콤보/재사용 충돌 증가0·저장 쓰기0을 확인했습니다. 기존 main의 레이저240/연쇄가속240/빙결파쇄270 tick 전투 결과가 동일합니다. 모바일390×844·390×568/PC1280×800·한영, 네 스킬12P 해금·기본1슬롯/가득 찬 슬롯 보호·위키8종/프리뷰 닫기 PASS. 사용자 제스처 뒤 새 화염 준비/발사/착탄 사운드 재생, voice 종료0, JS/요청 오류0. [전투 검증](../docs/verification-element-skills-2026-10-12.json), [UI/사운드](../docs/verification-element-skills-ui-2026-10-12.json), [냉기](../docs/skill-iceGarden-mobile.png), [번개](../docs/skill-lightningChain-mobile.png), [화염 착탄](../docs/skill-fire-impact-mobile.png), [산성](../docs/skill-acidFountain-mobile.png).

## 모바일 계열 직접 선택 (0.17.3)

드롭다운을 없애고 11개 계열을 아이콘·짧은 한영 이름의 두 줄 탭으로 항상 표시합니다. 한 번 터치하면 같은 메뉴 라우터로 해당 계열 첫 노드에 이동하며 현재 계열은 테두리·배경·점 표시와 aria-pressed로 구별합니다. 390px에서 탭은 약57×44px입니다. 가로 스크롤이나 더보기 없이 모든 계열에 바로 접근합니다. 미니 트리·고정 상세·기존 구매 이벤트와 PC 그래프는 유지하며, 상단 닫기 배치와 짧은 화면의 상세 높이만 조정해 트리와 투자 버튼 공간을 확보했습니다.

기존 Edge 대표 검증을 재사용해 390×844·390×568 ko/en, 계열 전환·조건 칩·투자·프리뷰·해시/뒤로가기·PC 복원 PASS. 두 줄에 모든11개 탭 표시, 터치44px 이상, 전체 화면 넘침·트리/상세/버튼 겹침·JS 오류0. [결과](../docs/verification-family-tabs-2026-10-12.json), [한국어](../docs/family-tabs-mobile-ko.png), [짧은 영어](../docs/family-tabs-short-en.png), [조합](../docs/family-tabs-combination-short-en.png).

## 모바일 미니 테크트리 (0.17.2)

650px 이하에서는 상단 계열 선택·남은 포인트, 중앙 미니 트리, 하단 고정 상세·투자/프리뷰를 사용합니다. 냉기처럼 짧은 경로는 가로로 연결하고, 회피처럼 갈라지는 경로는 실제 선행 관계에 맞춰 배치합니다. 모든 노드는 읽을 수 있는 크기로 유지하며 많은 계열은 트리 영역 안에서 스크롤합니다. 네 장 단위 페이지 구현과 문구는 제거했습니다. 다른 계열 선행 조건은 긴 교차선 대신 충족 아이콘이 있는 계열 칩으로 표시하고 탭하면 정확한 선행 노드로 이동합니다. 상세에는 개별 기술 이름과 충족 여부, A+B 모두 필요, 1/2 등의 진행률을 표시합니다. 잠금·투자 가능·획득·선택은 아이콘·텍스트·테두리로 구별합니다.

미니 트리는 같은 기술/스탯 정의를 읽고 상세와 투자/프리뷰 버튼은 원본 DOM 및 이벤트를 이동해 재사용합니다. PC 전환 시 원래 위치로 복원합니다. 게임 수치·가격·구매·저장 규칙 및 PC 그래프는 유지합니다. 상세 내용만 스크롤하고 투자 버튼은 항상 하단에 남습니다. 해시·뒤로가기·직접 진입과 언어 전환도 같은 메뉴 라우터를 사용합니다.

실제 Edge155 / 390×844·390×568·1280×800에서 한국어·영어, 냉기3단계·회피8개·스탯11개, 조합0/2→1/2→2/2·구매·다른 계열 이동·스탯 선행/투자·프리뷰 닫기·해시 재로딩/뒤로가기·PC 카드 복원 PASS. 전체 화면 넘침·트리/상세/버튼 겹침 0, JS 오류 0. 검증용 새 브라우저 컨텍스트의 성장 데이터를 사용했으며 실제 구매는 기존 learnTech/learnStat 경로를 거쳤습니다. 재로딩 시 기존 규칙의 해금 집합 정렬 외에 진행도 값은 유지합니다. [검증 결과](../docs/verification-mobile-mini-2026-10-12.json), [냉기](../docs/mini-frost-mobile-ko.png), [조합](../docs/mini-combination-mobile-ko.png), [회피](../docs/mini-evade-mobile-ko.png), [짧은 영어 화면](../docs/mini-frost-short-en.png).

## 피해 숫자 위치 (0.16.2)

피해 숫자는 HUD Grid의 기본 위치를 없애고 공통 SDK의 CSS 픽셀 투영을 한 번 적용합니다. 피격 Unit의 실제 발 높이와 연타 숫자를 인게임·프리뷰에서 같은 경로로 표시합니다. 기존 검증: DPR2·서로 다른 줌에서 오차0.05px 미만, 발 높이40 반영. [기록](../docs/verification-mobile-tech-2026-10-11.json), [인게임 숫자](../docs/damage-game-position.png), [프리뷰 숫자](../docs/damage-preview-position.png).

## HUD·카드 선택·스킬 조건 (0.16.1)

PC 전투 HUD는 체력·공격 탄과 스킬 슬롯을 세로로 쌓아 함께 읽히게 합니다. 트리 카드 선택은 테두리와 연결선으로 강조하며 다른 카드의 구매 가능·잠금 색상을 유지합니다. 선택된 카드를 다시 누르면 선택을 해제합니다.

스킬 발동/재사용 충돌은 포자 회오리(storm) 3콤보/10회, 연쇄 가속·탄성 폭발 4콤보/12회, 레이저 5콤보/15회입니다. 레이저는 발사 중 유효한 적을 초당120도로 추적하며, 사망 시 다음 적으로 같은 속도로 돌고 없으면 마지막 방향을 유지합니다. 최단 각도차를 dt로 제한하는 공통 turnToward를 사용하고 실제 빔 상태를 피해·렌더가 공유합니다. 800ms·80ms 간격10펄스·폭30px·피해 예산1.65는 유지합니다.

실제 Edge155: UI 대표 확인 PASS3.534초(1366×768·390×844), HUD 겹침0·일괄 어두워진 카드32→0·전환/해제·구매 상태 보존. 스킬 대표 확인 PASS4.576초: 임계 콤보 미만/이상, 재충전·중복 충돌 제외, 실제 이동/사망 추적·60TPS당2도·±179도 경계·초과 회전 방지·적 소멸 후 유지·네 프리뷰 조건/위키/카드 잘림0. JS 오류0이며 추적 검증은 로컬 서버의 제어된 실제 전투 fixture를 고정 tick으로 진행했습니다. [짧은 기록](../docs/verification-ui-ultimate-fix-2026-10-11.json), [PC HUD](../docs/ui-hud-desktop.png), [모바일 HUD](../docs/ui-hud-mobile.png), [카드 선택](../docs/ui-selection.png), [레이저 추적](../docs/laser-tracking.png).

## Rally 보스 3종 (0.16.0)

기존 꽃잎포식자·탄성갓을 남기고 데스웜·군락모함·집게사냥꾼을 추가했습니다. 같은 판의 화원 보스 방문은 꽃잎포식자→군락모함→집게사냥꾼, 동굴은 탄성갓→데스웜으로 순환합니다. 기존 3·6·9…단계 보스 흐름과 맵·성장·저장 ID는 유지합니다.

데스웜은 `Burrowable`+연사·파열을 지원하는 `ProjectileFireable`, 모함과 비행충은 `Summonable`+`Returnable`, 집게사냥꾼은 `Meleeable`+`Hookable`을 조합합니다. 능력별 ms 상태와 교체 가능한 컨트롤러를 사용하며 같은 Unit·피해·XYZ 접촉·렌더 경로가 적과 펫에 적용됩니다. 살색 이빨 입·마디, 씨앗 벌집·꽃잎 날개·출격구 4개, 갈색 몸·주황 집게와 중립 팔레트는 [Rally 원본](https://github.com/byh-playground/rally-frontier/blob/89ff07ffe87de2ff7aa293dc7117aad5992b5513/index.html)을 따릅니다. 기존 파티클 레퍼런스의 지면 링·먼지·비행 궤적 표현을 현재 제한된 burst/ringFx·곡사 표시로 연결했습니다.

잠복은 이동650ms·분출 예고420ms이며 노출3,400ms 사이에 침탄을 연사합니다. 모함·비행충의 볼륨은 지면에 닿아 본체를 공격할 수 있습니다. 비행충은 모함당 활동·도킹 합계 최대4마리, 전체 소환24마리, 수명12,000ms이고 주인 사망 때 정리합니다. 집게는 발사 직전 위치를 확정하고 실제 XY·높이 접촉에서만 피해·끌기를 적용하며 적중·빗나감 모두 회수합니다.

세 보스도 동일한10% 알·종별 무늬·등급 테두리와3,000ms 펫 부활을 사용합니다. 일반부터 데스웜 연사·모함2마리 출격·집게 근접이 유효하며, 고급은 잠복·도킹·곡사 집게, 희귀는 파열·3마리·쌍집게를 해금합니다. 모함은 전설에서4마리, 희귀 이상 능력도 위력·체력·범위로 성장합니다. 공생 비행충은 기존 소환 알5%와 독립 펫 공격을 공유합니다. 한영 도감·도움말을 함께 갱신했습니다.

실제 PC Edge155의 대표 시나리오 PASS4.270초·JS 오류0. 고정 tick을 가속 진행해 실제 Unit·Matter 충돌·WebGL 렌더를 검증했습니다: 5종 보스 풀·기존 단계 전환·성장 드롭, 3종 본체 타격, 잠복·분출·파열, 출격·부상 귀환·도킹·회복·재출격·수명·주인 사망 정리, 집게 높이·적중 끌기·위치 고정·회피 빗나감·회수, 일반 펫 공격·희귀 쌍집게·3초 부활, ko/en 도감·390px 도움말·기존 소개 URL. [짧은 검증 기록](../docs/verification-boss-trio-2026-10-11.json). 화면: [데스웜](../docs/boss-deathworm.png) / [모함](../docs/boss-hivecarrier.png) / [집게](../docs/boss-clawhunter.png), 펫: [데스웜](../docs/pet-deathworm.png) / [모함](../docs/pet-hivecarrier.png) / [집게](../docs/pet-clawhunter.png).

투사체 유래 파열·곡사 폭발도 일반탄·집게와 같은 구르기 회피창을 적용합니다. 실제 Edge 대표 확인에서 구르기16.7ms의 피해·밀어내기는0, 회피 종료100ms와150ms의 파열 피해는25였습니다. 주변 유닛과 일반 범위 공격의 피해25는 유지됐고 JS 오류는0입니다.

## 플레이와 조작

| 입력 | 동작 |
| --- | --- |
| 화면 아래 공격 버튼 / Space / Enter | 준비 상태에서 자동 조준 잔상을 발사하고, 잔상이 진행 중이면 그 방향으로 돌진합니다. 잔상의 이동과 목표까지 남은 거리에 따라 차지가 진행됩니다. |
| W / A / S / D | 위 / 왼쪽 / 아래 / 오른쪽으로 회피 대시합니다. 방향을 함께 누르면 정규화된 대각선으로 대시합니다. 새로 누를 때 1회 실행하며 길게 눌러도 반복하지 않습니다. |
| 전장 클릭 / 탭 | 해당 방향으로 구르며 이동·회피합니다. 공격 중 구르기는 진행 중인 공격을 취소합니다. |
| 대기 | 판을 마치고 대기 화면으로 돌아갑니다. |
| 설정 | 물리 실험 설정을 엽니다. 플레이 중에는 시뮬레이션이 일시정지됩니다. |
| 대기 화면의 업그레이드 / 동행 / 도움말 / 상세 위키 | 성장 기술·능력치, 알·펫 편성과 합성, 빠른 조작 설명, 전체 게임 규칙을 확인합니다. |

게임 화면에서 WASD를 사용합니다. 메뉴·입력란과 Ctrl/Alt/Meta 조합에서는 게임 입력을 제출하지 않으며, 포커스 이탈이나 메뉴 진입 시 눌림과 대기 입력을 해제합니다. WASD와 화면 클릭은 동일한 회피 충전·쿨다운·공격 취소 규칙을 적용합니다.

새 잔상 생성은 수동·메아리·자동 연격 모두 공통 공격 탄 1발을 사용합니다. 기본 2발, 1,500ms마다 1발 순차 장전하며 HP 비용은 없습니다. 준비 탄이 80ms 정렬한 뒤 실제 생성 성공 시에만 차감하고 정렬 취소는 무료입니다. 이미 만들어진 잔상으로 수동·자동 돌진은 무료이고 회피 구르기는 별도 충전을 사용합니다. 실패한 생성은 소모하지 않습니다. 흡혈은 기본0%이며 실제 HP 피해에 투자한 비율만 회복합니다. 평상 접촉 피해는0, 명시적 공격만 피해를 주며 단계 전환은 현재 HP를 유지합니다. 돌진 피해는 공통 실제 충돌 속도 공식으로 계산합니다. 자세한 타이밍·반동·회피·보스·성장 규칙은 내장 위키를 참조합니다.

누적 처치·해금 기술·능력치 강화·알과 펫 소유권은 같은 브라우저와 같은 주소의 로컬 저장소에 보관됩니다. 진행 중인 판의 위치와 체력은 저장하지 않습니다. 저장 키 `bloom-impulse-progression-v3`는 유지하고 `{kills, defeats, unlocked, statLevels, companions:{inventory,slots,nextId}, pendingDrops:{pending}, ultimates:{slots}}`로 확장합니다. 기존 저장의 동행 필드가 없으면 빈 목록과 기본 1칸으로 시작합니다. 0.11.0의 현재 Definition에서 제거된 기술·선행 조건을 잃은 기술, 치명확률 투자 없이 남은 치명피해 투자만 제외해 포인트를 환불합니다. 누적 처치와 유효한 나머지 기술·스탯은 보존하고, 옛 기술 ID를 새 기술로 자동 변환하지 않습니다. 재선택할 자동 연격의 비용은 2 강화입니다.

## 자동 스킬 (0.13.1)

기존 조합 강화는 연결된 기술 트리의 스킬 해금 노드로 바뀝니다. 광채 개화(레이저) 5포인트, 포자 회오리·연쇄 가속 각 3포인트, 탄성 폭발 2포인트입니다. 기본 한 슬롯에서 시작하며 추가 슬롯은 1·2포인트로 해금하고, 로비에서 최대 세 개를 장착·해제·정렬합니다. Definition 가격 변경으로 예산을 넘는 기존 저장은 말단 기술부터 해제하고 성장·처치·동료 기록을 유지합니다.

스킬 발동에는 포자 회오리3콤보, 연쇄 가속·탄성 폭발4콤보, 레이저5콤보와 탄약1개를 함께 소비합니다. 장착 순서의 준비된 기술부터 시전하며 재사용까지 필요한 일반 공격 충돌은 포자10회, 연쇄 가속·탄성 폭발12회, 레이저15회입니다. 대기 중인 장착 기술은 함께 충전되고 같은 공격의 중복 접촉, 벽·몸 접촉, 동료·스킬 피해는 충전에 포함하지 않습니다. 각 기술의 비용·발동·충전·시퀀스는 데이터로 조정합니다.

레이저는 옆 이동 뒤600ms 응축하고800ms 동안 폭30px 광선을 유지하며 적을 초당120도로 추적합니다. 최단 각도차를 초당 각속도×dt로 제한하고 도달하면 초과 회전하지 않습니다. 현재 적 사망 시 다음 유효 적을 추적하며 없으면 마지막 방향을 유지합니다. 80ms 간격10회 관통 타격의 피해 예산은 공격력×1.65이며, 광선 표시와 피해 판정이 같은 빔 상태를 사용합니다. 장애물에서 끊기고 고도·거리 밖의 적에게는 닿지 않습니다. 적이 전멸해도 광선·반동·잔광·원위치 복귀를 마칩니다.

포자 회오리는 280ms 준비→880ms 나선 방출→260ms 여운, 연쇄 가속은 220ms 압축→90ms 돌진과 짧은 명중 쉼을 세 번→260ms 잔상, 탄성 폭발은 400ms 압축→420ms 확장 파동→320ms 여운입니다. 일부 단계의 짧은 감속과 연쇄 명중당 45ms·탄성 첫 명중 65ms 정지는 공통 실행 데이터로 조정합니다. 레이저 연타에는 정지가 없으며, 시간 배율을 바꿔도 타격 수·피해 예산을 늘리지 않습니다.

시전 중에만 무적이며 완료·단계 전환·로비·사망·초기화 시 정지·시간 배율·입력을 정리하고 제어를 돌려줍니다. 하단 중앙 세 슬롯에는 다음 후보, 콤보, 충전 링·남은 히트, 탄약 부족을 표시합니다. GameKit Audio·Camera·Renderer를 재사용합니다.

0.13.1 실제 Edge 대표 검증: 레이저 PASS 3.501초, 나머지 세 기술 PASS 5.443초, JS 오류 0. 중심 경로 앞·뒤 적은 각각 10×16.5 피해(공격력100), 광선 밖·고도 밖·사거리 밖은 0입니다. 0.55배 방출에서도 같은 10회·합계165를 확인했습니다. 전멸 후 지속, 장애물 차단, 취소 경계, 네 기술의 실제 준비·방출 화면과 READY·무적 해제도 확인했습니다. 해금·저장·충전·언어 UI의 기존 0.13.0 검증은 유지합니다.

## 스킬 프리뷰 (0.14.1)

기술 트리와 스킬 편성에서 구매·장착 버튼 옆의 **프리뷰**를 누르면 미해금 스킬도 즉시 자동 재생·반복합니다. 팝업에서 정지·재생·다시 보기·반복을 선택하고 닫기 또는 Escape로 돌아갑니다. 닫으면 기술 트리의 위치와 프리뷰 버튼 포커스가 유지됩니다.

`preview.js`는 고정 seed·적 배치·첫 tick의 준비된 스킬 발동과 팝업 수명만 소유합니다. 팝업은 같은 게임의 별도 인스턴스에서 실제 물리·Unit·UltimateRunner·렌더·오디오를 실행하며 저장은 차단합니다. 본게임은 정지하고 체력·탄약·시간·포인트·동행·저장을 보존합니다. 다시 보기는 새 인스턴스에서 같은 60 TPS·240 tick 장면을 실행하며 임의 seek나 물리 step 배속은 없습니다.

실제 Edge에서 네 기술을 각각 두 번 실행해 위치·HP·명중·피해 결과 일치를 확인했습니다. 레이저 30회/합계495, 포자 7회/168, 연쇄 3회/345, 탄성 6회/840의 고정 배치 결과입니다. 정지·복귀·저장 보존 및 연속 열기·닫기, 반복 후 오디오 voice 0, ko/en·390px 화면을 확인했고 추가 UX 검증 PASS 7.990초·JS 오류 0입니다. 결정론 확인 범위는 동일 브라우저·고정 초기 조건입니다.

## 인게임 소개 (0.14.5)

로비 **소개 보기 · 28초**에서 실제 게임 월드가 자동 재생됩니다. 0~4초 포위 돌파, 4~10초 연속 콤보, 10~18초 관통 레이저·연쇄 돌진·탄성 폭발, 18~24초 펫 협동, 24~28초 BOUNKO와 직접 플레이 안내입니다. `preview.js`의 고정 seed·대상·ms 시간표가 같은 게임의 공격·물리·스킬·펫·렌더·오디오를 실행합니다. 영상이나 별도 전투 렌더러는 없습니다.

공유 링크 **[소개 바로 보기](https://byh-playground.github.io/bloom-bounko/#/showcase)**는 게임 로딩 후 Host를 한 번만 엽니다. 기본 URL은 로비이며 내부 `?intro=1`은 격리된 시뮬레이션 전용입니다. 닫기·바로 시작 뒤에는 자동 재진입하지 않습니다. 기본 무음이며 소개 전용 소리 켜기·다시 보기·닫기·건너뛰기·바로 시작을 제공합니다. 격리된 iframe은 성장 저장을 읽거나 쓰지 않고 소개용 성장·펫 편성을 사용합니다. 종료 시 게임 루프·입력·오디오·Matter 월드를 정리하고 바로 시작은 부모의 정상 새 플레이를 실행합니다. 기존 스킬 프리뷰와 기술 조합 안내는 유지됩니다.

실제 Edge 155, 390×844에서 전체 28초(1,680 tick), 세 스킬 완료와 실제 피해 495/345/840, 최대 9콤보를 확인했습니다. 직접 URL 진입·닫기·다시 보기·소리 켜기·바로 시작·기본 URL 로비, 저장 불변·소개 저장 쓰기 0회·재귀 iframe 0·JS/요청 오류 0을 검증했습니다. [짧은 검증 기록](../docs/verification-intro-variety-2026-10-11.json), [연쇄 돌진](../docs/intro-chain-drive-mobile.png), [탄성 폭발](../docs/intro-elastic-blast-mobile.png)을 확인할 수 있습니다.

## 조합 조건 표시 (0.14.3)

기존 기술 계보와 `requires`에서 선행 기술 아이콘·`+` 조합·조건 진행도와 합류선을 생성합니다. 배운 조건의 입력선만 먼저 밝아지고, 모두 충족하면 합류점·체크 표시·결과 카드가 완료 상태로 바뀝니다. 잠긴 카드도 탭해 관련 선행 경로를 확인하고, 조건 칩으로 해당 기술에 이동할 수 있습니다. 포인트 사용은 별도 구매 버튼에서만 이루어지며 시연은 프리뷰 버튼으로 엽니다.

실제 Edge 155, 390px 한국어·영어 대표 흐름 PASS 5.131초: 0/2→1/2→2/2→구매, 입력선·합류점·체크, 조건 이동, 선택 시 차감 없음, 구매·저장, 프리뷰 자동 반복·닫기 후 포커스 복귀. 카드 내부 겹침·잘림 및 JS 오류 0. 기존 저장 ID·게임 규칙·프리뷰 엔진을 유지합니다.

### 연결선 정리 (0.14.6)

카드를 건너뛰는 선은 열 사이 빈 통로와 행 사이 여백을 사용하고, 독립 출구·통로·합류점 좌우 포트로 구분합니다. 같은 열의 직계 연결과 기존 카드 배치를 유지하며 `+` 출력은 아래로 내려갑니다. 남는 한 평면 교차는 작은 점프 표시로 합류점과 구분합니다. 트리 크기·기술 조건·구매·저장·프리뷰와 소개 연출을 유지합니다.

실제 Edge 전체 트리·390px ko/en 선택 화면 검증 PASS 3.932초: 카드 관통·선 중첩 0, 좌우 입력·아래 출력과 교차 점프 확인. 0/2→1/2→2/2→구매·프리뷰 대표 흐름 PASS 5.317초, JS 오류 0.

## 화면 주소 (0.15.0)

메뉴 열기·닫기와 항목 선택은 실제 주소 및 브라우저 뒤로/앞으로와 함께 움직입니다. 아래 주소를 [공개 사이트](https://byh-playground.github.io/bloom-bounko/) 뒤에 붙여 공유할 수 있으며, 새로고침하면 해당 화면을 엽니다.

| 화면 | 주소 |
| --- | --- |
| 메인 | `/bloom-bounko/` |
| 소개 | `#/showcase` |
| 위키 / 잔상 항목 | `#/wiki` / `#/wiki/shadow` |
| 도움말 / 2페이지 | `#/help/1` / `#/help/2` |
| 업그레이드 / 광채 개화 선택 | `#/tech` / `#/tech/laserBloom` |
| 스킬 편성 | `#/ultimates` |
| 펫·알 목록 | `#/pets` |
| 설정 | `#/settings` |

공개 화면은 `#` 경로를 사용하며, 소개 닫기·메인 복귀·게임 시작은 해시를 지웁니다. 문서의 `?`는 실행 변수·옵션이며, 해시 안의 `?` 뒤 값은 화면 경로와 분리해 보존합니다(예: `#/pets?sort=grade`, 필터 동작은 없음). 구매·합성·게임 시작은 버튼 액션으로만 수행됩니다. 기존 로비 메뉴 접근 제한을 유지하며, 전투 중 설정을 닫으면 같은 전투를 재개합니다. `?preview=...`와 `?intro=1`은 공개 메뉴와 분리된 내부 iframe 주소입니다.

실제 Edge 155에서 0.15.0 대표 탐색 PASS 4.594초·JS 오류 0: 소개 직접 진입→메인→F5·뒤로/앞으로·다시 열기, 기존 위키 이동, 화면 query와 문서 옵션 분리·보존, 저장 불변, 내부 소개·프리뷰 iframe 비재귀.

## 한국어·영어 표시

상단 언어 선택은 열린 패널과 전투 중에도 사용할 수 있습니다. `bounko-language-v1`의 유효한 ko/en 설정을 우선하며, 없으면 브라우저 언어의 ko-KR/en-US 같은 지역 코드를 읽고 미지원 언어는 영어로 표시합니다. 기술/종/슬롯/저장 ID는 번역하지 않습니다. 언어 전환은 진행도·HP·공격 탄·물리 상태·패널·선택/포커스·스크롤·안내 수명을 초기화하지 않습니다. 위키 목차·검색·동적 표, 기술/능력치, 발견/알/합성, 설정/접근성 문구도 같은 언어로 갱신합니다.

i18next의 fallback·interpolation·plural과 Intl 숫자/백분율 서식을 사용합니다. 숫자 count는 원래 숫자로 전달합니다. 자체 번역 엔진이나 GameKit 신규 모듈은 추가하지 않습니다. 작성된 정적 위키/도움말 마크업만 HTML 리소스로 표시하고, 동적 값은 textContent/속성 경로로 표시합니다.

민들레 주자와 이슬 치유사는 [Rally 원본](https://github.com/byh-playground/rally-frontier/blob/89ff07ffe87de2ff7aa293dc7117aad5992b5513/index.html)의 파란 몸체·밝은 강조색·선폭을 공유합니다. 몹과 펫은 같은 종 렌더를 사용하며, 펫 등급 테두리는 몸체에만 적용해 민들레 방사선과 이슬 하이라이트를 보존합니다.

기존 한국어·영어 대표 흐름은 실제 Edge에서 PASS 12.662초·오류 0, 이번 두 종 공통 렌더 비교는 PASS 1.545초·오류 0입니다. [짧은 검증 기록](../docs/verification-i18n-rally-2026-10-11.json)과 [원본·수정 전후 화면](../docs/rally-two-species-comparison.png)을 참조합니다.

## 영구 동행

- 실제 등록·생성 경로의 16종(일반 기존7종·신규5종, 소환2종, 보스2종)이 대상입니다. 첫 등장 4종은 유지하고 보충 후보에 기존3종과 새5종을 포함해 알을 획득할 수 있습니다. 보스 Unit도 generic `boss`와 별도로 실제 `speciesId`를 저장합니다.
- **피해로 확정된 적 사망마다 일반·소환 5%, 실제 보스 10%를 한 번 추첨**합니다. 같은 종의 알 1개를 지면 드롭으로 남기며, 회수 때 소유권을 지급합니다. 회수 시 재추첨하지 않습니다. 이전 보스 보장 지급은 유지하지 않습니다. 자폭 완료·소환 만료·정리·동행 사망은 추첨·처치 보상이 없습니다. 피격에서 시작된 상태 피해 처치는 적중 사망으로 처리합니다.
- 기본 동행 1칸, 슬롯 강화 4회로 최대 5칸입니다. 알과 펫은 같은 칸을 사용합니다. 장착 알은 회수 여부와 무관하게 모든 적중 처치(소환 포함)에 +1, 30처치에 같은 소유 ID·종·슬롯의 Common으로 부화합니다. 예비 알은 진행하지 않습니다.
- 기존 종 Common은 준비160ms → 물리 충돌 돌진 최대520ms → 회복350ms를 사용합니다. 새5종은 Common부터 자기 기본 돌진·근접·치유 행동을 사용합니다. 피해는 공격력 × 상대 접근 속도 / 1600이며 공통 방어·반올림·남은 HP 제한을 거칩니다. Uncommon부터 원래 종 능력이 열리고 새 능력을 억지로 추가하지 않습니다.
- 동행의 HP·피해는 등급마다 ×1.8입니다. 몸체 크기는 같은 종 적의 65/72/79/86/93/100%(Common→Mythic)이며, 스킬 범위·투사체 크기의 기존 ×1.05 성장 규칙은 유지합니다. 종의 원래 몸·질량·기본 능력을 공유합니다. 플레이어 기술·스탯·에너지를 복제하지 않습니다. 피격 보호 500ms, 사망 후 복귀 **3000ms**입니다. 복귀는 새 `unitId`와 초기화된 능력을 만들며 영구 `inventoryId`는 유지합니다.

동행 표시 정책은 `petConfig.presentation` 한곳에서 실제 등급 수로 선형 정규화합니다. `companionPresentation`의 scale은 공통 `speciesConfig`에 주입되어 Matter 반지름·수직 높이와 렌더·몸 그림자·기존 선택/피격 판정에 함께 적용됩니다. 기존 등급당 ×1.05 몸체 확대는 더하지 않습니다. 종의 같은 Presentation 그림을 사용하며, 공통 `drawSpecies`가 원래 불투명 도형의 합집합 실루엣에 2.5 월드 픽셀 등급색 테두리를 입힙니다. 몸 색과 등급색의 RGB 거리가 0.16 미만이면 0.8 픽셀 중립 대비선만 안쪽에 추가합니다. 바닥 등급 원은 제거하며 아군 소환수도 소유자의 scale/outline 정책을 이어받습니다. 그림 크기에만 적용되는 별도 축소나 적/펫 역할별 그림 복제는 없습니다.

보유 카드 탭은 첫 빈칸에 장착하고 장착 슬롯 탭은 해제합니다. 빈칸이 없으면 안내만 표시하며 자동으로 교체하지 않습니다. 기본 1칸부터 최대 5칸으로 해금하고, 빈칸·잠긴 칸을 카드 슬롯으로 구별합니다. 보유 목록은 실제 소유한 펫·알만 표시하며 같은 종·종류·등급의 보유 수, 등급색, 알의 색·무늬와 30처치 부화 진척을 재사용합니다. 잠금/합성/영구 ID·저장·Roster 경로는 유지합니다.

Common은 전종 충돌 돌진이고 이후 등급은 다음 데이터를 사용합니다. 기존 단일 행동 종은 같은 능력의 수치만 성장합니다. 원래 보스에 없는 버섯 회복은 포함하지 않습니다.

| 종 | Uncommon | Rare | Epic | Legendary | Mythic |
| --- | --- | --- | --- | --- | --- |
| 도약 사마귀 | 도약 | 거리·높이 성장 | 같은 도약 성장 | 같은 도약 성장 | 완성 도약 · 착지 피해 0 |
| 폭탄 공벌레 | 준비 자폭 | 범위·위력 성장 | 같은 자폭 성장 | 같은 자폭 성장 | 완성 자폭 |
| 가시 열매 | 4방향 가시 | 8방향 + 활성 피격 1회 반격 | 같은 가시·반격 성장 | 같은 가시·반격 성장 | 완성 가시·반격 |
| 로켓 봉오리 | 곡사 1발 | 2발 | 3발 | 4발 | 4발 · 150ms 간격 |
| 정찰 꽃 | 고유 준비 돌진·회복 | 같은 돌진·충격 성장 | 동일 | 동일 | 완성 고유 돌진 |
| 두꺼운 꽃 | 고유 준비 돌진·회복 | 같은 돌진·충격 성장 | 동일 | 동일 | 완성 고유 돌진 |
| 포자 꽃 | 거리 유지·옆걸음·직선탄 | 탄 크기·사거리 성장 | 동일 | 동일 | 완성 직선탄 |
| 꽃잎 새싹 | 고유 준비 돌진·회복 | 같은 돌진·충격 성장 | 동일 | 동일 | 완성 고유 돌진 |
| 포자 방울 | 고유 준비 돌진·회복 | 같은 돌진·충격 성장 | 동일 | 동일 | 완성 고유 돌진 |
| 꽃잎 포식자 | 돌진 | + 부채 9발 | + 원형 18발 | + 새싹 소환 | 기존 전체 · 탄막 2연사 |
| 탄성 버섯왕 | 돌진 | + 부채 7발 | + 원형 14발 | + 포자 소환 | 기존 전체 · 탄막 2연사 |

같은 종·등급 **5마리** 합성, 성공률 **64/32/16/8/4%**, 성공 5마리 소비·상위 1마리 생성, 실패 1~4마리 균등 소비는 유지합니다. 알·Mythic·명시적 잠금은 재료가 아니며 장착 자체는 보호하지 않습니다. 예비 펫 우선, 선택 등급만 연속 합성합니다. 같은 저장 키의 종 ID·소유 UID·등급·잠금·슬롯·부화 진행·발견을 보존합니다.

Unit은 몸·HP·높이·공통 피해/회복·사망을 소유하고 능력 믹스인은 각각의 준비/실행/회복 상태를 소유합니다. EnemyController/PetController는 목표·이동·공격 의도만 반환합니다. 공통 전투·성체 렌더에서 적/펫 역할로 분기하지 않으며, Presentation과 사망 정책을 주입합니다. 소환도 같은 Unit을 사용합니다. 보스 탄막 대기와 소환 제한은 **sourceUnitId/소환 소유 Unit별**이며 같은 종 보스 동행 여러 개가 서로 막지 않습니다. 투사체는 sourceUnitId/faction/payload를 보관하고 충돌·광역·투사체가 공통 hostility·피해 함수를 사용합니다. 아군 오사는 없습니다. 소환 만료는 능력 갱신 전에 처리하며 스테이지 정리는 보상 없이 탄막·소환을 정리합니다.

## 발견과 효과음

미발견 알은 정체불명의 알로 표시하되 종의 성체 Presentation에서 받은 색과 무늬를 단서로 보여줍니다. 정확한 30처치 진행도와 균열·흔들림만 먼저 드러나며 첫 부화에서 짧게 모습·이름·대표 능력을 공개합니다. 발견 기록은 보유·합성 재료 소모와 독립해 저장되고, 기존 저장의 실제 보유 펫도 발견으로 인정합니다. 일반·소환 5%와 보스 10%의 적중 사망 추첨을 사용합니다. 아직 얻지 않은 종 이름·전종 개수·미발견 빈 도감 칸을 UI·위키에 노출하지 않습니다. 합성 종·등급 선택은 현재 보유한 펫만 보여 주며 부족한 재료도 3/5처럼 표시합니다. 합성 성공률과 실패 소모·장착 재료 규칙은 유지합니다.

효과음은 펫 외에도 실제 공격·방어·성장 이벤트에 연결합니다. 충돌 강도별 타격, 수동/메아리 발사·돌진·도탄·연격 시작·충전·회피, 적 공격 준비·돌진·투사체, 보스 경고·준비·부채/원형/돌진/소환, 화염·전도·포자·실제 회복, 피격·처치·사망, 레벨·기술 투자·스테이지 시작/완료, 알·첫/반복 부화·합성 결과·펫 부활과 메뉴 조작을 구분합니다. 효과음은 실제 사건에서만 요청하며 배경 입자 프레임이나 장식 렌더에는 재생을 넣지 않습니다. 소리 합성과 재생 자원은 공통 GameKit 모듈이 소유하고 BOUNKO는 소리 정의와 이벤트 연결을 소유합니다.

로비와 설정에서 전체 음량·음소거를 바꾸고 설정에서 종류별 음량도 조절합니다. 같은 종류 최소 간격과 동시 수, 전체 최대 12음 및 우선순위로 군집 충돌을 제한합니다. master 70%·headroom 24%·compressor와 종류별 음량은 초기 추천값이며 주관적 타격감의 확정 수치가 아닙니다. 실제 포인터/키 입력 뒤 context를 열고 중단 뒤 다음 입력에서 재개합니다. 잠금·음소거 때의 사건은 버리며 나중에 몰아 재생하지 않습니다. 음량·음소거는 별도 로컬 키에 저장합니다. 단독 플레이는 직접 이벤트 재생 경로를 사용하며 두 번째 rollback 기록을 만들지 않습니다.

## 이동 구르기 강화

이동 구르기는 무료이며 공통 공격 탄과 별도입니다. 신규 이동 기술 8개는 각각 **1 강화**이고 자동 연격을 선행으로 요구하지 않습니다. 모든 단계는 기본값 대비 누적 퍼센트로 계산하며 현재 값에 연속 곱하지 않습니다.

| 가지 | 해금 효과 | 선행 |
| --- | --- | --- |
| 이동 충전 I / II | 기본 충전량 +50% / 누적 +100% (2→3→4회), 증가분 즉시 지급 | 없음 / I |
| 이동 회복 I / II | 기본 충전 시간 −20% / 누적 −40% (500→400→300ms) | 없음 / I |
| 이동 거리 I / II | 기본 이동 거리 +10% / 누적 +20%, 기존 추진력·감쇠 사용, 580ms 유지 | 없음 / I; 다른 기술의 선행 아님 |
| 탄환 회피 | 기본 투사체 회피 시간 +50% (100→150ms), 몸체 접촉 피해 유지 | 이동 회복 I |
| 명중 재충전 | 실제 피해를 준 공격 대시당 최초 명중 1회, 다음 이동 충전 진행도 +20% | 이동 충전 I |

명중 보너스는 현재 1회 충전 시간을 기준으로 하므로 기본 100ms, 회복 강화 후 80ms/60ms입니다. DoT·광역 반복 피해는 중복 발동하지 않습니다. 넘친 진행도는 다음 충전에 이어지고 가득 찬 충전에는 보너스를 저장하지 않습니다. 실제 이동 거리는 관성·마찰·장애물 충돌에 영향을 받습니다. 캐릭터 아래 표시 하나를 폭 42px로 유지하며 실제 남은 충전과 다음 칸의 회복을 2~4칸으로 보여줍니다.

기존 저장 키·형식·유효 투자는 유지합니다. 새 기술의 효과는 다시 불러올 때 적용되고 재시작은 강화된 최대 충전으로 시작합니다.

## 기술과 치명타

- 「자동 연격」은 잔상 메아리 다음에 **2 강화**로 해금합니다. 수동 잔상 타이밍50% 이상 실제 명중과 다음 잔상을 만들 탄 보유가 시작 조건이며 후속 도탄·처치 추적과 조합 기술은 같은 선행 경로를 유지합니다. 새 잔상마다 공통 탄1발을 쓰고 기존 잔상으로 돌진은 무료입니다.
- 「전도 표식」은 **2,400ms** 유지되고 다음 유효 돌진 명중 피해를 **25%** 높인 뒤 한 번 소비됩니다. 같은 명중 후 새 표식을 부여할 수 있으며 중첩되지 않습니다. 「연결 방전」은 가장 가까운 다른 적 1개에 같은 표식을 전파합니다. 도탄 구매 없이도 효과를 소비하고, 도탄 우선 선택은 추가 시너지로 남습니다. 추가 피해는 공통 방어·반올림·남은 HP 제한과 한 번의 명중·회복·처치 경로를 사용합니다.
- 기본 치명피해는 **200%**, 강화는 투자당 **+6%p**이므로 1회 206%, 2회 212%입니다. 치명확률 1회 투자 뒤 치명피해 구매가 열립니다. 강화 화면과 위키는 현재 실제 최종 배율을 표시합니다.

0.11.0에서 기존 기술 29개와 반복 스탯 8종을 감사해 기술을 28개로 통합했습니다. 0.11.1 이동 가지 추가 당시 기술은36개였고, 0.12.7은 충전 성장4개 추가와 삭제10개 정리 후30개입니다. 0.12.0은 기존 반복 스탯 8종에 동행 슬롯 투자 1종을 더합니다. 동행 슬롯만 4회 상한을 두며 기존 반복 스탯의 구매 규칙·관통 통합은 변경하지 않습니다.

## 스테이지 진행

보스는 **3·6·9…단계**의 일반 처치 목표 뒤에만 나옵니다. 나머지 단계는 목표 달성으로 바로 clear합니다. 목표는 기존 `7 + 4 × (단계 - 1)`이며 clear 뒤1,500ms 전환과 공격/연격/구르기 상태 초기화를 사용합니다. 현재HP와 공격 탄의 충전 진행은 단계 전환에 유지됩니다. 남은 적·탄막은 clear 즉시 정리하며 전환 중 자석 범위만 맵 전체로 넓힙니다. 실제 몸에 도착한 지면 보상만 지급하고, 시간 종료 시 미회수 드롭과 저장 목록을 비운 뒤 다음 단계로 넘어갑니다. 일반·소환·실제 보스의 기존 알 추첨 확률은 유지하며 회수 때 지급합니다. 적 외형·능력·개별 스탯·성장 경제·펫은 기존 단계 규칙을 사용합니다.

맵 구간은 **1~3 → 4~6 → 7~9…**입니다. `mapTier = floor((단계 - 1) / 3)`, `radius = min(1600, 550 × (1 + 0.22 × sqrt(mapTier)))`이며 첫 보스 뒤 4단계 반경은 550→671입니다. 같은 구간은 반경·테마·지형 seed를 유지합니다. 웨이브 배치는 단계별 seed를 사용합니다. 균사 동굴의 기존 4단계 첫 해금은 유지하고 4~6 테마를 보존해 **6단계 버섯왕**으로 연결합니다. 이후 신규 테마도 확장 구간 시작(1·4·7…)을 unlockStage로 등록합니다.

동시 적은 첫 맵에서 정확히 **4마리**입니다. 그 뒤 Config의 `initialPopulation=4`, `populationPerStage=1`, `maxEnemies=82`로 `round((4 + 단계 - 1) × 현재 플레이 면적 / 첫 플레이 면적)`을 계산합니다. 구간 경계의 랜덤 다각형 때문에 계산값이 줄지 않도록 이전 목표 +1을 하한으로 삼으며 최대 82를 적용합니다. 보충도 같은 동시 생존 목표를 따릅니다. 처치 목표와 동시 생존 수는 별도입니다.

매 단계 시작에 중앙 **STAGE 번호**를 1,100ms 표시하고 사라지게 합니다. 배너는 pointer-events:none이며 입력과 게임 틱을 막지 않습니다. 단계 번호·보스 예고는 하나의 배너를 사용하고 보스 예고가 우선하며, 이전 clear 중앙 문구는 제거했습니다. 기존 stageStart/stageClear 효과음을 사용합니다.

## 원본과 의존성

- 지정된 원본: `BLOOM_IMPULSE_0.10.2.html`, 279,094 bytes. 기존 Library 메타데이터는 버전 2, 2026-10-10 02:31:08.821802 UTC 갱신입니다. 직접 첨부를 통해 게시된 최초 등록 원본과 바이트 해시를 대조했습니다.
- 최초 원본 커밋: `7919b0c80e8dac8d6e16beced368010e7fcdbf16`.
- 원본 BUILD_ID: `20261010T102147+0900-shadow-contact-recoil`.
- 원본 SHA-256: `37e85266bd68a823fd0268785b5ecf554a7bb0f915b238fd80e9877d596ecd0a`.
- 현재 BUILD_ID: `20261011T061310Z-lancer-first-contact`.

| 의존성 | 실제 사용 경로 |
| --- | --- |
| i18next 26.4.3 (MIT) | [공식 native ESM](https://cdn.jsdelivr.net/npm/i18next@26.4.3/dist/esm/i18next.js), 실제 HTTP 200·SHA-256 `4fb2e0c4dfd13dda4f6cb292ae0f9c5260a13b28bab05ee723915351bdaf00a1` |
| Matter.js 0.20.0 | [jsDelivr npm 빌드](https://cdn.jsdelivr.net/npm/matter-js@0.20.0/build/matter.min.js) |
| Bloom GameKit audio | pinned dist commit `c819a0b48fb650ee8222f7d5ea90a63a2b9306d1`의 [audio.js](https://github.com/byh-playground/bloom-gamekit/blob/c819a0b48fb650ee8222f7d5ea90a63a2b9306d1/audio.js), SHA-256 `baf50e63457ccc7e66859ee9018049b0f53ef49e5b7c90b1395d2995bdcf6df1` |
| Bloom GameKit | 커밋 `d1e2c385033ad04a7a004cfbe9558948ef07a6d1`의 루트 [rendering.js](https://github.com/byh-playground/bloom-gamekit/blob/d1e2c385033ad04a7a004cfbe9558948ef07a6d1/rendering.js), [input.js](https://github.com/byh-playground/bloom-gamekit/blob/d1e2c385033ad04a7a004cfbe9558948ef07a6d1/input.js), [simloop.js](https://github.com/byh-playground/bloom-gamekit/blob/d1e2c385033ad04a7a004cfbe9558948ef07a6d1/simloop.js), [camera.js](https://github.com/byh-playground/bloom-gamekit/blob/d1e2c385033ad04a7a004cfbe9558948ef07a6d1/camera.js) |

GameKit은 위 고정 커밋의 루트 ESM을 jsDelivr에서 가져옵니다. 오디오는 부모가 검토·머지한 [GameKit PR #36](https://github.com/byh-playground/bloom-gamekit/pull/36)의 실제 main→dist 배포본에 별도로 고정하며 로컬 재생 엔진을 복제하지 않습니다. 초기 이관에서는 제목·대기 화면·접근성 이름·내장 위키를 BOUNKO로 정리하고, 실제 루트 import와 맞도록 의존성 설명을 수정했습니다. 0.10.2 이관 시 게임 실행 모듈은 BUILD_ID 외에 원본과 동일했습니다. 0.10.3은 기존 GameKit 입력 수집과 회피 실행 경로를 재사용하며, 밸런스·공격 메커니즘·저장 계약을 유지합니다. 0.10.4는 공통 `launch`에 발사 원인(`manual` / `echo`)을 명시해 메아리만 무료로 처리합니다. 발사 성공 뒤에만 비용과 발사 횟수를 기록하므로 실패한 발사에는 비용이 없고, 무료 메아리도 발사 횟수에 포함됩니다. `.gitattributes`로 HTML의 LF 줄바꿈을 고정했습니다.

## Pages 정적 배포

[Pages workflow](../.github/workflows/pages.yml)는 main 변경과 수동 실행에서 검증한 HTML을 정적 파일로 게시합니다. 한 job에서 checkout → Pages 설정 → 파일 준비 → artifact 업로드 → 배포를 수행합니다. 별도 게임 빌드나 테스트 매트릭스는 추가하지 않습니다. 별도의 읽기 전용 [런타임 회귀 workflow](../.github/workflows/runtime-diagnostics.yml)는 PR에서 단일 Chromium 사용자 흐름을 실행합니다. tick-58 발사 경계, 전역·루프 예외, 재시작, 모바일 수동 복사 대체를 확인하고 기준/후보 플레이 스크린샷을 올립니다. Pages 권한과 배포 단계는 없습니다.

배포 파일은 index.html과 게임 모듈, `vector-actors.js`, 시작용 SVG manifest/runtime helper, 원본 `assets/vector/**/*.svg`, 번역 파일, build.json, .nojekyll입니다. 컴파일된 캐릭터 번들이나 샘플은 배포하지 않습니다. HTML은 저장소의 바이트를 그대로 사용하며, [build.json](https://byh-playground.github.io/bloom-bounko/build.json)에 배포 커밋·UTC 빌드 시각·게임 버전·BUILD_ID·모든 게임/번역 파일 SHA-256·i18next 버전/ESM SHA-256·GameKit SDK/loader 버전·커밋·manifest 및 모듈 해시·SVG 원본별 SHA-256·개수·총 바이트·오디오 SDK 커밋/SHA-256을 자동으로 기록합니다. HTML의 BUILD_ID는 검증한 게임 원본을, build.json의 commit은 그 파일을 게시한 커밋을 식별합니다. 배포 상태는 저장소의 Actions에서 확인합니다.

GitHub Pages의 게시 소스는 Settings → Pages → Build and deployment → GitHub Actions입니다. 정적 파일 게시가 성공한 뒤에도 실제 공개 주소의 라이브러리 로딩과 부팅을 별도로 확인합니다.

## 개발 기준

[공통 개발 규칙](https://github.com/byh-playground/bloom-reference/blob/main/rules/development.html)과 [공통 프로젝트 관리 규칙](https://github.com/byh-playground/bloom-reference/blob/main/rules/project-management.html)을 참조합니다. 검증 정책의 원본은 [관리 규칙 §13](https://github.com/byh-playground/bloom-reference/blob/main/rules/project-management.html#verification)입니다. 후속 변경은 브랜치와 Draft PR에서 작업합니다.

## 실제 검증 범위

### 0.12.2 단계 주기 검증

실제 Edge 155.0.4283.45·Matter.js·고정 GameKit에서 단일 대표 1→6 진행 **PASS 35.210초·JS 오류 0**입니다. 첫 동시 적 4, 1·2단계 일반 clear와 보스 없음, 3단계 꽃잎 보스·실제 처치 clear, 3→4 반경 550→671/균사 동굴 첫 진입, 구간 내 동일 반경·테마·지형 seed/플레이 면적, **6단계 탄성 버섯왕**을 실제로 확인했습니다. 인구 목표는 4→5→6→10→11→13이며 동시 생존 목표를 넘지 않았습니다. 중앙 STAGE 1~6·pointer-events:none·표시 중 WASD/클릭·틱 진행, 기존 stageStart 6회/stageClear 5회도 확인했습니다.

진행 뒤 위키/README 문구·표 제목만 정리했으며 게임 규칙·CSS는 바꾸지 않았습니다. 부팅 후 남은 위키 절 번호 한 곳(24→26)만 고쳤고 script/style 블록의 바이트가 동일함을 확인했습니다. 정리된 HTML을 새 기본 저장 상태로 **PASS 9.479초·JS 오류 0** 부팅해 첫 적 4·중앙 번호와 1,100ms 이후 소멸을 확인했습니다. 실제 브라우저 실행 합은 **44.689초**, 각 실행은 180초 미만입니다. 7·9단계 보스/확장 경계, 면적이 줄어드는 경우의 인구 증가 하한, 최대 82는 소스에서 추출한 임시 수식 검사이며 해당 후반 구간의 실제 브라우저 증명이 아닙니다.

대표 진행은 부팅 전 고성장·Mythic 동행 5마리 fixture로 가속했습니다. 실행 중 HP·단계·틱·Config·RNG·소리 callback은 강제하지 않았고 기본 처치 목표/맵/전투를 수행했습니다. 초보자의 체감 난이도·완주 시간, 모든 시드/테마·후반 상한·모바일·장시간/CPU는 미검증입니다. 개별 적 외형·능력·스탯·성장 경제와 동행/오디오 모듈은 유지합니다. [단계 검증 근거](../docs/verification-stage-cadence-2026-10-10.json)에 실행별 해시·관측·fixture·한계를 남깁니다. Draft PR 후 merge·Pages 배포는 부모 검토 단계입니다.

### 0.12.1 발견·효과음 검증

실제 Edge 155.0.4283.45·Matter.js 0.20.0·고정 GameKit CDN에서 대표 발견/오디오 흐름 **PASS 20.556초**, 최종 충전 guard/보스 소환 경로 이어 검증 **PASS 15.432초**, 합계 **35.988초·JS 오류 0**입니다. 실제 CDN audio.js HTTP 200과 SHA-256 일치, 입력 전 context 잠금, WASD·클릭, 실제 처치에 의한 장착 알 3개의 같은 UID/슬롯 29→30 첫 부화와 틱을 막지 않는 연출, 미발견 정보 숨김, 보유 종/등급만 선택, 3/5 부족 표시, 자연 RNG 합성 실패 1회·4마리 소모 후 발견 기록 유지, 실제 master/category 조절·음소거 출력 0·새로고침 저장 복구를 확인했습니다. 전투 live peak **0.02478**, 실제 recipe/SDK를 사용한 일반·밀집 Offline peak **0.06285/0.06809**, 유한 파형·0보다 큰 RMS·최대 관측 7음(상한 12)을 기록했습니다. 자연 보스 경고/준비·돌진·부채·실제 소환 3개와 충전 완료 1회 유지도 실제 재생 기록으로 확인했습니다.

부팅 전 유효 성장/알 fixture를 사용했으며 실행 중 HP·틱·Config·RNG·소리 callback을 강제하지 않았습니다. 첫 실행 뒤 충전 guard/소환 연결만 변경했으므로 완료된 발견·설정·Offline 검사를 반복하지 않고 변경 경로만 이어 확인했습니다. 기존 저장 펫의 발견 추론, 알의 미발견 유지, 보유가 빈 경우의 독립 발견 저장, 첫/반복 부화 이벤트 형태는 별도 임시 모델 의미 검사로 구분합니다. 실제 스피커 소리·주관적 타격감·모바일·CPU와 모든 음향/등급 조합은 미검증입니다. 자동 연격·속성·레벨·보스 원형/처치/스테이지·펫 부활·합성 성공/혼합은 source hook 검토 및 변경 없는 기존/공통 검증에 한정하며 이번 브라우저에서 모두 재현했다는 뜻이 아닙니다. [최종 원본 해시·실행 기록·한계](../docs/verification-discovery-audio-2026-10-10.json)에 실행별 구분을 남깁니다. 후보는 draft PR로 전달하며 부모가 merge·Pages 배포를 검토합니다.

### 0.12.0 동행 검증

0.12.0은 실제 Edge 154.0.4258.62, 실제 Matter.js와 고정 GameKit으로 **PASS 48.630초, JS 오류 0**입니다. Common 펫은 14초에 물리 충돌 9회·피해 206·처치 1회, 상대 접근 속도 609.27에서 raw 24.75→실제 피해 25를 기록했습니다. 실제 UI의 동행 슬롯 4회 투자/최대 5칸, WASD·클릭, 보스 처치 알 1개, 같은 UID·슬롯 알 두 개의 29→30 부화, 예비 알 진행 0, 펫 처치·상위 패턴·실제 회복, 자연 RNG 합성 성공 8회·실패 9회, 잠금 보호·알 재료 제외·선택 등급 한정, 새로고침과 실제 플레이어 사망·재시작의 소유권 보존을 확인했습니다.

펫 사망 후 복귀만 이어 실제 Edge에서 **PASS 56.380초**로 확인했습니다. 실제 피격 사망 1회 뒤 정확히 3000ms 후 플레이어 근처 HP 150/150, 같은 UID·Common 등급·슬롯 1을 유지했습니다. 수정한 공통 부채/원형 각도·실제 피격량 제한·동행 메뉴 Esc 닫기도 이 실행에 포함합니다. 두 대표 실행의 합은 105.010초이며 각각 180초 미만입니다.

유효 성장·보유 fixture를 부팅 전에 준비했고 플레이 중 HP·Config·틱·RNG를 강제하지 않았습니다. 부화는 29/30 경계이며 새 알의 0→30 캠페인이나 보유 65개를 실제 보스 65회로 얻는 검사는 반복하지 않았습니다. 합성 성공/실패의 정확한 소모량·장착 재료 슬롯 해제·슬롯 축소와 복구는 별도 임시 모델 검사에서도 확인했습니다. [펫 검증 기록](../docs/verification-pets-2026-10-10.json)에 실제 실행과 임시 검사의 구분·해시·추가 부활 관측·한계를 남깁니다. 모바일·장시간 플레이·모든 등급 조합·CPU 성능은 미검증입니다. draft PR 후 머지·배포는 부모 검토 단계입니다.

### 0.11.1 이동 기술 검증

0.11.1 후보의 제한된 대표 흐름을 실제 Edge 154.0.4258.62, 실제 Matter.js 0.20.0·고정 GameKit으로 완료했습니다(JS 오류 0). 같은 조건의 실제 구르기 이동 거리 120.16→132.17→144.19(+10%/+20%), 즉시 충전 2→3→4회, 회복 500→400→300ms와 실제 300ms 재충전, 회피 시간 100→150ms, WASD·클릭·무료 이동·저장 복구·재시작을 확인했습니다. 실제 공격 명중은 현재 충전 진행도 40%→60%, 이후 화염 피해에도 보너스 1회 유지로 확인했습니다. 수동 발사 HP 비용과 무료 echo도 관측했습니다.

최초 저장 목록 순서 비교 오류(9.807초), 후속 입력 처리 대기 오류(10.445초)를 보존하고 **미완료 부분만 이어 검사**했습니다. 마지막 전투 검사는 PASS 8.747초, 실제 실행 합계 **28.999초**이며 처음부터 한 번에 통과한 전체 실행이라는 뜻은 아닙니다. 각 세션은 180초 미만이며 브라우저는 한 번에 하나만 사용하고 사용자 프로세스를 종료하지 않았습니다. 유효 성장 fixture는 부팅 전에 준비했고 플레이 중 상태·Config·틱을 강제하지 않았습니다.

[이동 기술 검증 기록](../docs/verification-movement-2026-10-10.json)에 관찰·오류·이어 검사한 범위가 있습니다. 300ms 기준 보너스 60ms, 충전 경계 넘김·동일 대시 중복 호출·가득 찬 충전은 임시 추출 함수 검사이며 모든 조합의 브라우저 증명은 아닙니다. 특정 회피 시간 안의 탄환/몸체 접촉은 기존 guard 리뷰만 했습니다. 모바일·보스 완주·모든 조합·장시간 플레이·CPU 성능 측정은 미검증입니다. 후보는 draft PR 단계로 준비하며 이번 별도 승인 전에는 머지·배포하지 않습니다.

### 0.11.0 테크트리 검증

0.11.0은 실제 Edge 154.0.4258.62와 실제 Matter.js·고정 GameKit으로 **PASS (19.507초)** 했습니다. 최소 echo+자동 연격만 구매한 빌드에서 동일 대상 자동 돌진과 에너지 1 소모, 무료 echo를 관측했습니다. 도탄·자동 연격을 구매하지 않은 번개 빌드에서 전파된 표식을 받은 다른 적의 다음 명중 피해 37→47(+10), 표식 소비 2회/명중 3회와 주변 전파를 확인했습니다. 치명피해 200→206→212%, 구매 선행과 위키 최종 값, WASD·클릭, 성장 저장 복구도 확인했습니다.

유효 저장 fixture(기존 99킬/최소 15킬/번개 99킬)를 앱 부팅 전에 준비한 뒤 실제 UI로 구매·입력했습니다. 플레이 중 상태·설정·물리 틱을 강제하지 않았습니다. 기존 저장은 처치 99와 echo·관성·전도/공격력 투자를 보존하고 무효 5포인트를 환불하는 것을 확인했습니다. [테크트리 감사·검증 기록](../docs/verification-techtree-2026-10-10.json)에 실제 관찰과 소비 경로를 기록했습니다. 치명타 RNG 발생 빈도·피해 분포, 모바일·보스 완주·모든 기술 조합·장시간 플레이는 미검증입니다.

### 0.10.4 무료 메아리 검증

0.10.4는 실제 Edge 154.0.4258.62와 고정된 실제 라이브러리로 수동 잔상 HP 100→90, 자동 연격 중 메아리 추가 HP·에너지 비용 0, 자동 돌진 에너지 3→2, 대표 WASD·클릭 이동과 성장 저장 복구를 **PASS (9.168초)** 했습니다. 일반 메아리는 앞선 실제 실행에서 재발사 전후 HP 100→100과 누적 발사 비용 30→30을 관측했고, 이후 제목·HUD 버전/수동 비용 문구·빌드 식별자 외에 게임 로직이 같음을 확인했습니다. 정상 입력·물리·RAF를 사용했고, 초기 성장 저장 35킬 fixture에서 기술을 UI로 구매했습니다. 플레이 중 HP·에너지·설정은 강제 변경하지 않았습니다.

관찰값·각 산출물 해시·최초 누적 기대값 오류, 후속 전투 사망과 게임오버 화면의 검사 도구 버튼 오류는 [메아리 검증 기록](../docs/verification-echo-2026-10-10.json)에 남겼습니다. 실패한 발사의 무비용은 기존 선행 guard를 코드 리뷰로 확인했고 브라우저의 벽 발사 실패는 직접 실행하지 않았습니다. 모바일·보스 완주·전체 기술 조합·장시간 플레이는 미검증입니다.

### 0.10.3 WASD 검증

0.10.3 변경은 실제 Edge 154.0.4258.62와 위 고정 라이브러리에서 **PASS (18.536초)** 했습니다. WASD 네 방향·W+D/A+S 대각선의 동일 속도·키 반복·실제 탭 포커스 이탈/복귀·메뉴/입력란·수정 키 조합·충전 소모/회복·기존 클릭·공격 취소·실제 충전 공격 명중·대기 복귀·기존 저장값 복구를 확인했습니다. 정상 입력·물리·RAF를 사용하며 모의 라이브러리나 게임 상태 강제 변경은 없습니다.

정확한 환경·관찰값·검증 도구의 초기 중단과 전투 기대 실패 기록·미검증 범위는 [WASD 검증 기록](../docs/verification-wasd-2026-10-10.json)에 있습니다. 추가 처치 목표는 앞선 두 실행에서 실패했습니다(2회/5회 타격 후 0처치, 플레이어 사망). 이번 PASS는 요청된 입력 동작과 실제 공격 명중까지이며, 처치·완주 성공을 포함하지 않습니다. 저장 복구는 새 처치 획득 없이 기존 값 0의 유지를 확인했습니다. 모바일 실기기·보스 클리어·전체 업그레이드·장시간 플레이는 미검증입니다.

### 0.10.2 이관 검증

2026-10-10, 독립 Microsoft Edge 154.0.4258.62 프로세스·임시 프로필, 1000×800 화면, 실제 NVIDIA ANGLE/D3D11 WebGL 1 경로에서 대표 E2E가 **PASS (8.928초)** 했습니다. 실제 Matter.js 0.20.0과 위 고정 GameKit 모듈을 로드했으며 모의 라이브러리·게임 상태 강제 변경을 사용하지 않았습니다.

- 부팅 → BOUNKO 위키 → 게임 시작 → 전장 탭 회피 이동 → 잔상 발사·접촉 반동 → 충전 돌진 → 전투 → 대기 복귀 → 새로고침 후 성장 저장 복구.
- 회피 1회, 잔상 발사 4회, 명중 3회, 처치 1회와 적의 실제 반동 이동을 관측했습니다. 처치 1은 새로고침 후에도 유지됐습니다.
- 게임 JavaScript 오류는 없었습니다. 선택적 `/favicon.ico` 요청의 404는 비치명적 리소스 경고로 기록했습니다.
- 모바일 기기, 보스 클리어, 기술 해금 전체, 장시간 플레이, 기존 다른 주소의 저장 전달은 미검증입니다. FPS·성능 개선이나 전체 무회귀를 주장하지 않습니다.

실제 체크포인트·의존성·실패 시도·제한은 [검증 기록](../docs/verification-2026-10-10.json)에 남겼습니다. 앞선 Chrome 탭의 1 FPS 제한 시도와 선택적 favicon을 치명적 오류로 분류했던 최초 실행도 기록에 포함됩니다.

## 네 적 · 수직 부피와 능력 믹스인 (0.12.3)

첫 웨이브 4마리와 초기 난이도 완화는 유지하며 기본 역할을 네 원본 적으로 대체했습니다. 기존 보스·소환체·펫·저장·음향 규칙은 유지합니다.

| 유닛 (IS-A Unit) | 선택 능력 (CAN-BE) | 소유 상태 |
| --- | --- | --- |
| Rogue / 그림자벼룩 | Leapable | leap.config, phase, leftMs, flight, count, landings |
| Pillbug / 폭낭 콩벌레 | SelfDestructible | selfDestruct.config, phase, leftMs, exploded |
| Thornfruit / 가시열매 | SpikeCounterable | spike.config, phase, leftMs, countered, pulses, counters |
| Rocket / 다연발 봉선화 | ArcFireable | arcFire.config, phase, leftMs, nextMs, fired, volleys, aim |

[enemies.js](../enemies.js)는 실제 클래스 조합과 스펙·원본 도형 렌더를 소유하고 [abilities.js](../abilities.js)는 다른 유닛/펫 호스트에도 사용할 수 있는 subclass factory 능력과 공통 좌표·궤적·충돌 함수를 제공합니다. 공개 문법은 최신 개발 규칙의 `mixin(BaseClass, ...Mixins)`와 `mixin(...Mixins)` 두 가지이며 함수 identity로 중복 적용을 막습니다. 클래스 정의 때 조합하고 생성 때 상태를 만들며 프레임마다 조합 객체를 만들지 않습니다. Host가 소유한 몸체·스탯·위치 데이터(HAS-A)를 능력 내부에 복제하지 않습니다. 이 릴리스는 실제 신규 펫 행동을 추가하지 않습니다.

재사용 Host 계약은 `Unit({id,type,body,config,adapter})`이며 body는 Matter 원형 몸체와 plugin, config는 hp/radius/height 및 해당 능력 namespace, adapter는 지형 검사·이동·추적·공격/표현 연결을 제공합니다. 능력은 자신의 namespace와 행동을 직접 소유하며 update/onHit/cancel의 의도적인 override는 super로 연결합니다. `groundArc/stepArc`는 순수 x/y 지면 + z 높이 궤적 데이터로 도약과 곡사에 같이 쓰입니다. 공통 루프에는 유닛 ID별 특수 상태 분기가 없습니다.

몸체는 발밑 `feetZ → feetZ + height` 부피입니다. 플레이어 32, 벼룩 30, 콩벌레·가시열매 38, 봉선화 42이며 기존 적·펫·일반 탄은 실제 반지름의 2배, 잔상은 14입니다. `body.plugin.volume`이 단일 권위 데이터입니다. `snapshotVolumes`는 틱 시작을 저장하고 `sweepVerticalContacts`는 solver 전에 원래 적분 끝점을 보존합니다. `contactWindow`가 XY 접촉과 수직 겹침의 시간 구간을 교차하므로 각각 다른 시점의 겹침을 합쳐 유령 타격을 만들지 않습니다. Matter 0.20.0의 Detector 결과를 Pairs/solver 전에 걸러 물리와 피해가 동일한 높이 규칙을 쓰며, 하강하면 지면에 닿기 전에도 접촉하고 기존 XY 겹침에서 재진입해도 collisionStart가 발생합니다. 수직 mover의 한 틱 통과는 beforeSolve에서 보완하고 기존 돌진의 swept 피해 보완도 같은 함수를 씁니다. Matter 원 몸체의 다각형 근사와 SAT 접점을 맞추는 보정은 Config `spatial.sweep.insetPx=1`이며 유효 XY/Z 접촉 구간을 넘지 않습니다. 정적 벽·장애물은 통과할 수 없는 지면 장벽으로 취급합니다.

벼룩은 320ms 예고·650ms 도약·높이90·2200ms 재사용 대기입니다. **별도 착지 피해/AOE는 없고** 기존 접촉 피해 경로만 씁니다. 콩벌레는 1000ms 예고 중 처치하면 자폭 취소, 살아서 완료할 때만 반경96 폭발합니다. 가시열매는 550ms 준비·450ms 활성·1500ms 회복이며 활성 시작에 8개 방사 가시, 활성 중 살아남은 직접 타격에 창당 한 번 반격합니다. 준비/회복에도 공격 가능하고 상시 반사하지 않습니다. 봉선화는 490ms 예고 뒤 150ms 간격의 4발, 높이88/96/100/92 곡사입니다. 목표는 발사 시 고정하며 비행 중 몸체 겹침으로 폭발하지 않고 950ms의 시뮬레이션 비행 뒤 고정 착탄에서 한 번 폭발합니다. 곡사탄은 일반 탄의 global-time 수명 검사에서 제외하며 비행 완료/경로 차단/단계 종료만으로 종료하므로 히트스톱·SHADOW 감속 중 조기 소멸하지 않습니다. 도약/곡사의 경로·목적지는 경계와 장애물을 검사합니다. 현재 x/y 그림자와 고정 목적지/착탄 표식은 별개이고 렌더는 y-z로 투영합니다.

외형의 실제 primitive와 비율은 [Rally 89ff07f](https://github.com/byh-playground/rally-frontier/blob/89ff07ffe87de2ff7aa293dc7117aad5992b5513/index.html)의 네 렌더에서 가져왔고 봉선화 petalRing/가시 crestTriangle geometry도 그대로 옮겼습니다. [Budmori 5a9cf03](https://github.com/byh-playground/budmori-io/blob/5a9cf03e3be85ab2e506fe441e05f9ccfdfb4cb8/src/game.js)의 x/y/z, 발사 고정→비행→단일 착탄, 현재 그림자/고정 경고 분리 계약을 참고했습니다. 공통 개발 규칙은 bloom-reference main 847b90c의 subclass factory·계층형 상태 규칙입니다. shellbug/guardshroom/mage는 포함하지 않았습니다.

대표 검증과 한계는 [검증 기록](../docs/verification-volume-enemies-2026-10-10.json)에 기록합니다. 구성된 물리 경계 harness는 실제 게임 자연 입력 E2E와 구별합니다.
실제 Edge 155.0.4283.45 최종 대표 게임 **PASS 14.040초**, 자폭 취소/가시 반격 **PASS 20.960초**, 최종 부팅/상속 중복 조합 **PASS 2.321초**, 실제 Matter 경계 harness **PASS 1.098초**입니다. 합계 48.818초·JS 오류 0. 게임에서는 높이 분리 통과, 지면 전 하강 접촉, 빈 착지/추가 피해 0, 4발/150ms 곡사, 네 적의 능력 실행, WASD·클릭·Space를 관찰했습니다. 구체적인 artifact 차이와 경계 보완 과정, 전체 매트릭스·모바일·장기 밸런스의 미검증 범위는 위 검증 기록에 구분했습니다.

[원본 도형 1×/3× 시안](../docs/volume-enemies-slate.png) · [실제 게임 크기 화면](../docs/volume-enemies-game.png)

추가 부모 검토의 상대 이동 경계는 두 몸체를 같은 접촉 시점에 두어 실제 Matter 접촉 1회를 확인했습니다. native SHADOW 감속 곡사는 **PASS 10.399초**, 감속 50프레임과 기존 global-time 만료 이후 생존 31프레임을 관찰하고 고정 목표 단일 착탄을 확인했습니다. 위 합계는 이 감속 검증도 포함합니다.

## 0.12.4 전종 동행 검증

실제 Edge 대표 실행 15.312초, 별도 실제 Matter 계약 1.502초, GameKit GPU 외형 비교 1.773초에 PASS했습니다. 실행 예외 0이며 최종 테스트 소스 해시가 현재 파일과 일치합니다. 기본 HP 100·시작 4종, 입력/수동 발사/메아리/에너지 함수·성장 계산·스테이지 주기 계산은 유지했습니다. 부모가 지적한 보스 첫 예고 NaN과 생성 직후 접촉 NaN, 실제 실행에서 찾은 전환 시 조기 부활·HP 회복을 수정했습니다.

[검증 기록](../docs/verification-all-species-2026-10-10.json), [공통 외형·알](../docs/all-species-shared-slate.png), [실제 전투](../docs/all-species-native-game.png), [알 목록](../docs/all-species-native-inventory.png), [부화](../docs/all-species-native-hatch.png). 구성된 계약 검증과 자연 전투를 구분하며, 전 조합·모바일·장기 밸런스 검증을 주장하지 않습니다. draft PR은 배포하지 않고 기존 main Pages 경로만 유지합니다.

### 0.12.6 동행 크기·카드 슬롯 검증

실제 Edge 155.0.4283.45에서 대표 카드 장착/해제/가득 참 안내, 알 부화 후 같은 ID·종·슬롯과 새로고침 유지, WASD·클릭·수동 잔상 및 펫 충돌을 **PASS 6.543초**, 별도 실제 GPU 비교를 **PASS 2.619초**에 확인했습니다. 실행 오류는 0건입니다. 모바일 터치에서 기본 1칸·잠긴 4칸, 장착/가득 참/해제와 가로 넘침 없음(패널 372px), 카드 터치 높이 140px도 확인했습니다. Common/Epic/Mythic의 같은 종 적 대비 65/86/100% 및 6등급 정규화 수치를 확인했습니다.

별도 실제 Matter/원본 factory·drawUnit 검사에서 Common 사마귀 반지름 13·높이 19.5·몸 그림자 13, 35px 분리 시 접촉 없음/30px 시 실제 접촉, Legendary 소환 새싹 반지름 13.02·높이 26.04·소유자 등급색을 확인했습니다. 반지름·높이를 제외한 대표 9개 종/등급 Config가 기존과 동일하고, 공통 능력·컨트롤러·오디오 모듈 및 11개 입력·비용·스테이지 함수 본문이 그대로입니다. 전체 종×등급 게임 매트릭스, 실제 소환 시퀀스, 모바일 전투·장기 밸런스·최대 인구 성능은 미검증입니다. 실루엣 재생은 그리기 도형 수를 늘리므로 최대 인구 성능은 별도 한계로 기록했습니다.

[수치·검증 근거](../docs/verification-companion-ux-2026-10-10.json) · [같은 종 크기·등급 외곽선](../docs/companion-size-outline-slate.png) · [데스크톱 카드](../docs/companion-cards-desktop.png) · [모바일 카드](../docs/companion-cards-mobile.png) · [실제 전투](../docs/companion-size-native-game.png)

PR 검토 후 발견 위키를 열 때 저장된 발견종 표를 갱신하도록 복원했습니다. 새 부화 없이 로비에서 열기·새로고침 후 2종 표시와 외곽선 없는 동일 팔레트 Presentation의 직접 그리기 경로를 실제 Edge에서 **PASS 8.861초**로 확인했습니다. 외곽선이 없는 기본 팔레트는 원래 renderer를 직접 사용하여 command/args 재생 목록을 만들지 않습니다. 수정 후 최종 대표 검증 합계는 **18.023초**입니다.

## 0.12.6 명시적 공격·기본 병종

평상 접촉은 피해0입니다. 플레이어·동행 돌진은 `collisionDamage`를 공유하고 모든 명시적 피해는 `receiveHit`로 방어·보호시간·유효HP·흡혈을 계산합니다. 흡혈 `lifeSteal`은 기본0%, 투자당2%p, 최대15회·30%입니다. 과잉 피해는 제외하고 실제 공격자를 회복하며 이미 소멸한 투사체 소유자는 회복하지 않습니다. 기존 화상·범위의 자동100% 회복은 제거했습니다. 시작 최대HP200, 기존 HP성장 +6%/투자와 재생은 유지하고 단계 전환 회복은 없습니다. 0.12.6 당시 수동 잔상은 HP10%였으며, 0.12.7부터 아래의 별도 탄 규칙을 사용합니다. 메아리 무료·0.12.7부터 아래의 단일 공격 탄 규칙을 사용합니다.

| 종 | 공통 능력/기본값 |
| --- | --- |
| brute 햇살 해바라기 | Sunbeamable, 530ms준비/1600ms발사/1480ms회복, 250ms펄스, 사거리420. 기본DPS33.6735로 기존34피해/2430ms 평균DPS13.9918을 새6펄스 주기에 환산. 동일표적 실제발사1.5초×1.5(Rare),3초×2.25(Epic), 표적사망/거리/차폐이탈 초기화 |
| lancer 왕사슴 돌격대 | Lungeable, HP150,속도95,250ms준비/390속도·280ms돌진/740ms회복. 성공명중만900넉백 |
| dandelion 민들레 주자 | Meleeable, HP65,속도150,14피해,사거리34,150/80/270ms 준비·공격·회복 |
| swordsman 칼잎 전사 | Meleeable, HP145,방어12,속도80,26피해,사거리54,300/170/530ms 칼잎휘두르기 |
| pikeman 가시창풀 | Meleeable, HP95,속도80,22피해,사거리105,250/100/400ms 단일찌르기, 성공100넉백. 발사체·관통광역·몸체돌진 없음 |
| medic 이슬치유사 | Healable + Regenerative, HP100,속도70,공격없음. 범위150,250ms준비/750ms회복, 최대9치유. 실제회복량/3만 자기HP지불·최소HP1. 자신제외 살아있는 부상아군 선택/유지/접근, 자기최대HP5%/초dt재생 |

새5종은 공통 등록부의 적·동행·알·발견·등급·외형을 사용합니다. 총16종, 일반 보충12종 중 medic 상대가중치0.25(다른 종1; 현재2.22%). 첫4종과 일반 알5%·보스10%는 유지합니다. 치료는 과회복 비용·피격·반격·흡혈·부활을 만들지 않으며 다른 부상아군이 없거나 비용이 부족하면 대기/동행합니다. 치유량×1.8·범위×1.05/등급, 신규 근접/왕사슴/치유는 Common부터 사용하고 기존 해바라기 Common돌진→Uncommon광선을 유지합니다.

참조: [Rally 고정 원본 89ff07f](https://github.com/byh-playground/rally-frontier/blob/89ff07ffe87de2ff7aa293dc7117aad5992b5513/index.html) 태양덩굴 광선(L19559), 기본 병종(L13694), 병종 외형(L26703), 공통 씨앗 몸체(L31350 부근). RTS의85DPS·경제·마나·추가 특수능력은 가져오지 않았습니다. 외형은 공통씨앗·사슴벌레와기수·칼잎·창줄기와측면잎·이슬방울 도형을 한 Presentation으로 적/동행이 사용합니다.

대표 검증: [상세 증거](../docs/verification-explicit-combat-2026-10-10.json), [실제 GPU 공통 외형](../docs/combat-species-slate.png), [실제 광선](../docs/combat-sunbeam-native.png), [스테이지 HP](../docs/combat-stage-hp.png). 입력·비용·자연 단계전환·새 동행/치유와 공통 능력 계약을 한정 검증했습니다. 실제 흡혈 UI 구매와 실제 대표명중77피해→2%·1.54회복(HP387.90→389.44)을 확인했습니다. 앞선두미명중은 이력으로 보존하며 해당 미검증 한계는 해소했습니다. 과잉피해/실제공격자/사망한발사자의 흡혈도 공통 수신 계약을 통과했습니다. 전체 병종×등급/장기밸런스/최대 개체 성능은 미검증입니다. 공개0.12.5는 [배포·실제 Edge Start/카드 증거](../docs/verification-public-0.12.5.json)로 확인했습니다.

검토 수정: 모든 명시적 공격의 동일 틱 피해·흡혈 수신이 끝난 뒤 하나의 플레이어 사망 경계에서 HP0을 DEAD/ENDED로 확정합니다. 기존 범위·탄환·몸접촉의 개별 사망 호출을 제거하고 사망 가드로 효과1회를 보장합니다. 별도 구성한 실제 전체 런타임 fixture에서 기존 가시창의 HP−21/PLAYING 누락을 재현했고 수정 후 가시창·광선의 사망 전이·종료틱정지·반복호출/정리 가드가 통과했습니다(9.547초). 이 fixture는 테스트 초기HP1·단일적배치를 사용하며 자연플레이 검증과 구분합니다. [실제흡혈명중](../docs/combat-lifesteal-hit.png), [원거리사망fixture](../docs/combat-ranged-death.png).

## 통합 공격 탄과 공전 표시 (0.12.7 이력)

**새 잔상을 만들 때 탄 1개, 이미 만들어진 잔상으로 돌진은 무료**입니다. 수동·명중 후 메아리·자동 연격 모두 같은 성공 생성 시점에서 소모하며 HP 비용은 없습니다. 0.12.7 당시 기본 2발·1,000ms/발 순차 장전이며 0.12.8부터 아래의 1,500ms 규칙을 사용합니다. 공격·비행·RECOVER·히트스톱 중에도 실제 시뮬레이션 틱의 ms로 충전합니다. 실패한 발사·0발 입력·기존 잔상 돌진은 차감하지 않습니다. 로비에서 전투와 함께 멈추고 새 판에서 가득 채웁니다.

메아리는 명중 뒤 다음 잔상을 자동 생성합니다. 자동 연격은 기존 해금(메아리 후2점)과 수동 타이밍50% 이상 실제 명중 조건을 유지하고 다음 탄이 있으면 후속 잔상과 돌진을 연결합니다. 마지막 탄으로 만든 잔상도 돌진할 수 있습니다. 탄 부족·대상 소멸·빗나감·직접 조작으로 끝난 연격은 장전만으로 재시작하지 않습니다. 이동 에너지 상태·게이지와 저장/회수/절약9개 기술은 제거했습니다. 자연 장전 외 공격 탄 환급·이동 충전은 없으며 도탄·처치 후 추적·속성·회피 명중 충전 등 독립 특성은 유지합니다.

| 기술 (각1점) | 기본 대비 효과 | 선행 |
|---|---|---|
| 잔상 비축 I / II | +50% / +100% → 3 / 4발, 증가 탄 즉시 지급 | 없음 / 같은 I |
| 빠른 장전 I / II | −20% / −40% → 800 / 600ms/발, 진행 비율 보존 | 없음 / 같은 I |

빠른 재기동의 −25% 배율은 제거하고 탄성 반동은 관성 증폭을 직접 요구합니다. 저장의 현재 Definition 필터로 삭제된10개 노드의 포인트만 한 번 정리·환급하며 처치·유효 후속 기술을 유지합니다. 기본 빗나감 종료는 최소150ms·고속400ms, 살아 있는 목표 접근 중 비행 유지, 명중 RECOVER100ms/거리/최대300ms를 유지합니다. 다음 발사는450ms 예약 가능하며 구르기로 취소할 수 있습니다. 첫 빗나감 때 작은 비차단 안내와 짧은 자세 회복 표시를 보여줍니다.

공격 탄은 기존 잔상과 같은 청록 작은 조각으로 가까운 일정 궤도를 공전합니다. 다음 한 발만 중심에서 궤도로 이동하며 자라나고 완료 후 궤도에 남습니다. 아래 막대는 별도 회피 충전, 생물 외형의 동료는 대기 거리64로 더 바깥에 있으며 추적·공격 범위는 유지합니다. 탄에 물리 몸체·접촉 공격은 없고 회전 버스트·일제사격·추가160ms 충전 간격은 없습니다. 상시 관성·포자 회전 장식은 실제 발동 VFX로 대체했습니다.

플레이어 소유 `ChargePool`은 HAS-A 상태이며 `shadow.ammo`가 충전 Config, `visual.ammoOrbit/missRecovery`가 표시 Config를 소유합니다. 공통 launch·기존 공유 입력 경로를 사용하고 렌더는 상태만 읽습니다. 공전 위치 보간과 성장 표현은 [Ball Fight Simulator 원본](https://github.com/byh020907/ball-fight-simulator/blob/main/src/abilities/orbitAbility.js)의 `getShardRenderStates`를 참고했고 바운코의 잔상 외형·발사 효과를 사용합니다. 위의 과거 버전 검증에 나오는 HP 비용·무료 메아리·이동 에너지는 당시 규칙입니다.

최초 구현(033b638)의 대표 검증은 실제 Edge155.0.4283.45와 실제 Matter.js·고정 GameKit에서 **PASS7.442초, 실행 오류0**입니다. 자연 입력은 WASD·클릭과 수동2회/연격생성1회에 총3탄 소모, 0발 자동 돌진1회를 관측했습니다. 별도 전체 런타임 fixture는 세 발사 원인의 공통 소모, 실패·0발·예약 우선·연격 종료/장전 후 비재시작·0발 명중 후 회복 중 장전에도 후속 생성 없음, 1초 순차 충전, 3/4발 즉시 지급과 25% 장전 비율 유지, 빗나감150/400ms와 비차단 피드백을 확인했습니다. 실제 UI에서 장전 중4개 기술 구매·증가 탄 지급·진행률 보존·재시작/새로고침, 삭제10점의1회 환급과 유효 기술 보존도 확인했습니다. 실제 GPU 모바일390px에서 공전 위치 변화·다음 조각 중심 성장·동료64px/추적460px 유지·가로 넘침0을 확인했습니다. fixture는 상태·위치를 구성한 테스트 HTML이며 자연 입력과 구분합니다. 전체 병종×등급·장기 밸런스·최대 개체 성능은 미검증입니다. [검증 기록](../docs/verification-unified-shadow-ammo-2026-10-11.json), [공전 모바일](../docs/unified-orbit-mobile.png), [통합 기술](../docs/unified-tech.png).

검토 수정: 모든 공격 상태 전환에서 빗나감 회복 표시를 해제하고 준비 상태 진입의 비행·돌진·기한 정리를 공유합니다. 구르기·단계 시작/완료·보스 시작·리셋·사망 뒤 회복 표시가 남지 않으며, 자연 회복의 예약 실행은 `beginReady`에서만 유지합니다. 위키의 고정 틱 순서와 도탄 비용 설명도 새 잔상 생성당1탄 규칙으로 정리했습니다. 실제 Edge에서 기존033b638의 WASD 취소 후 READY/회복 잔류를 재현하고 수정 후 READY/TAP·탄 안내·회복 스타일 해제를 **PASS2.573초, 오류0**으로 비교 확인했습니다. 별도 구성한 전체 런타임 fixture로 각 강제 전환과 예약 취소를 확인했고, 공격·회복 Config는 기존 커밋과 동일합니다. 테스트는 빈 전장·잔상 위치·속도를 준비한 뒤 실제 키 입력과 고정 루프를 사용했으며 자연 전투나 장기 밸런스 검증을 추가로 주장하지 않습니다. [검토 수정 기록](../docs/verification-recovery-cancel-2026-10-11.json), [취소 후 TAP](../docs/recovery-cancel-ready.png).

## 공전 탄 정렬·발사와 반동 (0.12.8 후보)

준비 탄 중 발사 방향까지 가장 짧은 각도 호의 슬롯을 골라 기본80ms 정렬한 뒤 같은 궤도 위치에서 실제 잔상으로 생성합니다. 각도는 ±π 경계에서 짧은 방향으로 감고 살아 있는 선택 표적 방향을 정렬 중 갱신합니다. 준비/정렬의3.8px 조각이 생성 첫 프레임에도 같은 크기·위치이며80ms 동안 기존7px 잔상으로 자랍니다. 나머지 탄과 다음 장전 탄은 고정 슬롯을 유지합니다. 소비 슬롯은 본래 공전 위상에서 순차 재충전되며 용량 증가도 기존 탄 위치·장전 진행률을 유지합니다.

수동·메아리·연격은 같은 ALIGN→SHADOW 생성 경로에서 탄1개를 한 번 차감합니다. 정렬 중 재입력은 기존 잔상 돌진 예약이며 새 탄을 중복 생성하지 않습니다. 구르기·사망·단계/보스 전환·리셋·대기·표적 소멸은 정렬을 취소해 소모/뒤늦은 발사를 남기지 않습니다. 발사 좌표·방향·접촉은 정렬 완료 후 현재 몸체/표적 기준으로 확정하며 궤도 시작점에 겹치거나 몸체와 시작점 사이인 근거리 적도 생성 시 처리합니다. 기존 잔상 돌진은0탄에서도 무료입니다.

기본2탄·1,500ms/발 순차 장전, 비축3/4탄, 빠른 장전1,200/900ms입니다. 장전은 공격·정렬·돌진·회복·히트스톱의 실제 틱 시간으로 진행하고 실패/취소는 소모하지 않습니다. 회피 충전과 펫 거리64, 비행 속도/가속도와 명중·기본 회복 시간은 유지합니다. `shadow.orbit`가 정렬80ms·물리 시작 반경34와 공전 각도를 소유하고, `visual.ammoOrbit`는 조각 크기/성장만 소유합니다.

성공 이벤트에서 발사 방향 반대의45px/s Impulse를 한 번 주고18/s로 감쇠해 최대120ms 뒤 남은 성분을 종료합니다. 전진 속도와 별도로 반동 성분을 추적하고 Matter 공기 저항을 함께 반영합니다. 후속 돌진/구르기 전에 남은 성분을 정리하며, 고체 충돌이나 속도 전체 교체 뒤에는 이전 반동을 복원하지 않습니다. 몸의 최대10% 눌림/복원과 뒤쪽4개·90ms 분출,24px·90ms 꼬리, 기존 launch/echo 오디오는 같은 이벤트에 연결합니다. 렌더는 물리·소모·입자·소리를 다시 실행하지 않습니다.

고정 GameKit `CameraViewport.setShake`·follow·렌더/입력 변환을 재사용해 SDK 수정이나 새 모듈 없이 공통 `shakeCamera`를 사용합니다. 발사1.8 CSS px/85ms, 상대 접근속도950px/s 이상의 실제 대시 명중4px/150ms이며5px 상한과 가장 강한 남은 이벤트 우선 정책으로 연속/동시 이벤트를 제한합니다. 카메라 오프셋은 시뮬 위치/반동과 별개이고 HUD는 고정되며 클릭 역변환은 실제 표시 카메라와 일치합니다.

최초 구현(c7b3011)의 실제 Edge155.0.4283.45·NVIDIA GTX1660Ti ANGLE/D3D11 WebGL1·Matter0.20.0·고정 GameKit 검증은 **PASS4.361초, 실행 오류0**입니다. 자연 Start/WASD/클릭/Space로 정렬 전 무소모·실제 발사1탄·1.5초 장전을 확인했습니다. 별도 전체 런타임 fixture의 연속 렌더는0/33.333/83.333/116.667ms 위치·외형을 비교하고 반동−45→−24.234px/s/33.333ms와120ms 내0을 관측했습니다. 비영(0.3501px) 쉐이크의 renderer/SDK 입력 역변환, HUD 고정, 렌더12회 후 소모/반동/입자/소리 이벤트 불변을 확인했습니다. 수동·메아리·실제 충돌 후 연격의 공통 생성,400ms에0탄 자동 돌진,1,500/3,000ms 순차 충전, 강화1200/900ms·진행률/기존 슬롯 위치, 근거리/벽/각도 래핑과 취소 경계를 확인했습니다. 첫 대상 소멸 fixture의 HP 필드만 변경한 준비 오류는 실제 소멸 경로로 고쳤으며 기록에 남겼습니다. fixture는 상태·위치를 구성한 테스트HTML이고 자연 전투와 구분합니다. 모바일 기기·전체 병종/등급·장기 밸런스/최대 부하 검증은 반복하지 않았습니다. [검증 기록](../docs/verification-orbit-launch-2026-10-11.json), [정렬](../docs/orbit-launch-align.png), [실제 생성](../docs/orbit-launch-spawn.png), [비행·반동](../docs/orbit-launch-flight.png).

전진 반동 검토 수정: 전진100px/s에서 실제 ALIGN→SHADOW 발사 후 반동 없는 기준보다42.199px/s 느리게 남고, 두 번째 발사 뒤80.215px/s로 누적되던 c7b3011 결함을 재현했습니다. 반동의 남은 속도 성분을 별도로 감쇠하고 실제 Matter 공기 저항을 반영해, 수정 후120ms 종료 뒤 기준과의 차이가 두 발 모두1e−7px/s 허용오차 안에 들었습니다. 실제 고체 벽의 solver 접촉 때 추적을 해제해 반사 뒤 복원 힘이 없으며, 다음 돌진·구르기·단계 시작·속도 전체 교체도 반동 없는 기준과 일치합니다. 실제 Edge의 제한된 비교 fixture와 자연 Start/D/클릭/Space를 **PASS2.993초, 실행 오류0**으로 확인했습니다. fixture의 초기 속도·빈 전장·벽 배치는 구성된 조건이며 실제 전체 런타임/물리를 실행했습니다. 최초 공전/카메라 전체 검증과 모바일·장기 밸런스는 반복하지 않았습니다. [전진 반동 검증 기록](../docs/verification-moving-recoil-2026-10-11.json).

## 지면 드롭·자석과 장착 알 추종 (0.12.9 도입, 0.12.10 클리어 정책)

피해로 확정된 비소환 적 처치의 기존 레벨 성장1회와 사망 때 추첨한 종별 알을 실제 사망 위치에 떨어뜨립니다. 처치 수·스테이지 목표·장착 알 부화 진척은 즉시 기록하고, 성장/새 알 소유권은 몸에 회수할 때만 지급합니다. 일반·소환5%/실제 보스10%와 기존 종별 알 색·무늬, 미발견 이름 보호를 유지합니다. 드롭 생성 때의 보상은 회수 때 재추첨하지 않습니다. 저장의 기존 `kills`는 회수한 성장, `defeats`는 실제 비소환 처치이며 기존 저장은 둘이 같은 누적 값에서 이어집니다. 새 돈/자원/성장 시스템은 없습니다.

기본 흡인 반경은 **현재 지름×2.5**(기본 지름32px→80px)입니다. 기존 반복 스탯의 `magnetRange`는 투자당 **기본 대비+10%**로80→88→96px입니다. 드롭은 짧게 튀어 지면에 놓인 뒤 범위 안에서 방향을 틀고 가속하며, 공유 XYZ의 실제 도착 접촉에서 한 번만 회수합니다. 펫/공전 탄과 다른 지면 그림자·황금 성장 조각/종별 알, 짧은 끌림 꼬리와 묶인 +N 성장/알+N·효과음으로 인지시킵니다. 기존 GameKit Renderer2D·AudioPlayer와 제한된 입자/링/숫자 표시를 사용합니다.

플레이어가 소유한 `RewardDrops`는 최대128개 객체를 재사용하며, 근접 동종/포화 시 호환 보상을 수량으로 합쳐 보상 손실 없이 표현 수를 제한합니다. 고정 틱에서 드롭당 플레이어 거리·접촉만 확인하고 전체 적×드롭 검색은 없습니다. 상태는 POP→IDLE→PULL→회수이며 렌더는 상태만 읽습니다. 회수 배치의 미회수 제거·성장·인벤토리를 같은 저장 스냅샷에 담습니다.

일반·보스 클리어 후 **1.5초** 동안 기존 자석의 유효 범위만 맵 전체로 넓힙니다. 이동·가속·XYZ 도착·소유권 지급은 평소와 같은 `RewardDrops.update` 경로이며 실제 도착분만 지급합니다. 시간 종료 시 남은 드롭을 객체 풀에 반환하고 `pendingDrops.pending`을 비워 저장한 뒤 다음 단계로 넘어갑니다. 멀거나 도착하지 못한 보상은 자동 지급하거나 다음 단계로 넘기지 않으며 새로고침으로 되살아나지 않습니다. 새 단계에서는 현재 지름×2.5와 투자당 기본 대비+10%의 평소 범위를 사용합니다. 클리어 이외의 사망·대기·재시작·새로고침 미회수 저장은 유지하며, 새 판 시작에서만 안전한 지면에 다시 놓습니다.

장착 알은 기존 공통 동행 대기 위치를 재사용해 1.8Hz 임계 감쇠 스프링으로 추종하며 이동 방향 뒤로20px 목표를 기울입니다. 급회전에도 기존 속도가 이어져 곡선으로 따라붙고, 정지 때7±2.5px 높이·0.8Hz로 가볍게 부유합니다. 시뮬레이션 시간 기준이며 렌더 FPS에 의존하지 않습니다. 단계/재시작·220px 이상의 큰 순간이동에서 위치·속도를 초기화합니다. 안쪽 탄의 정밀 공전과 지면 드롭은 별개이며 부화 진척·슬롯/ID·전투 펫 AI는 유지합니다.

0.12.9 당시 검증: 실제 Edge155.0.4283.45·NVIDIA GTX1660Ti ANGLE/D3D11 WebGL1·Matter0.20.0·고정 GameKit에서 **PASS5.623초, 실행 오류0**입니다. 아래의 단계 간 보존 관측은 당시 정책이며 0.12.10의 클리어 종료 삭제로 대체됩니다. 새 브라우저의 자연 Start/WASD/Space를 확인했으며, 별도 구성한 전체 런타임 fixture는 실제 공통 피해/사망→POP→지면/80px 밖 보류→범위 진입 가속→XYZ 도착 성장101·알3개/1회 저장, 펫 처치, 기존 장착 알28→29진척, 일반5%/보스10% 경계·1회 추첨, 사망/재시작/새로고침 미회수·인벤토리 보존을 확인했습니다. 실제 UI 자석 투자/저장80→88px와 현재 몸체 지름×1.5의132px, 마지막 일반/보스 처치의2→3·3→4 맵 전환 보존,400보상의128객체 수량 보존을 확인했습니다. 실제 D→W 이동/급회전·정지/부유·순간이동·재시작의 장착 알 추종을 관측했고 렌더12회가 추종/진척을 갱신하지 않았습니다. 오디오는 실제 running 상태에서 egg1회와 최대3voice를 관측했으며 소리의 주관적 평가는 하지 않았습니다. 초기 관측은 회수 숫자가700ms 뒤 사라진 다음 검사해 실패했고 회수 프레임 관측으로 바로잡아 기록에 남겼습니다. 자연 처치 전투 전체·모바일·16종 매트릭스·장기 밸런스·최대 부하 FPS는 주장하지 않습니다.

[검증 기록](../docs/verification-drops-2026-10-11.json) · [지면 알](../docs/drops-ground.png) · [끌림](../docs/drops-pulling.png) · [회수](../docs/drops-collected.png) · [성장 드롭](../docs/drops-growth-ground.png) · [급회전 추종](../docs/drops-egg-turn.png) · [정지 부유](../docs/drops-egg-stopped.png).

0.12.10 대표 검증: 실제 Edge155.0.4283.45·NVIDIA GTX1660Ti ANGLE/D3D11 WebGL1·Matter0.20.0·고정 GameKit에서 **PASS5.099초, 실행·요청 오류0**입니다. 실제 공통 피해/사망으로 일반2→3·보스3→4 클리어를 시작해1,483ms에는 미회수 성장5/알1개가 남고1,500ms에는 회수 완료 여부와 무관하게 삭제·풀128개 반환·저장 목록 비움·전환을 확인했습니다. 도착한 성장만100→104, 알은 일반1/보스2개로 지급됐고 미도착분 자동 지급·중복 지급·새로고침 복원은 없었습니다. 전환 이후 투자1회의 평소88px 밖 드롭은 IDLE, 범위 진입 때만 PULL이며 클리어 외 사망/새 판 복구는 유지됩니다. 별도 실제 시간 루프에서도1.5초 끌림·도착·종료 삭제를 확인하고 화면을 검사했습니다. [검증 근거](../docs/verification-stage-clear-2026-10-11.json), [실제 끌림](../docs/clear-live-pulling.png), [실제 도착 피드백](../docs/clear-live-collected.png), [보스 클리어](../docs/clear-boss-pulling.png).

검증은 준비한 지면 보상·빈 전장·저장 성장100/실제 처치200/자석 투자1회와 추첨 seed를 사용한 대표 전체 런타임 fixture입니다. 경계는 고정 틱으로 관측하고 연출은 실제 시간 루프로 확인했습니다. 자연 전투 전체·모바일·종별 매트릭스·최대 부하는 반복하지 않았습니다. 연속 도착의 작은 회수 숫자는 기존 표시처럼 겹칠 수 있으며 별도 연출 엔진은 추가하지 않았습니다. HTML 실행 모듈과 drops.js 구문·git 공백 검사는 통과했습니다.

## 왕사슴 장거리 돌진과 첫 충돌 (0.12.12 후보)

왕사슴의 공격력은 100, 돌진 impulse는 1000px/s, 발동 거리는 320px, 준비/유효/회복은 350/700/900ms입니다. 특수 넉백은 양수 피해 명중 뒤 900px/s를 적용합니다. 다른 종의 기본 공격력 65와 HP·방어·질량·등급 배율은 유지합니다. 피해는 공격력 × 실제 충돌 접근 속도 / 1600에 방어를 적용하며, 공기 저항으로 감속하므로 돌진 속도 × 유효 시간이 실제 이동 거리나 명중 피해를 보장하지 않습니다.

공통 틱은 위치·높이 sweep 시작점을 AI 이동 전에 보존하고, AI/공격 impulse 뒤 물리 엔진 실행 전에 충돌용 속도를 저장합니다. 정지 상태에서 시작한 첫 틱 접촉에도 새 돌진 속도를 사용합니다.

실제 Edge 155.0.4283.45·Matter 0.20.0·고정 GameKit의 구성한 전장 검증은 PASS 1.771초, 실행 오류 0입니다. 같은 신규 수치에서 이전 속도 저장 순서는 첫 접촉 피해 0/물리 밀림 8.36px, 수정 후 피해 62.5/특수 impulse 900px/s를 확인했습니다. 정지·무방어 대상의 90px/320px 시작 피해는 58.11/37.53, 펫 Common/Uncommon의 공격력은 100/180과 raw 62.5/112.5(방어 8 대상 실제 58/104)였습니다. 일반 Common 꽃의 공격력 65와 피해식, 플레이어 고속 sweep 명중, 높이 분리의 피해·밀림 0도 통과했습니다. 60TPS 무충돌 이동은 왕사슴 700ms에 433.45px, Common 꽃은 520ms를 포함하는 32틱에 238.07px였습니다. 구성한 상태·고정 틱 관측이며 자연 전투·장기 밸런스·최대 개체 성능은 이번 범위에서 확인하지 않았습니다.

공통 실행 구조 통합의 실제 검증: [고정 tick 동등성·브라우저 흐름·CPU 측정 기록](../docs/verification-gamekit-execution-2026-10-12.json).
