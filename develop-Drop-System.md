[drop 위키](https://github.com/SUST22Unity/HumanSurvival/wiki/%EC%A3%BC%EC%9D%B8%EA%B3%B5-%EA%B2%8C%EC%9E%84-%EC%8B%9C%EC%8A%A4%ED%85%9C#%EB%93%9C%EB%9E%8D-%EA%B8%B0%EB%8A%A5)   

## 파괴 가능한 오브젝트 구현


***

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