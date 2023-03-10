## 파괴 가능한 오브젝트 구현
1. 오브젝트 생성   
[오성혁 develop-Tile](https://github.com/SUST22Unity/HumanSurvival/wiki/develop-Tile#%ED%8C%8C%EA%B4%B4-%EA%B0%80%EB%8A%A5-%EC%98%A4%EB%B8%8C%EC%A0%9D%ED%8A%B8) 참고
2. 프리펩에 DestructibleObject.cs와 DropSystem.cs 추가.   
예시로 아래는 체력템을 50%확률로 드랍하고, 코인을 50% 확률로 드랍.
![image](https://user-images.githubusercontent.com/69620036/224262175-5b7ae932-dbe7-4af5-afa6-275795282c2c.png)

3. 파괴가능한 오브젝트는 IDamageable 상속=> TakeDamage 함수 오버라이딩.
```cs
public class DestructibleObject : MonoBehaviour,IDamageable
{

   public void TakeDamage(float damage)
    {
        Destroy(gameObject);
    }

}
```
## 드롭 시스템 구현
### 세팅사항
* PoolMangager의 적 Prefabs에 DropSystem.cs 컴포넌트 추가
* 몬스터 마다 경험치 Drops 설정   

![image](https://user-images.githubusercontent.com/69620036/224252897-3268e8a1-1a3d-4a00-bf6a-a35204aef2d9.png)

### 로직:
1. 적 object가 destroy되면 0~100중 랜덤하게 수 생성
2. randomNumber가 Drops의  dropRate보다 낮으면 드롭가능 리스트에 추가
ex) exp를 90%로 드롭하는데 randomNumber가 30이 나왔다=> 경험치 드롭할 수 있다.
3. 드롭 가능 리스트는(posibleDrops) 드롭할 수 있는 아이템이 여러개일 때 사용.
ex) 횃불을 파괴 후 나올 수 있는 아이템은 치킨, 코인 등 여러개이다.
4. posibleDrops에서 랜덤하게 드롭할 아이템 선택
5. 생성
``` cs
public class DropSystem : MonoBehaviour
{
    [System.Serializable]
    public class Drops
    {
        public string name;
        public GameObject itemPrefabs;
        public float dropRate;
    }
    public List<Drops> drops;
     void OnDestroy()
    {
        //로직 1. 적이 죽으면 랜덤 넘버 생성(아이템 확률)
        float randomNumber = UnityEngine.Random.Range(0f, 100f);

        //로직 3.
        List<Drops> posibleDrops = new List<Drops>();
        foreach(Drops rate in drops)
        {   
            //로직 2
            if (randomNumber <= rate.dropRate) posibleDrops.Add(rate);
        }       
        //drop possible 인지 확인
        if (posibleDrops.Count > 0)
        {   
            //로직 4.
            Drops drops = posibleDrops[UnityEngine.Random.Range(0, posibleDrops.Count)];
            Instantiate(drops.itemPrefabs, transform.position, Quaternion.identity);
        }
        
    }

```