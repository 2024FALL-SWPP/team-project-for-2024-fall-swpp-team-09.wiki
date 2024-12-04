## 스프린트 계획 회의 보고서

1. 스프린트 백로그 및 태스크 선정 이유
    1. 블렌더 모델링
        1. 기존에 Sprint1 태스크로 계획했으나 Sprint2로 이동한 태스크 포함
            1. 창문에 사람이 비치는 이상현상 구현
            2. 길어지는 강의실 추가 모델링
            3. 디폴트 강의실 신에 학생 위치시키기
    2. Unity 개발
        1. 이번 Sprint2 기간 내에 Unity 개발을 끝낼 계획
        2. Specific Anomaly Manager 개발 및 전체 총괄 Script 개발 진행
        3. Sprint3에 우선순위를 미뤄둔 Difficulty 개발을 추가 개발하고 Testing을 진행할 예정이기 때문에 다음과 같이 태스크 할당
2. 개인별 가용시간 체크 및 테스크 할당 표

[[Sprint2 담당자별 분배](https://www.notion.so/Sprint2-1363c5a67c1980ca8f0ddf2935303a02?pvs=21)](https://www.notion.so/Sprint2-1363c5a67c1980ca8f0ddf2935303a02?pvs=21) 

## 박동호

### 11/6 ~ 11/8

1. PlayerController 개발 ⇒ 완료
    1. Driver : 박동호
    2. Navigator : 박상윤
2. 빈 강의실 화면 Scene에 학생 채워넣기 (for 디폴트 scene) (11/6 ~ 11/8)⇒ 완료
    1. Driver : 박동호
    2. Navigator : 박상윤
3. GameManager 개발 (게임 총괄 manager) (11/6 ~ 11/8)⇒ 완료
    1. Scene 전환의 방법으로 개발해보는 것으로 
    2. 시간을 보낼지 말지 (스테이지 통과 여부)
    3. 게임 엔딩 여부
    4. 몇시인지 관리
    5. Driver : 박동호
    6. Navigator : 박상윤

### 11/9 ~ 11/11

1. InteractiveController 개발 (상호작용 총괄 manager) (11/9 ~ 11/11)⇒ 완료
    1. 커서 띄울지 말지 결정
    2. 방향을 감지
    3. 상호작용 키 클릭, 버튼 총괄 → 이상현상 매니저에게 클릭 플래그 전달 → 클리어 여부를 총괄 Gamemanager로 전달
    4. 상호작용 성공하고 플레이어가 자리로 돌아갔을 때 노트북과 상호작용 후 잠에 드는
    5. 자기자리 노트북 오브젝트에 태그를 걸어서 → 얘랑 상호작용하면 잠에 들게
    6. Driver : 박동호
    7. Navigator : 박상윤
2. Anomaly4Manager - 노트북 여러개 (ID : 4) manager 구현 (11/9 ~ 11/11)
    1. Driver : 박동호
    2. Navigator : 박상윤

### 11/12 ~ 11/14

1. Anomaly5Manager - 틈새녀 (ID : 5) scene 구현 (11/12 ~11/14)⇒ 완료
    1. Driver : 박동호
    2. Navigator : 박상윤
2. Anomaly7Manager - 러시안 룰렛 (ID : 7) scene 구현 (11/12 ~11/14)⇒ 완료
    1. Driver : 박동호
    2. Navigator : 박상윤

### 11/15 ~ 11/17

1. Anomaly9Manager - 노래방 (ID : 9) scene 구현 (11/15 ~ 11/17)⇒ 완료
    1. Driver : 박동호
    2. Navigator : 박상윤
2. Anomaly14Manager - 월리 찾기 (ID : 14) scene 구현 (11/15 ~ 11/17)
    1. Driver : 박동호
    2. Navigator : 박상윤

### 11/18 ~ 11/19

1. Anomaly25Manager - 무중력 (ID : 25) scene 구현 (11/18 ~ 11/19)⇒ 완료
    1. Driver : 박동호
    2. Navigator : 박상윤
2. Anomaly26Manager - 불이야 (ID : 26) scene 구현 (11/18 ~ 11/19)⇒ 완료
    1. Driver : 박동호
    2. Navigator : 박상윤

## 박상윤

### 11/6 ~ 11/8

1. AnomalyManager 개발 (이상현상 총괄 manager) (11/6 ~ 11/8)
    1. 이상현상 리스트업
        1. 연속 X
        2. 중복은 가능
        3. 틀리고 스테이지1으로 돌아간 경우 초기화
    2. 이상현상이 있는 스테이지인지 아닌지
    3. 이상현상 매니저가 prefab을 들고 있다가 여기서 instantiate
    4. Driver : 박상윤
    5. *Navigator : 박동호*
2. Anomaly3Manager - 머리 없는 학생 (ID : 3) scene 구현 (11/6 ~ 11/8)
    1. Driver : 박상윤
    2. Navigator : 박동호

### 11/9 ~ 11/11

1. Anomaly8Manager - 고장난 마이크 (ID : 8) scene 구현 (11/9 ~ 11/11)
    1. Driver : 박상윤
    2. Navigator : 박동호
2. Anomaly10Manager - 이상한 바닥 모양 (ID : 10) scene 구현 (11/9 ~ 11/11)
    1. Driver : 박상윤
    2. Navigator : 박동호

### 11/12 ~ 11/14

1. Anomaly11Manager - 열린 강의실 문 (ID : 11) scene 구현 (11/12 ~11/14)
    1. Driver : 박상윤
    2. Navigator : 박동호
2. Anomaly12Manager - 위치가 다른 조명 (ID : 12) scene 구현 (11/12 ~11/14)
    1. Driver : 박상윤
    2. Navigator : 박동호

### 11/15 ~ 11/17

1. Anomaly13Manager - 플레이어를 쳐다보는 한 학생  (ID : 13) scene 구현 (11/15 ~ 11/17)
    1. Driver : 박상윤
    2. Navigator : 박동호
2. Anomaly21Manager - 유니티 아이콘을 들고 쫓아오는 교수님 (ID : 21) scene 구현 (11/15 ~ 11/17)
    1. Driver : 박상윤
    2. Navigator : 박동호
3. UIManager script - 유니티 로딩화면 구현 (이상현상 ID : 21) (11/15 ~ 11/17)
    1. Driver : 박상윤
    2. Navigator : 박동호

### 11/18 ~ 11/19

1. Anomaly24Manager - 루시드 드림 (ID : 24) scene 구현 (11/18 ~ 11/19)
    1. Driver : 박상윤
    2. Navigator : 박동호
2. Anomaly27Manager - 디폴트 씬의 시계 점점 커짐 (ID : 27) scene 구현 (11/18 ~ 11/19)
    1. Driver : 박상윤
    2. Navigator : 박동호

## 서지희

### 11/6 ~ 11/8

1. ~~DefaultManager 개발 (표준 스테이지 manager) (11/6 ~ 11/8)~~
    1. ~~(Default Manager - 이상현상이 없는 스테이지를 구현하는) = prefab~~
    2. ~~Driver : 서지희~~
    3. ~~Navigator : 신채환~~
2. ClockController 개발 (시계 관련 Script) (11/6 ~ 11/8)
    1. 게임매니저한테 시간을 받아와서 시간 조정
    2. Driver : 서지희
    3. Navigator : 신채환
3. Anomaly15Manager - 에어컨 거미 (ID : 15) scene 구현 (11/6 ~ 11/8)
    1. Driver : 서지희
    2. Navigator : 신채환

### 11/9 ~ 11/11

1. Anomaly16Manager - 소개원실 벽 빨간 선 (ID : 16) scene 구현 (11/9 ~ 11/11)
    1. Driver : 서지희
    2. Navigator : 신채환

### 11/12 ~ 11/14

1. Anomaly17Manager - 마이크 전선 스파크 (ID : 17) scene 구현 (11/12 ~11/14)
    1. Driver : 서지희
    2. Navigator : 신채환
2. Anomaly22Manager - 바닥 타일이 하나둘씩 없어짐 (ID : 22) scene 구현 (11/12 ~11/14)
    1. Driver : 서지희
    2. Navigator : 신채환

### 11/15 ~ 11/17

1. Anomaly28Manager - 기울어지는 교실 (ID : 28) scene 구현 (11/15 ~ 11/17)
    1. Driver : 서지희
    2. Navigator : 신채환
2. Anomaly29Manager - 바나나로 동물 맞히기 (ID : 29) scene 구현 (11/15 ~ 11/17)
    1. Driver : 서지희
    2. Navigator : 신채환

### 11/18 ~ 11/19

1. Anomaly30Manager - 폭풍우치는 날씨 (ID : 30) scene 구현 (11/18 ~ 11/19)
    1. Driver : 서지희
    2. Navigator : 신채환
    

## 신채환

### 11/6 ~ 11/8

1. 강의실 추가 모델링 (11/6 ~ 11/8)
    1. 바닥 타일 + 왼쪽 오른쪽 벽은 추가
    2. 뒷벽을 따로 분리해놓고 뒷벽이 앞으로 오는 방식
    3. Driver : 신채환
    4. Navigator : 서지희
2. 창문 Anomaly 추가 모델링 (11/6 ~ 11/8)
    1. 비치는 게 가능한지 테스트 → 유니티에 큐브 데려와서 비치는지 개인 테스트 진행
    2. 애니메이션 구현은 하지 않는다
    3. 비틀어진 플레이어 얼굴 모델링
    4. Driver : 신채환
    5. Navigator : 서지희
    

### 11/9 ~ 11/11

1. ~~SleepController 개발 (11/9 ~ 11/11)~~
    1. ~~잠에 드는~~ 
    2. ~~Driver : 신채환~~
    3. ~~Navigator : 서지희~~

### 11/12 ~ 11/14

1. Anomaly18Manager - 책상 3줄 늘어남 (ID : 18) scene 구현 (11/12 ~ 11/14)
    1. Driver : 신채환
    2. Navigator : 서지희
2. Anomaly20Manager - 창문에 비친 플레이어 얼굴 변화 (ID : 20) scene 구현 (11/12 ~ 11/14)
    1. Driver : 신채환
    2. Navigator : 서지희

### 11/15 ~ 11/17

1. Anomaly19Manager - 슬라이드 접근시 글자가 검게 녹아내림 (ID : 19) scene 구현 (11/15 ~ 11/17)
    1. Driver : 신채환
    2. Navigator : 서지희
2. Anomaly23Manager - 쫓아오는 귀신 (ID : 23) scene 구현 (11/18 ~ 11/19)
    1. Driver : 신채환
    2. Navigator : 서지희

### 11/18 ~ 11/19

1. Anomaly2Manager - 대각선 앞 학생의 노트북 모니터 (ID : 2) scene 구현 (11/18 ~11/19)
    1. Driver : 신채환
    2. Navigator : 서지희
2. Anomaly6Manager - The cake is lie (ID : 6) scene 구현 (11/18 ~11/19)
    1. Driver : 신채환
    2. Navigator : 서지희

1. Anomaly1Manager - 의자 위에 서 있는 학생 (ID : 1) 구현 (11/18 ~ 11/19)
    1. Driver : 신채환
    2. Navigator : 서지희