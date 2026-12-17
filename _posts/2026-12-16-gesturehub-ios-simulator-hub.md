---
title: "Xcode 시뮬레이터 2손가락 한계를 넘어 통합 허브까지: GestureHub 2.2 개발기"
description: "10손가락 멀티터치와 MCP v2에서 시작해 macOS 26 통합 시뮬레이터 허브, 0% CPU 즉시 프리즈, 실기기급 iPhone Duo 3D 폴더블 스테이지, 0.26초 Vision OCR, 무프록시 네트워크 모킹, Linux·Windows 원격 웹 허브까지 담아낸 무료 오픈소스 GestureHub 2.2 이야기"
author: bbdyno
date: 2026-12-16 20:00:00 +0900
categories: [Development, macOS]
tags: [GestureHub, iOS Simulator, Xcode, macOS, SwiftUI, SceneKit, MCP, AI Agent]
pin: false
math: false
mermaid: false
image:
  path: https://froloth.github.io/GestureHub/assets/screens/hero-dark.jpg
  alt: GestureHub 메인 화면
---

Xcode 시뮬레이터에 진짜 멀티터치를 보내고 여러 대의 시뮬레이터와 AI 에이전트를 한곳에서 다루는 macOS 앱 [GestureHub](https://froloth.github.io/GestureHub/ko/)를 오픈소스 조직 [Froloth](https://github.com/Froloth)에서 무료(GPL-3.0, 앱 내장용 `SensorReplay` SDK는 MIT)로 공개해 만들고 있습니다. 저장소를 `Froloth/GestureHub`로 옮긴 뒤 **2.2.0** 업데이트까지 마무리하며 풀어낸 기술 과제들을 정리합니다.

> 광고도, 계정도, 결제도 없습니다. 코드는 모두 [GitHub](https://github.com/Froloth/GestureHub)에 열려 있고, [사용 설명서](https://froloth.github.io/GestureHub/ko/guide/)와 [엔지니어링 블로그](https://froloth.github.io/GestureHub/ko/blog/)도 16개 언어로 제공합니다.

## 왜 만들었나: 2손가락에 묶인 시뮬레이터

Xcode의 시뮬레이터 창과 `XCUITest` 좌표 제스처는 모두 두 손가락 핀치·회전에서 멈춥니다. 세 손가락 스와이프, 다섯 손가락 오므리기, 화면 가장자리 시스템 제스처, Vision Pro의 시선과 양손 핀치를 반복해서 검증하려면 결국 매번 실제 기기를 집어 들어야 했습니다.

`SimulatorKit`의 레거시 HID 경로를 바이트 단위로 분석해 보니 `0x20`바이트 헤더 뒤에 손 전체 레코드 1개와 손가락별 `0xA0`바이트 페이로드가 `N + 1`개 이어지는 일반화된 구조였습니다. 이 규칙으로 최대 **10손가락 동시 터치**를 조립해 마우스·트랙패드 직접 조작과 시나리오 녹화, `gesturectl` CLI, AI 에이전트용 **MCP v2** 서버까지 하나의 엔진으로 묶었습니다.

## GestureHub 2.2에서 달라진 것들

단순히 터치를 대신 보내는 보조 도구를 넘어, 여러 시뮬레이터를 띄워 놓고 일하는 개발자와 AI 에이전트, 원격 팀원이 가장 빠르게 쓰는 **통합 시뮬레이터 허브**로 구조를 넓혔습니다.

| 영역 | 2.2 핵심 내용 |
|---|---|
| 통합 시뮬레이터 허브 UI | macOS 26 네이티브 `NavigationSplitView` 3단 레이아웃, 실시간 RAM·CPU 합계, 베젤 밀착형 2단 플로팅 조작 독, 5탭 인스펙터(접근성 탭 포함), <kbd>⌥⌘0</kbd> 3D 정면 복귀 · <kbd>⌘0</kbd> 기본 상태 즉시 복귀 |
| 0.0% CPU 프리즈 & 스냅샷 | `SIGSTOP`/`SIGCONT`로 부팅된 시뮬레이터를 **CPU 0.0%**에 동결하고 **10ms 안에** 깨우기, APFS Copy-on-Write 즉시 스냅샷(`saved`), 5ms 미만 Mach-O `LC_UUID` 설치 캐시(`app-cache`) |
| 실기기급 iPhone Duo 3D 스테이지 | 31-본 유연 OLED 3D 모델 위 0°~180° 실시간 폴딩, **0.047ms 제로카피** Retina 화면 투사, 본 스키닝 3D 레이캐스트(뒷면 관통 차단), 3D 투영 <kbd>⌥</kbd>·<kbd>⌥⇧</kbd> 멀티터치 손가락 원, 3D 물리 측면 버튼, 1:1 기기 **위치 이동**, 양면 동시 캡처 |
| 0.26초 OCR & 무프록시 넷 모킹 | ANE 콜드 컴파일을 피해 105배 빨라진 **0.26초 Vision OCR**(`ocr tap`), MITM 인증서·프록시 없는 인프로세스 `URLSession` 캡처와 장애 모킹(`net`), Speedscope CPU 프로파일러(`profile`) |
| Linux · Windows 원격 웹 허브 | 가상머신 없이 브라우저 실시간 스트리밍·멀티터치·30분 만료형 공유 링크 제공, 무의존성 `gesturectl-remote`(Windows `.cmd` 포함)로 원격 CLI 및 HTTP `/api/mcp` 브리지 지원 |

## 3D 폴더블 스테이지에서 검은 화면, 1.1 µm Z-파이팅, 스키닝 레이캐스트 잡기

접는 기기(iPhone Duo)의 하드웨어 크롬 에셋(`V68.usdz`)은 RealityKit 전용 커스텀 머티리얼 그래프를 전제로 만들어져 있어 SceneKit에 그대로 올리고 실제 기기처럼 조작하려 하면 네 가지 난제가 한꺼번에 터졌습니다.

1. **후면 카메라 섬 Z-파이팅과 불투명 렌즈:** 후면 유리와 카메라 플래토 오버레이 메시가 법선 방향으로 불과 **1.1 µm** 간격으로 겹쳐 있었고, 투명도 마스크가 PNG 알파 채널이 아닌 단일 R 채널에 들어 있었습니다. R 채널을 `.rgbZero` 투명도로 매핑하고 다중 렌즈 유리에 사파이어 프레넬 반사와 `writesToDepthBuffer = false`를 적용한 뒤, 스키닝 이후 정점 법선 방향으로 미세 오프셋을 주는 지오메트리 셰이더 수정자로 어떤 줌 배율에서도 깨짐을 없앴습니다.
2. **31-본 스켈레톤을 살린 평면 UV 재구성:** 원본 디스플레이 메시는 화면 텍스처용 `[0..1]×[0..1]` UV 대신 방사형 마스크 UV를 갖고 있었고, 노드를 `.clone()`으로 복제하면 31개 힌지 뼈대를 참조하는 `SCNSkinner`가 끊어졌습니다. 정점·법선·인덱스와 `SCNSkinner`의 뼈대 가중치를 그대로 보존한 채 바운딩 박스 기준 평면 UV만 새로 짜 넣고, 노드를 복제 없이 직접 옮겨 `t = 11.0...16.0` 북 폴드 애니메이션 트랙을 0°~180° 힌지에 정확히 맞췄습니다.
3. **0.047ms 제로카피 프레임버퍼 투사:** SceneKit의 `SCNMaterialProperty.contents`는 원시 `IOSurfaceRef`를 넘기면 조용히 무시하고 검은 화면을 그립니다. `IOSurface` 기본 주소만 가리키는 `CGDataProvider` 기반 `CGImage` 래퍼를 만들고 `IOSurfaceGetSeed`가 바뀔 때만 갱신해, 6MB가 넘는 Retina 버퍼를 바이트 복사 없이 프레임당 **0.047ms** 만에 3D 화면 위에 그렸습니다.
4. **본 스키닝 3D 해석적 레이캐스트와 3D 투영 멀티터치 오버레이:** SceneKit의 기본 `SCNView.hitTest`는 `SCNSkinner`의 뼈대 변형을 반영하지 않고 정적 바인드 포즈만 검사해, 기기를 접거나 돌리면 터치가 빗나가고 뒷면을 관통하는 문제가 있었습니다. 매 프레임 각 날개 뼈대의 실시간 스키닝 행렬을 직접 계산하는 해석적 3D 레이캐스터와 티타늄 바디 OBB 차폐 판정을 구현해 뒷면 관통을 차단하고, 3D 옆면·윗면의 전원·볼륨·카메라 제어 물리 버튼 클릭, 켜진 화면 위 60Hz 두 손가락 앱 스크롤, 우클릭·<kbd>⇧</kbd> 1:1 **위치 이동**, 그리고 3D 스키닝 화면 위에 실시간 역투영되는 <kbd>⌥</kbd>·<kbd>⌥⇧</kbd> 멀티터치 점선 미리보기 원과 번호 손가락 원 오버레이까지 구현했습니다.

3D 기기를 이리저리 회전하고 위치를 옮겨 보다가도 하단 조작 바의 강조된 **정면 복귀**(<kbd>⌥⌘0</kbd> 또는 빈 배경 더블클릭)를 누르면 현재 힌지 각도 그대로 정면 중앙에 돌아오고, 상단 툴바의 **기본 상태**(<kbd>⌘0</kbd>) 한 번이면 프리즈 해제부터 180° 펼침·세로 방향·3D 시점과 위치까지 즉시 초기 상태로 돌아옵니다.

## 27.4초 걸리던 OCR을 0.26초로, 네트워크 모킹은 프록시 없이

게임이나 Metal·캔버스 화면처럼 접근성(AX) 트리가 비어 있는 곳에서는 화면 글자를 바로 읽어 탭하는 OCR이 필요합니다. 그런데 짧은 CLI 호출에서 `VNRecognizeTextRequest`를 기본값으로 돌리면 실행할 때마다 Apple Neural Engine 그래프 컴파일이 걸려 첫 호출이 약 **27.4초** 동안 멈췄습니다. 단발 실행에서는 컴파일 비용이 추론 이득보다 훨씬 크므로 연산 경로를 Apple Silicon CPU·GPU로 고정하고 제로카피 프레임버퍼를 바로 넘겼더니 전체 Retina 화면 한글·영문 인식이 **0.26초**(105배 단축)로 줄었습니다.

```bash
# 화면에서 글자를 읽어 즉시 탭하고, HIG 접근성(44pt 터치 영역·라벨 누락) 감사
gesturectl ocr tap "결제하기"
gesturectl ax audit

# MITM 인증서·프록시 없이 앱 내부 URLSession에 503 장애와 오프라인 단절 주입
gesturectl net capture com.example.Shop on --relaunch
gesturectl net mock-add "/v1/checkout" --status 503 --latency 400
gesturectl net mock-add "/v1/feed" --fail offline
```

네트워크 장애 시험도 외부 프록시나 루트 인증서 설치 없이, 시뮬레이터 앱 기동 시 경량 인터셉터(`SimNetInterceptor.dylib`)를 주입해 `URLSessionConfiguration` 계층에서 바로 요청을 기록하고 503·지연·오프라인·TLS 오류를 재현합니다.

## 여러 AI 에이전트와 Linux · Windows 동료까지 충돌 없이

여러 코딩 에이전트가 동시에 시뮬레이터를 부팅하다가 Mac 메모리가 바닥나지 않도록 호스트 RAM·디스크 기반 부팅 예산(Xcode Previews 슬롯 1개 상시 예약), 기기 임대와 FIFO 대기열, 강제로 빼앗지 않는 협력 핸드오프(`handoff_request`)를 두었습니다. `gesturectl mcp`는 41개 기능을 8개 도메인 도구로 압축한 **MCP v2**로 `tools/list` 스키마를 **46.2%** 줄이고 조작 직후 바뀐 AX 줄만 돌려줍니다.

또한 Mac에서 `gesturectl serve --port 8080 --lan`만 켜 두면, Mac이 없는 Linux·Windows 환경이나 태블릿 브라우저에서도 가상머신 없이 실시간 화면을 보며 멀티터치를 보내고 Python 표준 라이브러리만 쓰는 `scripts/gesturectl-remote`로 원격 CLI와 MCP 서버를 그대로 연결할 수 있습니다.

- **홈페이지 & 다운로드:** [https://froloth.github.io/GestureHub/ko/](https://froloth.github.io/GestureHub/ko/)
- **사용 설명서:** [https://froloth.github.io/GestureHub/ko/guide/](https://froloth.github.io/GestureHub/ko/guide/)
- **엔지니어링 블로그:** [https://froloth.github.io/GestureHub/ko/blog/](https://froloth.github.io/GestureHub/ko/blog/)
- **GitHub 저장소:** [https://github.com/Froloth/GestureHub](https://github.com/Froloth/GestureHub)
