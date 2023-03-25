## 준비
- 프리팹
  - ![image](https://user-images.githubusercontent.com/50050003/227714353-f0879783-460c-4e91-abbe-08837b33baf9.png)
  - ![image](https://user-images.githubusercontent.com/50050003/227714364-cf752967-546a-4e17-a571-24c0d90468a0.png)
  - ![image](https://user-images.githubusercontent.com/50050003/227714369-4063e944-d9f7-4afd-9229-b2bcd1a308b7.png)
- 애니메이션 
  - 발사 모션(bolt1, bolt2, bolt3, bolt4)
  - 임팩트(Hit-1-1,Hit-1-2,Hit-1-3,Hit-1-4,Hit-1-5)
  - ![image](https://user-images.githubusercontent.com/50050003/227714411-c9f58bcb-4f11-4512-927f-6962d98841e4.png)

## 스크립트
- SkillfiringSystem.cs
<pre>
<code>
...
            case 1:     // MagicWand
                if (!weapon.isEvoluction())
                {
                    weapon.GetComponent<MagicWand>().FireMagicWand(weaponPrefabs[1]);
                }
                else
                {
                    weapon.GetComponent<MagicWand>().FireMagicWand(evolutionWeaponPrefabs[1]);
                }
...
</code>
</pre>
- MagicWand.cs
<pre>
<code>
public class MagicWand : MonoBehaviour
{
    [SerializeField] Animator animator;
    public Weapon ownWeapon;

    float timer = 0;
    bool useWand = false;
    int touch = 0;
    int touchLimit;
    private void Start()
    {
        ownWeapon = GetComponent<Weapon>();
        animator = GetComponent<Animator>();
    }
    private void FixedUpdate()
    {
        if (!useWand) return;  //MagicWand 사용 안할 때 Update를 안 함
        if (touchLimit <= touch)
        {
            animator.SetBool("Hit", true);
            Destroy(this.gameObject);
        }
    }
    public void FireMagicWand(GameObject objPre)
    {
        timer += Time.deltaTime;
        if (timer > ownWeapon.WeaponTotalStats[((int)Enums.WeaponStat.Cooldown)])
        {
            for (int i = 0; i < ownWeapon.WeaponTotalStats[((int)Enums.WeaponStat.Amount)]; i++)
            {
                //무기 세팅
                GameObject newobs = Instantiate(objPre, GameObject.Find("SkillFiringSystem").transform);
                newobs.transform.position = GameManager.instance.player.transform.position;
                MagicWand newWand = newobs.GetComponent<MagicWand>();
                newWand.useWand = true;
                newWand.touchLimit = (int)ownWeapon.WeaponTotalStats[(int)Enums.WeaponStat.Piercing];
                Vector3 direction = FindClosestEnemyDirection();
                float angle = Mathf.Atan2(direction.y, direction.x) * Mathf.Rad2Deg;
                //무기가 바라보는 방향 조절
                newobs.transform.rotation = Quaternion.AngleAxis(angle + 180, Vector3.forward);     //180은 이 스프라이트에 맞게 보정한 값
                //무기 발사
                Rigidbody2D rb = newobs.GetComponent<Rigidbody2D>();
                rb.velocity = direction * ownWeapon.WeaponTotalStats[((int)Enums.WeaponStat.ProjectileSpeed)];
            }
            timer = 0;
        }
    }
    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.gameObject.tag == "Monster")
        {
            touch++;
        }
    }
    private GameObject FindClosestEnemy() 
    {
        GameObject[] enemies = GameObject.FindGameObjectsWithTag("Monster");
        GameObject closestEnemy = null;
        float closestDistance = Mathf.Infinity;

        //적 탐색
        foreach (GameObject enemy in enemies)
        {
            float distance = Vector3.Distance(transform.position, enemy.transform.position);

            if (distance < closestDistance) //소환된 무기와 몬스터 가장 짧은 거리 업데이트
            {
                closestEnemy = enemy;
                closestDistance = distance;
            }
        }
        return closestEnemy;
    }
    public Vector3 FindClosestEnemyDirection()
    {
        GameObject closestEnemy = FindClosestEnemy();
        Debug.Log(closestEnemy);
        if (closestEnemy != null)
        {
            Vector3 direction = closestEnemy.transform.position - transform.position;
            return direction.normalized;
        }
        else
        {
            return Vector3.right;
        }
    }
}
</code>
</pre>