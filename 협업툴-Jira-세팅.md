### Jira 선택 이유

1. 담당자 별로 필터링해서 작업을 보기 편리하다
2. Jira는 10명까지 이용가능한 무료 플랜을 제공하고 있다
<img width="428" alt="스크린샷 2024-10-06 15 10 36" src="https://github.com/user-attachments/assets/a89daa39-12eb-4119-88d9-fa8705cd33ce">

3. 작업들을 계층화하기 편리하다
4. 노션으로 작업 데이터베이스 + 스프린트 보드 활성화 시도했지만 속도가 매우 느려져 부적합하다고 판단
5. Jira의 보고서 + 대시보드 기능이 Scurm, Sprint 마다 진행상황 확인을 용이하게 해준다
6. rich filter for Jira dashboard라는 무료 애드온을 사용하면 iteration 별 PP hours 측정, 번다운 차트가 지라 내에서 생성 가능하다
<img width="962" alt="스크린샷 2024-10-06 16 36 53" src="https://github.com/user-attachments/assets/8817f948-ab96-40bc-9468-27fe4021637d">
7. 타임라인 기능을 통해서 Gantt chart 형 기한 설정이 용이하다

### Jira 이슈 유형

<img width="222" alt="스크린샷 2024-10-05 00 06 40" src="https://github.com/user-attachments/assets/c8a40b1f-e99b-4840-8eb1-cab3bd13459e">

1. 에픽 : 가장 상위 단의 작업 (기획 / 디자인, 블렌더 개발, 유니티 개발, 테스팅, 리팩토링으로 묶음)
2. Story : 에픽 다음 계층의 작업으로 큼직한 작업을 분류
3. Bug : 블렌더, 유니티 개발을 끝내고 Test를 진행할 때 Bug report에 사용
4. 하위 작업 : Story 단위 작업들의 하위 작업을 정의 (각 담당자들에게 직접 할당되는 작업. 팀원들이 개발 상태 + 상세 설명을 업데이트해야하는 이슈)


### 초기 Jira 이슈 계획 + 타임라인

![302_game_2024-10-05_12 12am (1)](https://github.com/user-attachments/assets/826fd4c6-6bd7-461e-9fc7-614f19482e9b)


### 외부 앱 연동

Slack을 Jira와 연동하여 Jira에 변화가 생길 때 team-09-jira-알림방에 알림이 가도록 연동. (무료)

<img width="1278" alt="스크린샷 2024-10-05 00 10 20" src="https://github.com/user-attachments/assets/6c6befca-c776-4213-8c61-f660527f0726">


### 스토리들을 스프린트 별로 분류해 관리

<img width="1439" alt="스크린샷 2024-10-05 00 14 45" src="https://github.com/user-attachments/assets/49811405-95e0-4d9f-a5f5-c67a0783c380">

### 보고서 유형

<img width="1147" alt="스크린샷 2024-10-05 00 16 24" src="https://github.com/user-attachments/assets/4d5228ca-d555-469a-ac28-9808636d8649">

### 대시보드 유형
1. Metrices - 보고용
<img width="1426" alt="스크린샷 2024-10-07 22 35 40" src="https://github.com/user-attachments/assets/9e0b3e78-d67e-420c-820a-c203f2ab7828">

2. 팀원 각자 할당 작업 체크용 대쉬보드
<img width="1410" alt="스크린샷 2024-10-07 22 34 52" src="https://github.com/user-attachments/assets/e52c04ca-2ecd-471d-869a-6c9ccd9679a4">
