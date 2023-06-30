# 리팩토링 전 로직
* Icollectible 인터페이스 생성
```cs
public interface ICollectible
{
    void Collect();
}
```
* Scripts>PickUps> 에 수집 가능한 오브젝트 스크립트 작성, 위의 인터페이스 상속   
ex) 경험치 관련 스크립트
 ```cs
public class ExperiencePickUp : MonoBehaviour,ICollectible
{
    public int expGranted;

    public void Collect()
    {
        //스크립트 명으로 오브젝트 찾기
        Character character = FindObjectOfType<Character>();
        character.GetExp(expGranted);
        Destroy(gameObject);
    }
}
```
* 캐릭터에 수집 스크립트 추가

```cs
public class PlayerCollector : MonoBehaviour
{

    private void OnTriggerEnter2D(Collider2D col)
    {
        if (col.gameObject.TryGetComponent(out ICollectible collectible))
            collectible.Collect();
    }
}
```

***

## hp pickup
```cs
//[character.cs]
 public void RestoreHealth(float amount)
    {
        if(currentHealth< (int)Enums.Stat.MaxHealth)
        { 
            currentHealth += amount;
            if (currentHealth > (int)Enums.Stat.MaxHealth) currentHealth = (int)Enums.Stat.MaxHealth;

        }
       
    }
```
## exp pickup
```cs
//[character.cs]
public void GetExp(int exp)
    {
        mExp += exp;
        while (mExp >= mMaxExp)
        {
            mExp -= mMaxExp;
            mMaxExp += Constants.DeltaExp;
            LevelUp();
        }
        Debug.Log(mExp);
    }
```

***

# 리팩토링 후 로직
1. 수집 범위 초기화.  반지름 = 기본*(1+자석스탯/100)
2. collectscope에 닿는 겜 오브젝트가 icollectible인지 확인
3. icollectible의 GravityToPlayer() 실행.플레이어한테 이동
4. 이동후 player의 collision에서 icollectible의 collect() 실행
