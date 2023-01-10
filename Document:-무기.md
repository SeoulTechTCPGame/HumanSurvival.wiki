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

## 3. 단검
### 인 게임 스크린샷

![Image](https://user-images.githubusercontent.com/49236828/210510108-6c2c65f4-3cf8-4af6-9c81-9cf491febe71.png)

### 무기 특징

주인공이 가고 있는 방향으로 직선 투사체를 던지는 무기

### 기본 수치

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-15630397-7fff-ca1c-fe55-ca2ff0ab6307"><div dir="ltr" style="margin-left:0pt;" align="left">

_레벨 1기준_
무기 이름 | 단검
-- | --
공격력 | 6.5
쿨타임 | 1
투사체 속도 |   
지속 시간 | X
투사체 수 | 1
투사체 수 제한 | 70
관통 수 | 1
희귀도 | 100


</div></b><!--EndFragment-->
</body>
</html>

### 경로 및 범위

#### 시작 점

![Image](https://user-images.githubusercontent.com/49236828/210511194-01cb32f3-23cb-4bd1-9ac3-78c5d6efa789.png)

주인공 위치를 기준으로 주인공 만한 사이즈의 범위 내에서 임의로 시작 점이 선정된다.

#### 방향

발사 시점에 주인공이 가고 있는 방향으로 발사된다. 멈춘다면 마지막으로 가고 있던 방향으로 발사한다.

![Image](https://user-images.githubusercontent.com/49236828/210511785-1194a965-34d0-4bda-ba98-913019631057.png)


### 발사 특징

쿨타임마다 발사된다.

다수의 투사체를 발사할때 투사체마다 매우 짧은 주기로 하나씩 발사된다.


### 그래픽

![Image](https://user-images.githubusercontent.com/49236828/210952344-d68faebf-e516-4bef-aff1-f462231aa3e0.png)

단검 투사체 이미지는 주인공이 바라본 방향으로 정렬된다.

단검 뒤로 **같은 이미지**, 다른 색의 궤적 효과가 있다.

### 레벨업 

정면 방향으로 빠르게 던진다.
- Lv.1 : 무기 획득
- Lv.2 : 발사체 1개 추가
- Lv.3 : 발사체 1개 추가 및 기본 데미지 5 증가
- Lv.4 : 발사체 1개 추가
- Lv.5 : 적 1마리 관통
- Lv.6 : 발사체 1개 추가
- Lv.7 : 발사체 1개 추가 및 기본 데미지 5 증가
- Lv.8 : 적 1마리 관통

## 4. 도끼

### 인 게임 스크린샷


![Image](https://user-images.githubusercontent.com/49236828/210521822-5799186b-e961-47d6-93a7-5a927e7874f1.png)


### 무기 특징

 중력을 받아 떨어지는 도끼 투사체를 캐릭터 머리 위쪽으로 던져 공격 

### 기본 수치

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-15630397-7fff-ca1c-fe55-ca2ff0ab6307"><div dir="ltr" style="margin-left:0pt;" align="left">

_레벨 1기준_
무기 이름 |  도끼
-- | --
공격력 | 20
쿨타임 | 4
투사체 속도 |   
지속 시간 | X
투사체 수 | 1
투사체 수 제한 | 70
관통 수 | 3
희귀도 | 100


</div></b><!--EndFragment-->
</body>
</html>

### 발사 특징

도끼는 쿨타임 마다 발사한다.

도끼의 발사체 수가 다수일 경우 짧은 주기로 하나씩 발사한다.



### 경로 및 범위

#### 발사 방향

다음은 도끼 개수별 발사 방향이다.

![Image](https://user-images.githubusercontent.com/49236828/210525678-a15e5264-9da9-4053-9576-f6d43aa34aa9.png)



![Image](https://user-images.githubusercontent.com/49236828/210525683-6b62a01e-a1f2-41c8-a422-41e19932440e.png)



![Image](https://user-images.githubusercontent.com/49236828/210525695-378df8fe-7470-42e2-b1ce-88577161900a.png)

이런 식으로 캐릭터 **머리 위쪽**과 바라보는 **좌우 방향** 사이의 **90도 내 범위**로 도끼를 던진다.

수직 방향은 항상 던지고, 그 외 남는 도끼들은 같은 각 간격으로 던진다.

발사 순서는 수직 방향이 첫 번째이고 그와 가까운 방향이 두 번째고 그 다음이 세 번째, 이런 식으로 수직 방향 부터 좌우 방향까지 순서대로 던진다.
 
**도끼를 던지는 세기에 공격 속도가 영향을 미친다.**

![Image](https://user-images.githubusercontent.com/49236828/210526569-e7c359c2-322a-45da-b9f9-192a37370705.png)


#### 투사체 외력

투사체는 중력에 영향을 받는다. 

그래서 처음엔 위쪽 방향으로 던졌지만 아래쪽으로 중력에 따라 떨어진다.

추가적으로 도끼는 캐릭터의 공격 속도 스탯의 영향을 받아 빠르게 쏘아질 수 있다.



### 그래픽

또한 도끼는 **회전 운동**을 한다.

    캐릭터의 좌우방향이 '우' 일때
    => 시계방향
    캐릭터의 좌우방향이 '좌'일때
    => 반시계 방향

![Image](https://user-images.githubusercontent.com/49236828/210952634-20f4ca2c-44a1-474d-a169-2527d0c04fc7.png)

도끼의 잔상 궤적이 남는다.

### 레벨업 
- Lv.1 : 무기 획득
- Lv.2 : 발사체 1개 추가
- Lv.3 : 기본 데미지 20 증가
- Lv.4 : 적 2마리 관통
- Lv.5 : 발사체 1개 추가
- Lv.6 : 기본 데미지 20 증가
- Lv.7 : 적 2마리 관통
- Lv.8 : 기본 데미지 20 증가

## 5. 십자가

### 인 게임 스크린샷


![Image](https://user-images.githubusercontent.com/49236828/210930254-649a00e6-2e0a-4ba7-aa7f-f459698b23f6.png)

![Image](https://user-images.githubusercontent.com/49236828/210930278-5dae6333-50e5-4257-bedb-7f6de859ab23.png)


### 무기 특징

부메랑처럼 앞으로 날아갔다 뒤로 돌아오는 궤적을 가진 무기


### 기본 수치

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-15630397-7fff-ca1c-fe55-ca2ff0ab6307"><div dir="ltr" style="margin-left:0pt;" align="left">

_레벨 1기준_
무기 이름 | 십자가
-- | --
공격력 | 5
쿨타임 | 2
투사체 속도 |  
지속 시간 | X
투사체 수 | 1
투사체 수 제한 | 30
관통 수 | INF
희귀도 | 80


</div></b><!--EndFragment-->
</body>
</html>

### 경로 및 범위

이름은 십자가 이지만 사실상 **부메랑**과 같은 궤적을 가지고 있는 무기이다.

처음 시작할 땐 적을 향해 날라가지만 점점 그 반대 방향으로 날아간다.

**시작 속도 에 반대**되는 방향으로 **등가속도 운동**하는 방식이다.

![Image](https://user-images.githubusercontent.com/49236828/210931904-aa1906c3-0832-4f8f-b0e6-a2ceee46d13c.png)

십자가의 **시작 속도**와 **가속도**는 캐릭터의 **투사체 속도**에 영향을 받는다.

    시작속도 = 기본 시작 속도 * ( 1 + 투사체 속도 / 100)
    
    가속도 = 기본 가속도 * ( 1 + 투사체 속도 / 100)

즉, 시작

### 발사 특징

#### 발사 주기

쿨타임 마다 발사된다.

다수의 투사체일 경우 매우 짧은 주기로 하나씩 발사된다.


#### 발사 방향

**캐릭터 위치**를 시작 점으로 하고 **가장 가까운 적**의 위치를 끝 점으로 한 벡터 방향이 발사 방향이다.

발사 방향은 매 발사마다 수정한다.


#### 발사 시작 위치

캐릭터 중심 원의 영역 중 임의의 한 점이 시작 위치이다.

### 그래픽

#### 십자가 회전

십자가 투사체는 같은 속도로 자전한다.

#### 궤적


![Image](https://user-images.githubusercontent.com/49236828/210953247-294251c3-2ef5-40ee-a574-36aceb60a187.png)


십자가 투사체가 지나온 경로에 십자가 잔상이 3개 정도가 본 투사체를 추적한다.

**거리** 별로 **투명도**가 다르다.

멀어질수록 투명함


### 레벨업 
1.  무기 획득
2.  기본 데미지 10 증가
3.  무기 속도 25% 증가 및 범위 10% 증가
4. 발사체 1개 추가
5.  기본 데미지 10 증가
6. 무기 속도 25% 증가 및 범위 10% 증가
7.  발사체 1개 추가
8.  기본 데미지 10 증가

## 6. 성서

### 인 게임 스크린샷

![Image](https://user-images.githubusercontent.com/49236828/210943892-8f119f44-e21c-4039-b44c-92cb8893f821.png)

### 무기 특징

캐릭터 주위를 공전하는 투사체이다.

### 기본 수치

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-15630397-7fff-ca1c-fe55-ca2ff0ab6307"><div dir="ltr" style="margin-left:0pt;" align="left">

_레벨 1기준_
무기 이름 | 성서

-- | --
공격력 | 10
쿨타임 | 3
투사체 속도 |  
지속 시간 | 3
투사체 수 | 1
투사체 수 제한 | 50
관통 수 | INF
희귀도 | 80


</div></b><!--EndFragment-->
</body>
</html>

### 경로 및 범위


![Image](https://user-images.githubusercontent.com/49236828/210943876-0947064c-50e9-496e-84b1-72b3619622a1.png)

같은 속도로 플레이어 주위를 일정 거리를 두고 **공전**한다.

속도는 캐릭터의 **투사체 속도**의 영향을 받아 빨라질 수 있다.

    공전 속도 = 기본 공전 속도 * ( 1 + 투사체 속도 / 100 )


### 발사 특징

쿨타임 마다 발사된다.

발사될 때 **한번에 모든 투사체가 일정한 간격으로 원 둘레에 배치**된다.


### 그래픽 효과

발사될 땐 성경 이미지는 굉장히 작았다가 점점 원래의 크기로 커진다.

최종 크기보다 살짝 커지고 다시 원래 크기로 살짝 작아진다.

![Image](https://user-images.githubusercontent.com/49236828/210945736-8f5041f9-dc7f-43b8-b4ce-f50a9c2a8e92.png)


성경이 시전 중일 때 성경 방향의 반대 방향으로 페이지가 날린다.

이 페이지는 투명해지면서 사라진다.

![Image](https://user-images.githubusercontent.com/49236828/210946100-528d4acd-0d72-4c67-9261-2feb8fc1a1a8.png)

### 레벨업 


캐릭터 중심으로 원형 궤도를 돈다.

1. 무기 획득
2. 발사체 1개 추가
3. 무기 속도 30% 증가 및 범위 25% 증가
4. 지속 시간 0.5초 증가 및 기본 데미지 10 증가
5. 발사체 1개 추가
6. 무기 속도 30% 증가 및 범위 25% 증가
7. 지속 시간 0.5초 증가 및 기본 데미지 10 증가
8. 발사체 1개 추가

## 7. 불지팡이


## 8. 마늘
## 9. 성수
## 10. 흰 비둘기
## 11. 검은 비둘기
## 12. 룬 트레이서
## 13. 번개반지

