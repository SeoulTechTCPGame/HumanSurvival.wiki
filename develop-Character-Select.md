## Character Select

1. CharacterSelection.scene Hierachy에 Create Empty, 아래 처럼 설정   

![image](https://user-images.githubusercontent.com/69620036/224079666-578c9b28-5939-4217-a1f7-9c594a6758c8.png)   

2. Character 버튼에 On Click() 지정   

![image](https://user-images.githubusercontent.com/69620036/224078707-fbc2d38a-f95f-49a3-a651-dcd259ddf8d7.png)   

3. PlayerMovement.cs에  Awake 할때 애니메이터를 바꾸는 코드 추가

```cs
[PlayerMovement.cs]
private void Awake()
    {
       //애니메이터 파일 이름을 설정 ex> Animator/Heroknight
        string resourceName = "Animator/" + DataManager.instance.currentCharcter;
       //실행중에 에니메이터 바꾸기. Resources.Load()는 path의 파일을 load한다. Asset>Resource가 root 경로
        animator.runtimeAnimatorController = Resources.Load<RuntimeAnimatorController>(resourceName);
    }

[DataManager.cs]
public enum CharacterName
{
    Alchemist, Barbarian, Blademaster, Druid,FireMage, KnightHero, Necromancer
}
public class DataManager : MonoBehaviour
{
    public static DataManager instance;
    public CharacterName currentCharcter;
    private void Awake()
    {
        instance = this;
        DontDestroyOnLoad(gameObject);
    }   
}

[SelectCharacter.cs]
public class SelectCharacter : MonoBehaviour
{
    public CharacterName charname;
    public void OnClickCharacter()
    {
        DataManager.instance.currentCharcter=charname;
        Debug.Log(DataManager.instance.currentCharcter);
    }
}
```

