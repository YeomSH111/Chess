# Chess

Windows 콘솔에서 두 사람이 번갈아 두는 체스다. 캐슬링, 앙파상, 프로모션을 지원하고, 끝난 게임의 기보를 저장해 한 수씩 복기하거나 원하는 시점부터 이어서 둘 수 있게 했다.

2022년 2학기 고급프로그래밍및설계 3인 팀 프로젝트 (C++). 코드는 당시 그대로, 2026년 12월에 README 작성 및 한글 인코딩 UTF-8로 통일. [팀 저장소](https://github.com/C-team10/Chess)를 fork했다.

![게임 화면](images/play.png)

## 맡은 부분

말의 이동 규칙과 기보 기능을 맡았다. 화면 출력, 커서 이동, 메뉴와 후반 코드 정리는 팀원이 맡았다.

| 기능 | 커밋 |
|---|---|
| 룩, 비숍, 나이트, 폰 이동 | [b0145b3](https://github.com/YeomSH111/Chess/commit/b0145b3), [3d36ea0](https://github.com/YeomSH111/Chess/commit/3d36ea0), [3a2ab8b](https://github.com/YeomSH111/Chess/commit/3a2ab8b) |
| 퀸, 킹 이동과 게임 종료 | [acc25d2](https://github.com/YeomSH111/Chess/commit/acc25d2) |
| 프로모션 | [cc3215c](https://github.com/YeomSH111/Chess/commit/cc3215c) |
| 캐슬링 | [2955e7e](https://github.com/YeomSH111/Chess/commit/2955e7e) |
| 앙파상 | [b7f1371](https://github.com/YeomSH111/Chess/commit/b7f1371) |
| 기보 기록과 출력 | [ad81ae6](https://github.com/YeomSH111/Chess/commit/ad81ae6) |
| 복기, 복기 중 이어하기 | [507937f](https://github.com/YeomSH111/Chess/commit/507937f), [d487535](https://github.com/YeomSH111/Chess/commit/d487535) |

## 구현하면서 고민한 것

### 1. 도착한 칸에서 거꾸로 길 확인하기

룩과 비숍은 중간에 다른 말이 있으면 지나갈 수 없다. 이를 확인하려고 **도착할 칸에서 출발한 칸 쪽으로 한 칸씩 돌아오는 재귀 함수**를 만들었다. 중간에 말을 만나면 멈추고, 출발한 칸까지 돌아오면 이동에 성공한 것으로 처리했다.

퀸은 새로 구현하지 않고, 직선이면 룩의 함수를, 대각선이면 비숍의 함수를 그대로 사용했다.

### 2. 앙파상을 지나간 칸에 표시하기

앙파상은 상대 폰이 두 칸 움직인 바로 다음 차례에만 가능하고, 잡는 말이 도착한 칸에 있지 않다. 그래서 폰이 두 칸 움직일 때 **지나간 칸에 그 폰의 색을 표시**해 두었다.

상대 폰이 표시된 칸으로 대각선 이동을 하면 앙파상으로 처리하고, 한 차례가 지나면 표시를 지웠다. 이전 수를 따로 찾아보지 않고 그 칸만 보면 앙파상이 가능한지 알 수 있다.

### 3. 특수 규칙은 기록하지 않고 복기할 때 알아내기

기보의 한 수는 문자 7개로 저장했다.

```
A P 4 6 4 4 _   → 폰이 (4,6)에서 (4,4)로 이동
B P 2 1 3 0 Q   → 폰이 (2,1)에서 (3,0)으로 이동하고 퀸으로 프로모션
```

캐슬링과 앙파상은 따로 표시하지 않았다. 복기할 때 킹이 두 칸 움직였으면 캐슬링으로 보고 룩도 옮기고, 폰이 앙파상 표시가 있는 칸으로 갔으면 상대 폰을 지웠다. 출발한 칸과 도착한 칸만으로 게임을 그대로 다시 만들 수 있다.

## 실행 방법

Windows에서만 실행된다.

**Visual Studio 2022** (C++를 사용한 데스크톱 개발 설치)

`chess.sln`을 열고 `Ctrl+F5`를 누른다.

**g++ (MinGW-w64)**

```bash
git clone https://github.com/YeomSH111/Chess
cd Chess
g++ -static "-fexec-charset=cp949" -o chess.exe chess.cpp Gibo.cpp main.cpp piece.cpp util.cpp
.\chess.exe
```

기보를 저장하는 `chessmemo` 폴더가 실행 위치에 있어야 한다.

### 조작 방법

| 동작 | 키 |
|---|---|
| 커서 이동 | 방향키 |
| 말 선택, 이동할 칸 선택 | `Space` |
| 복기에서 다음 수 | `→` |
| 복기에서 이어서 두기 | `Space` |

체크와 체크메이트는 판정하지 않으며, 상대 킹을 잡으면 이긴다. 기보는 네 개(A~D)까지 저장할 수 있고, 한 게임에 100수까지 기록한다.
