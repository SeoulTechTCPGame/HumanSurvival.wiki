# Overlap & LayerMask

## 목차
- [Physics2D.Overlap](#Physics2D.Overlap)
- [Physics.Overlap](#Physics.Overlap)
- [LayerMask](#LayerMask)

## Physics2D.Overlap
- 2D에서 일정 범위를 지정해 충돌하는 개체 또는 개체의 수를 반환해주는 Static Method다.
- 자세한 정보는 다음 [사이트](https://docs.unity3d.com/ScriptReference/Physics2D.html)에서 확인할 수 있다.

| Method 이름 | 설명 | return 값 | Method Parameters |
| :--: | :--: | :--: | :--: |
| OverlapArea | Collider가 직사각형 영역에 속하는지 확인합니다. | Collider2D | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapArea.html) |
| OverlapAreaAll | 직사각형 영역에 속하는 모든 충돌체 목록을 가져옵니다. | Collider2D[] | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapAreaAll.html) |
| OverlapBox | Collider가 상자 영역에 속하는지 확인합니다. | Collider2D | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapBox.html) |
| OverlapBoxAll | 상자 영역 내에 있는 모든 충돌체 목록을 가져옵니다. | Collider2D[] | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapBoxAll.html) |
| OverlapCapsule | Collider가 캡슐 영역 내에 있는지 확인합니다. | Collider2D | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCapsule.html) |
| OverlapCapsuleAll | 캡슐 영역 내에 있는 모든 충돌체 목록을 가져옵니다. | Collider2D[] | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCapsuleAll.html) |
| OverlapCircle | Collider가 원형 영역에 속하는지 확인합니다. | Collider2D | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCircle.html) |
| OverlapCircleAll | 원형 영역 내에 있는 모든 충돌체 목록을 가져옵니다. | Collider2D[] | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCircleAll.html) |
| OverlapCollider | 주어진 Collider와 겹치는 모든 Collider의 목록을 가져옵니다. | int | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCollider.html) |
| OverlapPoint | Collider가 공간의 한 지점과 겹치는지 확인합니다. | Collider2D | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapPoint.html) |
| OverlapPointAll | 공간의 한 지점과 겹치는 모든 충돌체 목록을 가져옵니다. | Collider2D[] | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapPointAll.html) |
| Raycast | 장면의 충돌체에 대해 광선을 던집니다. | RaycastHit2D | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.Raycast.html) |
| RaycastAll | 장면의 충돌체에 대해 광선을 투사하여 접촉하는 모든 충돌체를 반환합니다. | RaycastHit2D[] | [Parameters](https://docs.unity3d.com/ScriptReference/Physics2D.RaycastAll.html) |

## Physics.Overlap
- 3D에서 일정 범위를 지정해 충돌하는 개체 또는 개체의 수를 반환해주는 Static Method다.
-자세한 정보는 다음 [사이트](https://docs.unity3d.com/ScriptReference/Physics.html)에서 확인할 수 있다.

| Method 이름 | 설명 | return 값 | Method Parameters |
| :--: | :--: | :--: | :--: |
| OverlapBox | 상자 영역 내에 있는 모든 충돌체 목록을 가져옵니다. | Collider[] | [Parameters](https://docs.unity3d.com/ScriptReference/Physics.OverlapBox.html) |
| OverlapBoxNonAlloc | 상자 영역 내에 있는 모든 충돌체 목록을 저장하고 그 수를 반환한다. | int | [Parameters](https://docs.unity3d.com/ScriptReference/Physics.OverlapBoxNonAlloc.html) |
| OverlapCapsule | 캡슐 영역 내에 있는 모든 충돌체 목록을 가져옵니다. | Collider[] | [Parameters](https://docs.unity3d.com/ScriptReference/Physics.OverlapCapsule.html) |
| OverlapCapsuleNonAlloc | 캡슐 영역 내에 있는 모든 충돌체 목록을 저장하고 그 수를 반환한다. | int | [Parameters](https://docs.unity3d.com/ScriptReference/Physics.OverlapCapsuleNonAlloc.html) |
| OverlapSphere | 원형 영역 내에 있는 모든 충돌체 목록을 가져옵니다. | Collider[] | [Parameters](https://docs.unity3d.com/ScriptReference/Physics.OverlapSphere.html) |
| OverlapSphereNonAlloc | 원형 영역 내에 있는 모든 충돌체 목록을 저장하고 그 수를 반환한다. | int | [Parameters](https://docs.unity3d.com/ScriptReference/Physics.OverlapSphereNonAlloc.html) |
| Raycast | 장면의 충돌체에 대해 광선을 던져서 LayerMask와 만나면 true, 아니면 false | bool | [Parameters](https://docs.unity3d.com/ScriptReference/Physics.Raycast.html) |
| RaycastAll | 장면의 충돌체에 대해 광선을 투사하여 접촉하는 모든 충돌체를 반환합니다. | RaycastHit[] | [Parameters](https://docs.unity3d.com/ScriptReference/Physics.RaycastAll.html) |
| RaycastNonAlloc | 장면의 충돌체에 대해 광선을 투사하여 접촉하는 모든 충돌체의 목록을 저장하고 그 수를 반환한다. | int | [Parameters](https://docs.unity3d.com/ScriptReference/Physics.RaycastNonAlloc.html) |

## LayerMask
- 특정한 Layer로 지정한 오브젝트를 구분해주는 Mask로 게임 오브젝트의 선별적인 Rendering을 가능하도록 한다.
- **RayCast**(광선을 쏜다. 즉 전방에 있는 오브젝트를 감지하는 데 이때 LayerMask를 통해 선별할 수 있다.)할 때 많이 사용된다.
- 32비트의 int형이다.

#### 사용되는 함수
```cs
LayerMask.GetMask(string) // 해당 문자열로 저장된 LayerMask 즉, int 크기의 비트를 가져오게 된다.
```
















