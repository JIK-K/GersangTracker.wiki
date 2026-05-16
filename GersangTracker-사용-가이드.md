

### 목차
1. 설치 방법
2. 몬스터 등록
3. 드랍 아이템 등록
4. 사냥 시작
5. 사냥 종료 및 수익 계산
6. 세션 목록 확인
7. 엑셀 내보내기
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

<img width="1000" height="700" alt="몬스터등록" src="https://github.com/user-attachments/assets/b67c6d95-9687-4b47-abf8-950136d3bef2" />


왼쪽 사이드바 입력창에 몬스터 이름 입력
+ 추가 버튼 클릭 또는 엔터
몬스터 카드가 생성됩니다


같은 이름의 몬스터는 중복 등록되지 않습니다.

<hr/>

###  드랍 아이템 등록

<img width="219" height="184" alt="아이템추가버튼" src="https://github.com/user-attachments/assets/a7e3953f-4132-4dd4-9de6-20b38dd1df3c" />
<br/>
<img width="400" height="440" alt="아이템등록모달" src="https://github.com/user-attachments/assets/c6c8942d-900f-4905-928b-651b0b8bc8c2" />

사냥 시작 전 반드시 드랍 아이템을 등록해야 합니다.

몬스터 카드의 📦 아이템 버튼 클릭
입력창에 아이템명 입력 후 + 추가
등록된 아이템 목록 확인

⚠️ 아이템을 등록하지 않으면 사냥을 시작할 수 없습니다.

아이템명 입력 규칙:

한글로만 입력 (띄어쓰기, 특수문자 자동 제거)
예: 흉수의혼, 거월부, 낡은육합표창
대괄호나 띄어쓰기가 있는 아이템은 한글만 붙여서 입력

예: [훈련병] 주술비법 → 훈련병주술비법

<hr/>


### 사냥 시작

<img width="500" height="560" alt="사냥화면" src="https://github.com/user-attachments/assets/701a5f1b-1ce3-46c3-9e22-b2826b633920" />

<br/>

거상 게임 실행 후 사냥 위치로 이동
몬스터 카드의 ⚔ 사냥 시작 버튼 클릭
사냥 창이 열리며 OCR 감지 시작

사냥 창에서 확인할 수 있는 정보:

경과 시간: 사냥 시작 후 경과된 시간
드랍 로그: 실시간으로 감지된 아이템 드랍 기록
아이템 합산: 아이템별 총 드랍 수량
상태 로그: OCR 인식 결과 및 매칭 상태


💡 상태 로그에서 [매칭], [폐기], [드랍확정] 메시지로 OCR 동작을 확인할 수 있습니다.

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

<img width="219" height="184" alt="세선클릭버튼" src="https://github.com/user-attachments/assets/ed2aeb9e-c88f-40e2-ab41-9c49ac78e77a" />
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
OCR 인식률은 무료 툴을 사용하기 때문에 화면 상태에 따라 달라질 수 있습니다.
<br/><br/>
거상 게임 창이 정상적으로 실행 중인지 확인
드랍 아이템 관리에서 아이템명이 올바르게 등록되어 있는지 확인
C:\temp\ocr_log_날짜.txt 파일에서 OCR 인식 결과 확인 가능
<br/><br/>
**Q. 아이템이 중복으로 카운트돼요.**<br/><br/>
같은 아이템이 짧은 시간 안에 여러 번 감지되는 경우입니다. 현재 버전에서는 OCR이 같은 줄을 반복 인식하지 않도록 처리되어 있습니다. 그래도 발생하면 가격 입력 창에서 수량을 직접 수정해주세요.
<br/><br/>
**Q. kor.traineddata 파일은 어디서 받나요?**<br/><br/>
⚠️ kor.traineddata 파일이 없으면 OCR이 동작하지 않습니다.
다운로드 링크: https://github.com/tesseract-ocr/tessdata/raw/main/kor.traineddata
다운로드 후 Assets/tessdata/ 폴더에 넣으면 됩니다.
<br/><br/>
**Q. DB 파일은 어디에 저장되나요?**<br/><br/>
C:\Users\사용자명\AppData\Roaming\GersangTracker\GersangTracker.db 경로에 저장됩니다.
