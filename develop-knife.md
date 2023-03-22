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
    public int[] killCount = { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 };
// Whip, MagicWand, Knife, Axe, Cross, KingBible, FireWand, Garlic, SantaWater, Peachone, EbonyWings, Runetracer, LightningRing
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
- EqupitmentData
<pre>
<code>
...
  public static int[] EvoWeaponNeedAccIndex;   //Spinach,Armor,HollowHeart,Pummarola,EmptyTome,Candelabrador,Bracer,Spellbinder,Duplicator,Wings,Attractorb,Clover,Crown,StoneMask,Tiragisu,Skull,SilverRing,GoldRing,MetaglioLeft,MetaglioRight,TorronaBox
    public static int[] EvoAccNeedWeaponIndex;    //Whip,MagicWand,Knife,Axe,Cross,KingBible,FireWand,Garlic,SantaWater,Peachone,EbonyWings,Runetracer,LightningRing
...
    public static void EvolutionPairData()
    {
        // 짝이 없는 무기, 악세서리의 경우는 -1로 초기화
        EvoWeaponNeedAccIndex = new int[13] {2,4,6,5,11,7,0,3,10,-1,-1,1,8};
        EvoAccNeedWeaponIndex = new int[21] { 6, 11, 0, 7, 1, 3, 2, 5, 12, -1, 8, 4, -1, -1, -1, -1, -1, -1, -1, -1, -1 };
    }
...
</code>
</pre>
- Weapon
<pre>
<code>
    private bool mEvolution = false;
...
    public bool isEvoluction()
    {
        bool evoluction = IsMaster();
        var characterTrans = GameManager.instance.player.GetComponent<Character>().TransAccessoryIndex;
        if (evoluction && (this.WeaponIndex == characterTrans[EquipmentData.EvoAccNeedWeaponIndex[this.WeaponIndex]]))
        {
            mEvolution = true;
            return mEvolution;
        }
        else { return mEvolution; }
    }
...
</code>
</pre>
- SkillfiringSystrem
<pre>
<code>
...
            case 2:     // Knife
                if (!weapon.isEvoluction()) {
                    GameManager.instance.player.GetComponent<Character>().Weapons[GameManager.instance.player.GetComponent<Character>().TransWeaponIndex[2]].GetComponent<Knife>().FireKnife(weaponPrefabs[2]);
                }
                else {
                    GameManager.instance.player.GetComponent<Character>().Weapons[GameManager.instance.player.GetComponent<Character>().TransWeaponIndex[2]].GetComponent<Knife>().FireKnife(evolutionWeaponPrefabs[2]);
                }
...
</code>
</pre>
- PlayerMovement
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
    int touch = 0;
    int touchLimit;
    void Update()
    {
        if (!useKnife) return;  //knife 사용 안할 때 Update를 안 함
        if(touchLimit <= touch)
        {
            Destroy(this.gameObject);
        }
    }
    public void FireKnife(GameObject objPre)
    {
        timer += Time.deltaTime;
        if (timer > objPre.GetComponent<Weapon>().WeaponTotalStats[((int)Enums.WeaponStat.Cooldown)])
        {
            for (int i = 0; i < objPre.GetComponent<Weapon>().WeaponTotalStats[((int)Enums.WeaponStat.Amount)]; i++)
            {
                GameObject newobs = Instantiate(objPre, GameObject.Find("SkillFiringSystem").transform);   //skillFiringSystem에서 프리팹 가져오기
                Vector3 spawnPosition = GameManager.instance.player.transform.position;
                if (i > 1) //여러 개 동시 발사 시 시작 위치를 다르게 설정
                {
                    spawnPosition.y -= ((int)objPre.GetComponent<Weapon>().WeaponTotalStats[((int)Enums.WeaponStat.Area)] * (i-1)) / 2;
                    spawnPosition.y += i * (int)objPre.GetComponent<Weapon>().WeaponTotalStats[((int)Enums.WeaponStat.Area)];
                }
                newobs.transform.position = spawnPosition; //시작 위치
                newobs.GetComponent<Knife>().useKnife = true;
                newobs.GetComponent<Knife>().touchLimit = (int)objPre.GetComponent<Weapon>().WeaponTotalStats[(int)Enums.WeaponStat.Piercing];
                Rigidbody2D rb = newobs.GetComponent<Rigidbody2D>();
                rb.velocity = setDirection(newobs) * newobs.GetComponent<Weapon>().WeaponTotalStats[(int)Enums.WeaponStat.ProjectileSpeed];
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
            else { obj.GetComponent<Transform>().rotation = Quaternion.FromToRotation(Vector3.up, GameManager.instance.player.PreMovement); }
        }
        //이동 방향을 가져옴
        if (GameManager.instance.player.PreMovement == Vector2.zero){ obj.GetComponent<SpriteRenderer>().flipY = true; return Vector3.right;}
        else if (GameManager.instance.player.Movement == Vector2.zero & GameManager.instance.player.PreMovement != Vector2.zero) { return GameManager.instance.player.PreMovement;}
        else { return GameManager.instance.player.Movement; }
    }
}
</code>
</pre>
## 참고 자료
- [setParent와 parent의 차이](https://answers.unity.com/questions/1153512/transformparent-vs-transformsetparent.html)