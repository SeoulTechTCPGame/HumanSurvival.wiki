## 적 사망
### 구현 로직
1. onTriggerEnter2D 함수 안에서 health>0 false 이면 Dead()함수 실행
2. Enemy Animator에 'Dead' state와 parameter 생성
3. health>0 false 일때 바뀔 object 변수들 설정
4. 재생성시 변수들 초기화가 필요하므로 onEnable 함수에 변수 초기화
5. 사망 애니메이션 설정   
### 스크립트
```cs
//Enemy.cs
private void OnEnable()
    {
        //활성화 될때 변수 초기화
        isLive = true;
        health = maxHealth;
        coll.enabled=true;
        rb.simulated = true;
        spriter.sortingOrder = 2;
        anim.SetBool("Dead", false);
    }
void Dead()
    {
        // object 비활성화
        gameObject.SetActive(false);
    }
```

***
## 적 처치 후 데이터
### 구현 로직
1. GamManager에 변수 설정
2. 