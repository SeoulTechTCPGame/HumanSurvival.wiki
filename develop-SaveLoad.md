# 유저 게임 데이터의 저장과 불러오기를 관리  
  
TODO: 
  
## 목차  
- [json, DefaultUserData](#DefaultUserData.json)
- [UserDataManager](#UserDataManager)
  
  

## DefaultUserData.json  
Json은"dataName": value 형태로 이루어져있고 문자열은 ""으로 감싸주어야합니다.  
Json가 지원하는 자료형으로는 number(int, float), string, bool, object, array, null 등이 있습니다.  
![image](https://user-images.githubusercontent.com/86285421/224455683-5153e587-6ddc-40b2-a2df-fe4c8bbe3d15.png)  
Resources/GameData/DefaultUserData.json 파일  
```cs
public class UserData
{
    public int Gold;
    public int[] Options;
    public int[] PowerUps;
    public bool[] Achievements;
    public bool[] Collection;
    public bool[] UnlockStages;
}
```
Json에서 사용한 변수의 이름과 같이 이름들을 설정해주어야 뒤에 나올 JsonUtility.FromJson<UserData>(...)으로 파싱이 가능  




## UserDataManager  
```cs

```