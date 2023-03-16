## 준비
- Boundary(무기가 화면 밖으로 나가면 삭제 경계선)
- ![image](https://user-images.githubusercontent.com/50050003/225333003-9f688990-98a9-420b-b5d0-90b8a801445e.png)

### 단검
* ![image](https://user-images.githubusercontent.com/50050003/224474090-6eade2ea-966b-480d-baff-8f9a1d727b4a.png)
* ![image](https://user-images.githubusercontent.com/50050003/224474099-f04dc126-2290-4759-82f0-d8b081b7513b.png)
* ![image](https://user-images.githubusercontent.com/50050003/224474125-26950d6f-7811-47f5-9c6e-4cde67b376b3.png)

### 진화 단검
* ![image](https://user-images.githubusercontent.com/50050003/224474136-21e8e47a-f68b-4c34-a296-76aa9f7118d6.png)
* ![image](https://user-images.githubusercontent.com/50050003/224474146-eb061658-3b77-4560-90b1-e61dfc0b5932.png)
* ![image](https://user-images.githubusercontent.com/50050003/224474157-54b0866c-4f33-4043-96eb-2ea9a5d125b7.png)

## 스크립트
- GameManager
<pre>
<code>
    public int[] killCount = { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 };   // Whip, MagicWand, Knife, Axe, Cross, KingBible, FireWand, Garlic, SantaWater, Peachone, EbonyWings, Runetracer, LightningRing
</code>
</pre>
- Weapon
<pre>
<code>
    private void OnTriggerExit2D(Collider2D col)
    {
        if (col.gameObject.tag == "Boundary")
        {
            Destroy(this.gameObject);
        }
    }
</code>
</pre>
-PlayerMovement
<pre>
<code>
    Vector2 preMovement; //이전 이동 방향 벡터 가져오기
    void Update(){
...
        if (movement != Vector2.zero)
        {
            preMovement = movement;
        }
    }
    public Vector2 PreMovement { get { return preMovement; } }

</code>
</pre>
- Knife
<pre>
<code>
public class Knife : MonoBehaviour
{
    float timer = 0;
    bool useKnife = false;
    Vector3 knifeTransform;
    int touch = 0;
     void Update()
    {
        if (!useKnife) return;  //knife 사용 안할 때 Update를 안 함
        transform.position += knifeTransform * GameManager.instance.character.GetComponent<Character>().Weapons[GameManager.instance.character.GetComponent<Character>().TransWeaponIndex[2]].WeaponTotalStats[((int)Enums.WeaponStat.ProjectileSpeed)] * Time.deltaTime;
        if(touch == 3)   //관통 계수
        {
            Destroy(this.gameObject);
        }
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
                newobs.transform.parent = GameObject.Find("SkillFiringSystem").transform;
                newobs.transform.position = GameManager.instance.player.transform.position; //시작 위치
                newobs.GetComponent<Knife>().knifeTransform = setDirection(newobs);
                newobs.GetComponent<Knife>().useKnife = true;
            }
            timer = 0;
        }
    }
    private void OnTriggerEnter2D(Collider2D collision)
    {
        if(collision.gameObject.tag == "Monster")
        {
            touch++;
        }
    }
    private Vector3 setDirection(GameObject obj) {
        //칼날 방향
        if (GameManager.instance.player.Movement.x > 0)
        {
            obj.GetComponent<SpriteRenderer>().flipY = true;
            if (GameManager.instance.player.Movement.y > 0) { obj.GetComponent<Transform>().rotation = Quaternion.Euler(0, 0, 135); }
            else if (GameManager.instance.player.Movement.y < 0) { obj.GetComponent<Transform>().rotation = Quaternion.Euler(0, 0, 45); }
            else { obj.GetComponent<Transform>().rotation = Quaternion.Euler(0, 0, 90); }
        }
        else if (GameManager.instance.player.Movement.x < 0)
        {
            obj.GetComponent<SpriteRenderer>().flipY = false;
            if (GameManager.instance.player.Movement.y > 0) { obj.GetComponent<Transform>().rotation = Quaternion.Euler(0, 0, 45); }
            else if (GameManager.instance.player.Movement.y < 0) { obj.GetComponent<Transform>().rotation = Quaternion.Euler(0, 0, 135); }
            else { obj.GetComponent<Transform>().rotation = Quaternion.Euler(0, 0, 90); }
        }
        else
        {
            if (GameManager.instance.player.Movement.y > 0) { obj.GetComponent<Transform>().rotation = Quaternion.Euler(0, 0, 0); }
            else if (GameManager.instance.player.Movement.y < 0) { obj.GetComponent<Transform>().rotation = Quaternion.Euler(0, 0, 180); }
            else { obj.GetComponent<Transform>().rotation = Quaternion.Euler(GameManager.instance.player.PreMovement); }
        }
        //이동 방향을 가져옴
        if (GameManager.instance.player.PreMovement == Vector2.zero){ obj.GetComponent<SpriteRenderer>().flipY = true; return Vector3.right;}
        else if (GameManager.instance.player.Movement == Vector2.zero & GameManager.instance.player.PreMovement != Vector2.zero) { return GameManager.instance.player.PreMovement;}
        else { return GameManager.instance.player.Movement; }
    }
</code>
</pre>
## 참고 자료
- [setParent와 parent의 차이](https://answers.unity.com/questions/1153512/transformparent-vs-transformsetparent.html)