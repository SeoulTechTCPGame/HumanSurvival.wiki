# 무기에 관한 문서 자료
## 1. 채찍
### 인 게임 스크린샷
![Image](https://user-images.githubusercontent.com/49236828/210503506-9fa2e083-1e50-4ff7-925a-1929c4fbb98d.png)
![Image](https://user-images.githubusercontent.com/49236828/210503642-efa112ca-9f8c-4c94-8279-650360c3713f.png)
### 무기 특징
주인공 좌, 우 방향을 타격하는 즉시 타격 무기
### 기본 수치

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-15630397-7fff-ca1c-fe55-ca2ff0ab6307"><div dir="ltr" style="margin-left:0pt;" align="left">

_레벨 1기준_
무기 이름 | 채찍
-- | --
공격력 | 10
쿨타임 | 1.35
투사체 속도 |  **X**
지속 시간 | **X**
투사체 수 | 1
투사체 수 제한 | 30
관통 수 | INF
희귀도 | 100


</div></b><!--EndFragment-->
</body>
</html>

### 경로 및 범위

![Image](https://user-images.githubusercontent.com/49236828/210507111-651ba1a0-8927-4540-9782-30b2a1550ba3.png)


주인공 기준 왼쪽과 오른쪽의 일정 범위만큼 적을 공격한다.


### 발사 특징

#### 발사 주기
쿨타임 마다 발사한다.

다수의 투사체가 발사될땐 짧은 주기로 이어서 발사된다.

#### 발사 시작점

처음엔 주인공 눈높이에서 투사체가 발사되다가 다수의 투사체가 연속으로 발사될수록 점점 위에 발사된다.


![Image](https://user-images.githubusercontent.com/49236828/210507976-10680e41-7e30-450d-9e58-36f33da09bca.png)


#### 발사 방향

채찍 공격 방향엔 특이한 특징이 하나 있는데,

채찍 발사 시점에 **주인공이 바라본 좌우 방향**을 기준으로 방향을 설정한다.

투사체가 1개라면 바라본 좌우 방향으로 발사된다.

_만약 **왼쪽**을 보면 **왼쪽**으로, **오른쪽**을 보면 **오른쪽**으로 발사_

투사체 1개가 아닌 2개 이상이라면, 주인공이 바라본 방향의 **양쪽을 돌아가면서** 타격한다.


예를 들어 채찍 투사체가 3개라 가정해보자.

|순서|방향|
|------|---|
|1|바라본 좌우 방향|
|2|바라본 좌우 방향의 반대|
|3|바라본 좌우 방향|

구체적으로 예를 들어 주인공이 왼쪽을 바라봤을 땐 다음과 같다

|순서|방향|
|------|---|
|1|<-|
|2|->|
|3|<-|

### 레벨업 
- Lv.1 : 무기 획득, 주인공 앞으로 수평으로 ?s 공격
- Lv.2 : 발사체 1개 증가, 주인공 뒤로도 수평으로 공격
- Lv.3 : 기본 데미지 5 증가
- Lv.4 : 기본 데미지 5 증가 및 공격 범위 10% 증가 
- Lv.5 : 기본 데미지 5 증가
- Lv.6 : 기본 데미지 5 증가 및 공격 범위 10% 증가 
- Lv.7 : 기본 데미지 5 증가
- Lv.8 : 기본 데미지 5 증가

## 2. 마법 지팡이

### 인 게임 스크린 샷

![Image](https://user-images.githubusercontent.com/49236828/210486243-f2d426f1-ecfd-4d52-8309-cdf754e5f9e1.png)

### 무기 특징

주변 적 자동 타겟팅, 직선 투사체 무기이다.


### 기본 수치

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-15630397-7fff-ca1c-fe55-ca2ff0ab6307"><div dir="ltr" style="margin-left:0pt;" align="left">

무기 이름 | 마법 지팡이 LV 1
-- | --
공격력 | 10
쿨타임 | 1.2
투사체 속도 | 
지속 시간 | **X**
투사체 수 | 1
투사체 수 제한 | 60
관통 수 | 1
희귀도 | 100


</div></b><!--EndFragment-->
</body>
</html>

### 경로 및 범위

#### 시작 방향 & 경로

![Image](https://user-images.githubusercontent.com/49236828/210492316-0168fc0b-8ada-4909-bc5b-29f21343b4dd.png)

![Image](https://user-images.githubusercontent.com/49236828/210492757-561c7408-90a2-4c24-9e4d-d6cb857103ca.png)

마법 지팡이는 **주인공 위치**를 기준으로 하고 **가장 가까운 적**을 끝 점으로 한 방향으로 쏜다.

마법 지팡이 투사체는 처음 발사된 방향으로 소멸할 때까지 계속 나아간다.

### 발사 특징

쿨타임 마다 발사하는데 다수를 발사할 땐 0.1초 정도의 매우 짧은 주기로 이어서 발사한다.

### 그래픽

![Image](https://user-images.githubusercontent.com/49236828/210950789-ec63944b-ef57-4569-95d8-d1404fb9fd61.png)

투사체 궤적을 남긴다.

투명해지며 사라지는 파티클로 표현된 것 같다.

![Image](https://user-images.githubusercontent.com/49236828/210951429-98ae6997-c95b-4280-a5e4-ee0eaf12fa1d.png)

아마 이런 모양??

### 레벨업 
- Lv.1 : 무기 획득
- Lv.2 : 발사체 1개 추가
- Lv.3 : 쿨타임 0.2초 감소
- Lv.4 : 발사체 1개 추가
- Lv.5 : 기본 데미지 10 증가
- Lv.6 : 발사체 1개 추가
- Lv.7 : 적 1마리 관통
- Lv.8 : 기본 데미지 10 증가