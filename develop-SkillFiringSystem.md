## 준비
* 발사 시스템을 이용하기 위해 무기를 프리팹 후 무기에 "Weapon"과 캐릭터 추가 스탯, 캐릭터 패시브, 캐릭터 고유 무기 등이 포함된 코드, 총 2개가 필요하다.

## 알아야하는 부분
* 이론: 무기에 관한 세세한 내용을 구현 후 "Weapon"에 넣고, 캐릭터에 세세한 내용을 구현 후 "Character"에 구현 후 (여러 무기 캐릭터의 스크립트를 적용을 가져오기 위해 상위 스크립트로 묶기)
-> "Weapon"과 "Character"에서 각각의 스탯을 가져와 "SkillFiringSystem"에 적용

## 스크립
### SkillFiringSystem
<pre>
<code>
private void Attack() 
    {
        AttackCalculation();    //공격 관련 계산
        for (int i = 0; i <= numberOfProjectiles; i++)  //투사체 수만큼 발사하기
        {
            FireWeapon();
        }
    }
</code>
</pre>
<pre>
<code>
    private void FireWeapon()
    {
        float timer = 0;    //시간
        float timediff = cooldown;  //쿨타임
        GameObject monster = GameObject.Find("Monster");

        timer += Time.deltaTime;    //시간 갱신

        if (timer > timediff)   //쿨타임 넘을 시
        {
            GameObject newobs = Instantiate(weapon);  //무기 로드
            newobs.transform.position = new Vector2(character.GetComponent<PlayerMovement>().Movement.x, character.GetComponent<PlayerMovement>().Movement.y);  //캐릭터 위치에 생성
            transform.position = Vector2.right * projectileSpeed * Time.deltaTime;  //오른쪽 벡터로 날아감
            timer = 0;  //시간 초기화
            Destroy(newobs, duration);  //지속 시간 지나면 삭제
        }

        if (OnTriggerEnter2D(weapon.GetComponent<Collider2D>()))    //무기가 몬스터와 부딪힘 감지
        {
            monster.GetComponent<Monster>().Health -= damage;   //딜 계
            Destroy(monster, 0);    //몬스터 삭제
            if (monster.GetComponent<Monster>().Health <= 0)    //몬스터가 죽는다면
            {
                GameObject obj = Resources.Load<GameObject>("Object/Capsule");  //임펙트 등장
                Destroy(obj, 1);    //임펙트 등장 시간
            }
        }
    }
</code>
</pre>
<pre>
<code>
    bool OnTriggerEnter2D(Collider2D monster)
    //rigidBody가 무언가와 충돌할때 호출되는 함수로 Collider2D other로 부딪힌 객체를 받아옵니다.
    {
        if (monster.gameObject.tag.Equals("Monster")) //부딪힌 객체의 태그를 비교해서 적인지 판단합니다.
        { return false; }
        else { return true; }
    }
</code>
</pre>
<pre>
<code>
    //아래 계산을 한번에 하기
    private void AttackCalculation()
    {
        DamageCalculation();
        ProjectileSpeedCalculation();
        DurationCalculation();
        AttackRangeCalculation();
        CooldownCalculation();
        CalculateNumberOfProjectiles();
    }
    //데미지 계산
    private void DamageCalculation()
    {
        damage = weapon.GetComponent<Weapon>().Damage * (1 + character.GetComponent<Character>().Damage / 100);
    }
...
    //투사체 수 계산
    private void CalculateNumberOfProjectiles()
    {
        numberOfProjectiles = weapon.GetComponent<Weapon>().NumberOfProjectiles + character.GetComponent<Character>().NumberOfProjectiles;
    }
</code>
</pre>
### Character
### Weapon
### Monster


### 추후 필요한 부분

### 참고 자료
* [오브젝트 충돌 감지](https://mumumi.tistory.com/148)
* [태그 이용 방법](https://coding-groot.tistory.com/48)
* [다른 스크립트의 변수 및 함수 가져오기](https://blog.naver.com/PostView.naver?blogId=happybaby56&logNo=221369213291)
* [다른 오브젝트의 함수 가져오기](https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=tkvkdlfos12&logNo=221145853186)