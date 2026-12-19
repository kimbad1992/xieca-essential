# Xieca Essential

Xiaomi 17 Ultra용 독립 Android 카메라 앱입니다. 일반 사진에서는 장면에 맞춰 색을 보정하고, **PRO 보케**에서는 초점을 둔 피사체와 배경 사이의 흐림을 조절할 수 있습니다. 촬영과 처리는 기기 안에서 이루어집니다.

**[Xieca Essential 1.0.1 APK 다운로드](https://github.com/kimbad1992/xieca-essential/releases/download/v1.0.1/Xieca-Essential-1.0.1.apk)** · 532.4 MiB · Xiaomi 17 Ultra · arm64-v8a

[릴리스 노트](https://github.com/kimbad1992/xieca-essential/releases/tag/v1.0.1) · [설치와 파일 확인](guide/releases.md) · [촬영 가이드](guide/shooting.md)

> **배포 안내**
> 권리자 요청이나 라이선스 문제 등이 발생하면 사전 안내 없이 언제든 APK 배포를 중단하거나 이 저장소를 폐쇄할 수 있습니다.

**1.0.1에서 달라진 점** · PRO 보케에 필터 전후 비교 화면을 추가했습니다. 손 주변의 경계 처리를 수정하고 Spot 보케의 처리 제한 시간을 늘렸습니다. [변경 내역과 업데이트 방법](guide/releases.md)을 확인하세요.

## 어떤 사진을 찍고 싶으신가요?

| 촬영 목적 | 시작 설정 |
| --- | --- |
| 한 장면에서 두 가지 색감 비교 | 일반 사진에서 **M9** 또는 **M10-R**을 선택하세요. 필터 선택 화면에서 같은 예시 사진으로 적용 전후를 볼 수 있습니다. |
| 어두운 실내나 야경 | 일반 사진에서 **초승달**을 눌러 야간 모드를 켜세요. |
| 인물과 주변 풍경을 함께 담기 | **PRO 보케 → 35 mm**로 시작하고, 배경을 더 살리려면 조리개 숫자를 높이세요. |
| 인물을 크게 담고 배경 흐리기 | **PRO 보케 → 75 mm**를 선택하고 얼굴을 누른 뒤 가상 조리개를 조절하세요. |
| 흑백이나 필름 질감 | 일반 사진에서 **M3**는 흑백, **M4**는 필름 입자, **LP9**는 선명한 색감을 표현합니다. |

## 사진이 완성되는 과정

Xiaomi 17 Ultra와 18 Pro Max의 기본 카메라에서 촬영, 색상 처리, 저장이 이루어지는 순서를 비교했습니다. Xieca Essential은 17 Ultra의 제조사 카메라 확장으로 촬영한 뒤, 모드에 따라 아래 순서로 사진을 완성합니다.

- **일반 사진 M9·M10-R**은 제조사가 전달한 YUV 사진에서 출발합니다. AI가 장면에 맞는 색 보정값을 계산하면, 앱이 입력 사진의 전체 해상도에 적용한 뒤 파일을 만듭니다.
- **PRO 보케**는 한 장의 YUV 사진에서 깊이와 피사체 경계를 추정하고 배경을 합성합니다. 그 뒤에 M9, M10-R 또는 M3 색상을 적용합니다.

일반 사진과 PRO 보케는 마지막으로 선택한 색상을 따로 기억합니다. [두 모드의 처리 방식과 순정 카메라와의 차이](guide/processing.md)를 확인할 수 있습니다.

## 안내 문서

- [촬영 가이드](guide/shooting.md) · 배율, 근접 촬영, 야간, PRO 보케, 저장 재시도
- [사진 처리 방식](guide/processing.md) · YUV와 JPEG 입력, High와 Low 선택, NPU, HDR
- [개인정보와 사진 관리](guide/privacy.md) · 권한, 사진 저장 위치, 임시 원본, 공유 시 주의점
- [배포 현황과 지원 범위](guide/releases.md) · 1.0.1 설치 방법, 파일 확인, 지원 기기

## 라이선스와 권리

[MIT 라이선스](https://github.com/kimbad1992/xieca-essential/blob/main/LICENSE)는 프로젝트가 직접 작성한 공개 안내 문서에만 적용됩니다. APK와 앱 코드, AI 모델, 가중치, 라이브러리, 사진 등은 적용 범위에서 제외됩니다. 각 구성 요소의 권리는 해당 권리자에게 있습니다. [제3자 권리 고지](https://github.com/kimbad1992/xieca-essential/blob/main/NOTICE.md)에서 세부 사항과 문의 방법을 확인할 수 있습니다.

Xieca Essential은 Xiaomi, Leica, Qualcomm과 제휴하거나 해당 회사의 인증을 받은 제품이 아닙니다. 제품명과 상표는 각 권리자에게 귀속됩니다.
