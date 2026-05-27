

### 목차
1. 설치 방법
2. 몬스터 등록
3. 사냥 시작
4. 사냥 종료 및 수익 계산
5. 세션 목록 확인
6. 엑셀 내보내기
8. 자주 묻는 질문

<hr/>

### 설치 방법

[GitHub Releases](https://github.com/JIK-K/GersangTracker/releases) 에서 GersangTracker.zip 다운로드
원하는 폴더에 압축 해제

GersangTracker.exe 실행

<img width="605" height="176" alt="폴더구조" src="https://github.com/user-attachments/assets/0c99f940-6b4d-429f-b170-9ca27a61d847" />

<hr/>

### 몬스터 등록

처음 실행하면 빈 몬스터 목록 화면이 표시됩니다. 왼쪽 사이드바에서 몬스터를 추가할 수 있습니다.

<img width="1000" height="700" alt="몬스터등록" src="https://github.com/user-attachments/assets/c1207b0f-5a06-4433-b4c5-bc5905ece7c2" />


왼쪽 사이드바 입력창에 몬스터 이름 입력
+ 추가 버튼 클릭 또는 엔터
몬스터 카드가 생성됩니다


같은 이름의 몬스터는 중복 등록되지 않습니다.

<hr/>

### 사냥 시작

<img width="500" height="560" alt="사냥화면" src="https://github.com/user-attachments/assets/cec1413e-7f73-4614-aa47-3c65f78a9e4d" />

<br/>

거상 게임 실행 후 사냥 위치로 이동
몬스터 카드의 ⚔ 사냥 시작 버튼 클릭
사냥 창이 열리며 감지 시작

사냥 창에서 확인할 수 있는 정보:

경과 시간: 사냥 시작 후 경과된 시간
드랍 로그: 실시간으로 감지된 아이템 드랍 기록
아이템 합산: 아이템별 총 드랍 수량
상태 로그: 상태동작을 확인할 수 있습니다.

<hr/>

### 사냥 종료 및 수익 계산

<img width="500" height="600" alt="결과화면" src="https://github.com/user-attachments/assets/0bc87d33-a13e-46b1-8c00-cd713d73c1f6" />

⚔ 사냥 종료 버튼 클릭
가격 입력 창에서 아이템별 단가 입력

이전 세션에서 입력한 단가는 자동으로 불러옵니다
수량이 잘못된 경우 직접 수정 가능
누락된 아이템은 하단 입력창에서 직접 추가 가능


계산하기 버튼 클릭

<img width="560" height="660" alt="결과화면" src="https://github.com/user-attachments/assets/8722864d-9326-44d0-baff-a7b7eb535810" />


결과 화면에서 확인할 수 있는 정보:

아이템별 수량 / 단가 / 합계
총 수익
사냥 시간
시간당 수익

<hr/>

### 세션 목록 확인

<img width="212" height="177" alt="세션클릭버튼" src="https://github.com/user-attachments/assets/c4ceb718-2e4c-435a-937a-a1d95991d3d2" />

<br/>
<img width="620" height="540" alt="세션이미지" src="https://github.com/user-attachments/assets/c178e6e4-1006-4a53-a7ae-a379fb78a198" />


몬스터 카드의 📋 세션 버튼을 클릭하면 해당 몬스터의 사냥 기록을 확인할 수 있습니다.

날짜 / 사냥 시간 / 총 수익 목록 표시
항목 더블 클릭 시 해당 세션의 상세 결과 확인
삭제 버튼으로 세션 삭제 가능

<br/>

### 엑셀 내보내기


<img width="560" height="660" alt="결과화면2" src="https://github.com/user-attachments/assets/c0bf8b0e-6e05-47cc-88ab-ee7e7b088326" />

결과 화면 하단의 엑셀 내보내기 버튼을 클릭하면 사냥 결과를 엑셀 파일로 저장할 수 있습니다.

**엑셀 파일 구성** <br/>
<img width="458" height="223" alt="엑셀결과" src="https://github.com/user-attachments/assets/d4c360bb-b193-4728-95df-fd468aa0d541" /> <br/>
<img width="527" height="42" alt="엑셀결과2" src="https://github.com/user-attachments/assets/a7f4712e-7d1a-4128-8a52-ed8f8d9d4d1a" /> <br/>
<img width="457" height="43" alt="엑셀결과3" src="https://github.com/user-attachments/assets/f4da69ba-f2e1-40b5-aef6-40f241234554" /> <br/>

시트1 - 요약: 날짜, 몬스터명, 사냥 시간, 총 수익, 시간당 수익, 아이템별 합산 <br/>
시트2 - 드랍 로그: 드랍 시간, 아이템명, 수량, 단가, 합계 <br/>
시트3 - 아이템 합산: 아이템명, 총 수량, 단가, 합계 <br/>

<hr/>

### 자주 묻는 질문

**Q. 아이템이 인식되지 않아요.**<br/><br/>
등록되어 있는 아이템이 아닐 수 있으니 문의해 주시면 추가하도록 하겠습니다.

<br/><br/>
**Q. DB 파일은 어디에 저장되나요?**<br/><br/>
C:\Users\사용자명\AppData\Roaming\GersangTracker\GersangTracker.db 경로에 저장됩니다.

<br/><br/>
**Q. 안전한거 맞나요**<br/><br/>
맹세코 허튼짓은 안해놨습니다.
앱 쓰면서 발생하는 모든 문제는 개인에게 있고 게임사도 저도 아무 책임을 지지 않습니다.

