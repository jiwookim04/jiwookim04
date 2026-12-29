# Maze Runner · 공간지각 훈련용 인터랙티브 디바이스

**중앙대학교 · 창의 ICT 공학설계 입문 · 2026학년도 1학기 · 5인 팀 프로젝트**

전체 미로를 잠시 본 뒤, 기억한 경로를 따라 조이스틱으로 출구를 찾는 게임기. ESP32가 매번 다른 미로를 만들고 Arduino Uno가 이동과 충돌을 판정해 OLED와 LED에 결과를 표시한다.

## 설계와 제작에서 맡은 부분

**조이스틱 입력 조정**  
처음에는 조이스틱을 살짝 건드려도 캐릭터가 움직였고, 한 칸만 이동하려다 벽에 부딪히는 경우가 있었다. 특히 체력이 한 칸이면 곧바로 게임이 끝나기 때문에, 살짝 건드렸을 때와 한 방향으로 계속 기울였을 때를 나눠 테스트하며 입력 임계값과 반복 이동 간격을 조정했다.

```cpp
// Uno 코드 발췌 · 설명용 주석 추가
#define MOVE_DELAY 150        // 다음 이동까지 최소 150 ms 대기

// 두 축이 모두 200~800이면 현재 위치 유지
if (xVal < 200) nextX--;      // 왼쪽
else if (xVal > 800) nextX++; // 오른쪽
else if (yVal < 200) nextY--; // 위
else if (yVal > 800) nextY++; // 아래
```

[반복 이동 간격 150ms 설정](JoystickAndGameControl_Uno/JoystickAndGameControl_Uno.ino#L46) · [조이스틱 방향 판정과 이동·충돌 처리](JoystickAndGameControl_Uno/JoystickAndGameControl_Uno.ino#L432-L515)

**외장 설계와 3D 프린팅**  
버튼의 돌출부와 패널에 끼워지는 부분의 지름이 달라 실제 부품을 출력물에 맞춰 보며 구멍 크기를 여러 차례 수정했다. 전원선이 빠져나갈 공간을 확보하고, 회로를 수정할 때 외장을 다시 열 수 있도록 결합부의 형태도 함께 검토했다.

**프로그램 작성과 회로 연결**  
게임 구동 코드 전반을 작성하고, 팀원들과 함께 난이도별 조건을 추가했다. 부품별 배선 방법을 조사해 회로 연결에도 참여했다.

## 난이도별 탐색 조건

| 난이도 | 체력 | 힌트 | 미리보기 | 제한 시간 | 이동 중 시야 |
| --- | ---: | ---: | ---: | ---: | --- |
| Easy | 5 | 3 | 7초 | 120초 | 주변 3×3칸 |
| Normal | 3 | 2 | 5초 | 90초 | 주변 3×3칸 |
| Hard | 1 | 1 | 3초 | 60초 | 주변 3×3칸 |
| Ultra | 1 | 5 | 2초 | 45초 | 내부 벽 숨김 |
| Extreme | 1 | 0 | 2초 | 30초 | 내부 벽 숨김 |

Normal 시연에서는 화면의 체력이 3에서 1까지 줄어드는 동안 왼쪽 LED도 세 개에서 한 개로 줄었다. 힌트 버튼을 누르면 전체 미로가 잠시 나타나고, 탐색 화면으로 돌아오면서 남은 힌트가 2회에서 1회로 바뀌었다.

## 보드별 코드

| 스케치 | 담당 기능 |
| --- | --- |
| [조이스틱 입력과 게임 제어 · Arduino Uno](JoystickAndGameControl_Uno/JoystickAndGameControl_Uno.ino) | [난이도 선택](JoystickAndGameControl_Uno/JoystickAndGameControl_Uno.ino#L59), 조이스틱 입력, 충돌 판정, 128×64 OLED 표시, 체력 LED와 부저 제어 |
| [미로 생성과 전송 · ESP32](MazeGenerationAndTransfer_ESP32/MazeGenerationAndTransfer_ESP32.ino) | 무작위 깊이 우선 탐색으로 15×15 미로 생성, 직렬 전송 후 딥 슬립 진입 |

Arduino IDE에서 보드별 폴더의 스케치를 각각 열어 사용. Uno에는 Adafruit GFX와 Adafruit SSD1306 라이브러리 필요.

> **배선 확인** · Uno 코드의 ESP32 깨우기 출력은 D5이며 D3는 리셋 버튼에 할당되어 있다. ESP32 코드의 GPIO2 옆 주석에는 Uno D3로 기재되어 있어 재조립 시 실제 배선을 확인해야 한다.
