## 준비
### 단검
* ![image](https://user-images.githubusercontent.com/50050003/224474090-6eade2ea-966b-480d-baff-8f9a1d727b4a.png)
* ![image](https://user-images.githubusercontent.com/50050003/224474099-f04dc126-2290-4759-82f0-d8b081b7513b.png)
* ![image](https://user-images.githubusercontent.com/50050003/224474125-26950d6f-7811-47f5-9c6e-4cde67b376b3.png)

### 진화 단검
* ![image](https://user-images.githubusercontent.com/50050003/224474136-21e8e47a-f68b-4c34-a296-76aa9f7118d6.png)
* ![image](https://user-images.githubusercontent.com/50050003/224474146-eb061658-3b77-4560-90b1-e61dfc0b5932.png)
* ![image](https://user-images.githubusercontent.com/50050003/224474157-54b0866c-4f33-4043-96eb-2ea9a5d125b7.png)

## 스크립트
<pre>
<code>
public class Knife : MonoBehaviour
{
    float timer = 0;
    bool useKnife = false;
    Vector3 knifeTransform;
     void Update()
    {
        if (!useKnife) return;  //knife 사용 안할 때 Update를 안 함
        transform.position += knifeTransform * GameManager.instance.character.GetComponent<Character>().Weapons[GameManager.instance.character.GetComponent<Character>().TransWeaponIndex[2]].WeaponTotalStats[((int)Enums.WeaponStat.ProjectileSpeed)] * Time.deltaTime;
    }

    //ToDo: totalAttackRange 적용하기
    public void FireKnife(GameObject objPre)
    {
        timer += Time.deltaTime;
        if (timer > objPre.GetComponent<Weapon>().WeaponTotalStats[((int)Enums.WeaponStat.Cooldown)])
        {
            for (int i = 0; i < objPre.GetComponent<Weapon>().WeaponTotalStats[((int)Enums.WeaponStat.Amount)]; i++)
            {
                GameObject newobs = Instantiate(objPre);   //skillFiringSystem에서 프리팹 가져오기
                newobs.transform.parent = GameObject.Find("SkillFiringSystem").transform;   //SkillFiringSystem을 부모로 지정하여 프리팹들이 SkillFiringSystem에 관리가 됨
                newobs.transform.position = GameManager.instance.player.transform.position; //시작 위치
                newobs.GetComponent<Knife>().knifeTransform = setDirection(newobs);
                newobs.GetComponent<Knife>().useKnife = true;  //true일 경우 Update 실행
                //무기가 몬스터와 충돌이 일어나거나, 화면 밖으로 나가면 삭제 + 관통
            }
            timer = 0;
        }
    }

    private Vector3 setDirection(GameObject obj) {   //무기 방향과 무기가 날라가는 방향 세팅
        if (GameManager.instance.player.Movement.x > 0)
        {
            obj.GetComponent<Transform>().localScale = new Vector3(2, -2, 1);
            return Vector3.right;
        }
        else if (GameManager.instance.player.Movement.x < 0)
        {
            obj.GetComponent<Transform>().localScale = new Vector3(2, 2, 1);
            return Vector3.left;
        }
        if (GameManager.instance.player.Movement.y > 0)
        {
            obj.GetComponent<Transform>().rotation = Quaternion.Euler(0, 0, 0);
            return Vector3.up;
        }
        else if (GameManager.instance.player.Movement.y < 0)
        {
            obj.GetComponent<Transform>().rotation = Quaternion.Euler(0, 0, 180);
            return Vector3.down;
        }
        else
        {
            return Vector3.zero;    //캐릭터가 안 움직일 경우
        }
    }
}
</code>
</pre>
## 참고 자료
- [setParent와 parent의 차이](https://answers.unity.com/questions/1153512/transformparent-vs-transformsetparent.html)