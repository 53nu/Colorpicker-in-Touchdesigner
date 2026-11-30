# ColorPicker for TouchDesigner

TouchDesigner용 컬러 피커 .tox입니다. HSB, RGB, HEX와 불투명도를 한 창에서 조절하고, 고른 색을 다른 오퍼레이터의 파라미터나 CHOP 네트워크에 적용할 수 있습니다.

## 시작하기

1. [ColorPicker.tox](./ColorPicker.tox?raw=true)를 내려받아 TouchDesigner의 Network Editor로 끌어옵니다.
2. ColorPicker의 파라미터 창에서 **Color Picker** 탭을 열고 **Open Picker**를 누릅니다.
3. 색상 영역과 Hue 바를 조작해 색을 선택하고, 아래 슬라이더로 불투명도를 조절합니다.

## 주요 기능

| 기능 | 사용 방법 |
| --- | --- |
| **HSB 색상 선택** | 세로 Hue 바로 색상을 고르고, 사각형 영역에서 채도와 밝기를 조절합니다. |
| **RGB·HSB·불투명도 수치 편집** | 오른쪽 숫자 칸에 값을 직접 입력합니다. Hue는 0–360°, Saturation·Brightness·Opacity는 0–100%, RGB는 0–255 범위입니다. |
| **마우스 휠로 미세 조절** | 오른쪽 숫자 위에서 휠을 올리면 증가하고 내리면 감소합니다. 한 칸당 1단위씩, Shift를 누르면 10단위씩 조절합니다. |
| **HEX 입력과 미리보기** | 색상 칩 옆에 #RGB, #RRGGBB, #RRGGBBAA 형식으로 입력할 수 있습니다. 예를 들어 #3399CC80은 불투명도도 함께 설정합니다. |
| **색상 칩 드래그 앤 드롭** | HEX 옆 색상 칩을 Constant TOP 또는 Constant MAT의 **Color** 파라미터에 드롭해 RGB를 복사합니다. |
| **TOP에서 색상 샘플링** | ColorPicker 입력에 이미지나 영상 TOP을 연결하고 **Sample**을 누릅니다. 미리보기에서 픽셀을 클릭하면 해당 픽셀의 RGB가 적용됩니다. |
| **RGBA CHOP 출력** | r, g, b, a 채널을 각각 0–1 범위로 출력합니다. ColorPicker 출력에 Null CHOP을 연결해 값을 확인하거나 다른 파라미터에 사용할 수 있습니다. |

색을 바꾸면 색상 칩, HEX, 수치 표, RGBA 출력도 함께 갱신됩니다.

## 확인한 환경

macOS의 TouchDesigner 2025.33230에서 저장본을 다시 불러와 수치 조절과 RGBA 출력을 확인했습니다. Constant TOP·MAT의 색상 전달은 드롭 콜백에서 검증했습니다. 실제 마우스 드롭에서 색이 예상대로 적용되지 않으면 r, g, b CHOP 출력으로 선택한 값을 확인할 수 있습니다.

[TouchDesigner 파일 형식과 불러오기 안내](https://derivative.ca/UserGuide/File_Types)

## 개발 도구

개발 과정에서 OpenAI Codex의 **6.2 Sol** 모델과 Derivative의 공식 TouchDesigner MCP 서버 **TDMCP**를 사용했습니다.

[TDMCP 공식 문서](https://derivative.ca/UserGuide/MCP)

## 라이선스

`ColorPicker.tox`는 개인·상업 프로젝트에서 무료로 사용하고 작업에 맞게 수정할 수 있습니다. ColorPicker로 만든 영상·이미지 등의 결과물도 공개하거나 판매할 수 있습니다.

원본 또는 수정된 `ColorPicker.tox`를 재배포·재업로드·판매하려면 제작자(53nu)의 사전 허락이 필요합니다. 다른 사람에게 소개할 때는 [공식 GitHub 릴리스 페이지](https://github.com/53nu/Colorpicker-in-Touchdesigner/releases) 링크를 공유해 주세요.

TouchDesigner 자체에는 Derivative의 이용 조건이 별도로 적용됩니다. [TouchDesigner 라이선스 안내](https://derivative.ca/UserGuide/Licensing)
