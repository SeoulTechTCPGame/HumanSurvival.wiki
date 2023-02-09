# 주인공 레벨업 기능 관리  
경험치 획득 -> 레벨업 발생시 시간 멈추고 스킬 선택화면 등장 -> 선택, 스킬 갱신 후 게임 재개  


## 목차
- [Summary](#Summary)
- [Stat](#Stat)
- [UpdateLuck](#UpdateLuck)


## Summary  
1. 레벨업  
- 경험치 획득 후 현재 maxExp 이상이면 현재 경험치를 초기화, maxExp에 dExp만큼 더해주기(선형 증가), 레벨업 함수 호출.  
2. 행운에 따른 선택지 개수 정하기  
- 기본 3개, luck에 따라 1개 추가 가능 (luck 수치 1당 1%, 100 이상이면 100%로 4개)  
3. 스킬/장신구를 뽑을 때 나뉘는 2가지 경우
- 스킬/장신구 소지 수가 각각 6개로 모두 꽉 차있고 모두 마스터 한 경우 -> 스킬/장신구 대신 체력, 돈을 고르는 선택지 제공
- 마스터한 장비들을 제외하고 뽑기
4. 뽑힌 장비 목록을 LevelUpUI에 넘겨주어 그 중 하나를 선택할 수 있게 하기 (develop - LevelUpUI 에서 계속)


## Stat  
![image](https://user-images.githubusercontent.com/86285421/215385535-cccb2826-db06-4177-8c56-d6345f321b93.png)  
![image](https://user-images.githubusercontent.com/86285421/215385556-7cb253ec-95b7-4b3c-9147-a400a13cccbc.png)  
stat들을 하나하나 변수로 관리하기는 힘드므로 int 배열에 넣어서 관리, 그냥 사용할 경우 index번호랑 스탯을 연결짓기 어려우므로 열거형을 이용하여 string <-> int 형변환 하듯이 사용해주었습니다.  


## UpdateLuck  
![image](https://user-images.githubusercontent.com/86285421/215043463-6588e82d-f44b-410c-8da2-90dce6eee499.png)  
현재 게임에서 luck 값이 변경될 시 weapon, passive 랜덤 뽑기에 쓰이는 확률값을 갱신해준다.


  
## 3  
  
  
## 4  


## reference  
[UI창을 제일 위로](https://onecoke.tistory.com/entry/Unity3D-World-Space-%EC%83%81%EC%9D%98-UI%EB%A5%BC-%ED%99%94%EB%A9%B4%EC%9D%98-%EA%B0%80%EC%9E%A5-%EC%9C%84%EC%97%90-%EA%B7%B8%EB%A6%AC%EA%B8%B0)  
[2차원 배열을 inspector창에서](https://dooding.tistory.com/23)  

  