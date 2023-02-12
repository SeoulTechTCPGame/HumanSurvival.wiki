# playerHp

## 준비
* [CamController](#CamController)
* [playerHp](#playerHp)
* [HealthBar](#HealthBar)

## 완성본

![1](https://user-images.githubusercontent.com/102153681/218259414-5e9b5832-5e89-40c0-9f56-6fbc182138a3.PNG)

## CamController
- 카메라가 player를 따라다니게 하는 기능

#### Script
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CamController : MonoBehaviour
{
    public GameObject player; // 플레이어 변수
    private Vector3 offset; // 카메라 위치 변수

    // Start is called before the first frame update
    void Start()
    {
        offset = transform.position - player.transform.position; // 카메라 위치와 플레이어의 위치 차이를 저장
    }
    // Update is called once per frame
    void LateUpdate()
    {
        transform.position = player.transform.position + offset; 
        // 플레이어의 위치가 변할 때 offset(카메라와의 거리)를 계속 유지하면 카메라가 고정된다.
    }
}
```

스크립트를 다음 그림과 같이 적용시킨다.

<img src="https://user-images.githubusercontent.com/102153681/218289973-6eedf661-54ef-4402-b14e-3cc6657c6d87.png" width="400">

## playerHp
- 피격 등 데미지를 입으면 체력바가 줄어드는 기능

#### Script
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using Enums;
using System;

public class PlayerHp : MonoBehaviour
{
    public Slider hpBar; // 체력bar 변수
    private float damage = 0.1f; // 임의의 피격 데미지 변수

    // Start is called before the first frame update
    void Start()
    {
        hpBar.maxValue = (int)Enums.Stat.MaxHealth; // 플레이어의 최대 체력 설정 (추후에 코드 수정해야함)
        hpBar.value = (int)Enums.Stat.MaxHealth; // Slider의 최대값이 늘어남에 따라 표시하고 있는 Value도 적용해준다.
    }

    private void OnCollisionStay2D(Collision2D other) {
        if(other.gameObject.tag == "Monster"){ // 몬스터와 충돌 시
            hpBar.value -= damage; // 몬스터의 데미지만큼 체력이 깍인다.
        }
    }
}
```
 
스크립트를 다음 그림과 같이 적용시킨다.

<img src="https://user-images.githubusercontent.com/102153681/218290170-ee90855e-2294-406d-9097-fffbbbf22270.png" width="400">

## HealthBar
- HpBar가 플레이어를 따라다니게 하는 기능

UI - Slider를 선택한다.   
Hierarchy에서 Slider를 Health로 이름을 바꾸고 Handle Slide Area를 지운다.

#### Script
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class HealthBar : MonoBehaviour
{
    public GameObject player; // 플레이어 변수
    private Vector3 offset; // 체력바 위치 변수

    // Update is called once per frame
    void Update()
    {
        offset = transform.position - player.transform.position; // 매 순간 체력바와 플레이어 위치 차이를 저장
        transform.position = player.transform.position + offset; // 플레이어의 위치에 offset을 반영하면 체력바의 위치가 고정됨
    }
}

```

스크립트를 다음 그림과 같이 적용한다.

<img src="https://user-images.githubusercontent.com/102153681/218291257-734121a4-9dd6-48fe-b37f-272a969e2468.png" width="400">

Interactable 체크를 해제한다.

Background 세팅

<img src="https://user-images.githubusercontent.com/102153681/218291321-7f00e7d9-d3b7-494c-8526-248b8597c460.png" width="400">

Fill area 세팅

<img src="https://user-images.githubusercontent.com/102153681/218291331-c1653f61-acfe-4668-94c0-776380a6b83a.png" width="400">

Fill 세팅

<img src="https://user-images.githubusercontent.com/102153681/218291337-5da8194c-f6cb-47f1-b15f-75187c27d6b2.png" width="400">
