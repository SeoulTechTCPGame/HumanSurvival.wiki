# 메인화면 Colltection

## 준비
* [BackGround](#BackGround)
* ~~[ID](#ID)~~ : 회의를 통해 삭제 결정
* [Collection](#Collection)
* [Item](#Item)
* [Explain](#Explain)
* [ButtonBack](#ButtonBack)
* [Money](#Money)
* [Script](#Script)
* [폰트](#폰트)

## 완성본
<img src="https://user-images.githubusercontent.com/102153681/217698720-be46f877-8f8d-42df-9135-e54108433c33.png"  width="900">

## BackGround
- 배경화면

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216552020-cb17e7d7-04f5-4603-97f2-528cf346f670.png" width="400">

**Image**

Source Image 에 배경 이미지를 넣는다.

## ID
- User ID 출력

UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216240108-ca005d2e-35ed-4ccd-b325-b2835c22261f.png" width="400">

Text Input에 id를 써넣는다.  
Font Size : 36.  
Vertex Color : Black

## Collection
- 컬렉션을 나열한 것

<img src="https://user-images.githubusercontent.com/102153681/216615699-c0cc36a2-f4ad-4c70-b2f4-ddf44c749b63.PNG" width="400">

Hierarchy에서 CollectionBG안에 Collection, Scroll View, ExplainBG를 넣는다.

#### CollectionBG
- 컬렉션 배경

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![1](https://user-images.githubusercontent.com/102153681/216617828-80faa0c7-680b-4ac5-b21a-2f2b6955f249.PNG)


#### CollectionName
- 컬렉션이 총 몇 개 있는지 출력

UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![2](https://user-images.githubusercontent.com/102153681/216617888-87203253-b652-49ca-ae50-80ffe258fb44.PNG)

#### ScrollView
UI - ScrollView를 선택한다.

다음 그림과 같이 세팅한다.

![4](https://user-images.githubusercontent.com/102153681/216618031-713fbdf9-0657-49a4-b95f-ca84d04c0d48.PNG)

Viewport

다음 그림과 같이 세팅한다.

![9](https://user-images.githubusercontent.com/102153681/216618372-7893772c-d41a-41b7-be38-d831f9965527.PNG)

Content
- Content안에 [item](#Item)을 넣는다.

다음 그림과 같이 세팅한다.

![5](https://user-images.githubusercontent.com/102153681/216618227-5c3bcce9-fe75-41d4-9de6-ef83e2530e21.PNG)

Grid Layout Group에서   
Cell Size는 Content안에 내용물의 크기를 조정한다.   
Spacing은 각 Cell간의 거리를 조정한다.   
Constraint는 Constraint Count의 개수를 가로를 기준으로 체크할지 세로를 기준으로 체크할지 정한다.


#### Scrollbar
UI - Scrollbar를 선택한다.

![6](https://user-images.githubusercontent.com/102153681/216618113-21e38fd2-2cfa-4a61-832a-288c0c3a64bf.PNG)

Sliding Area

다음 그림과 같이 세팅한다.

![7](https://user-images.githubusercontent.com/102153681/216618133-e3087cec-8788-455e-b72e-712794ee7896.PNG)

Handle

다음 그림과 같이 세팅한다.

![8](https://user-images.githubusercontent.com/102153681/216618142-de2313b0-3be9-47f3-a893-0bb2141feda8.PNG)

## Item
- Scroll View의 Content 내용이다.

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![10](https://user-images.githubusercontent.com/102153681/216642320-44eaac95-c8bb-4f40-b1bc-7a65a3dbacd6.PNG)

[CollectionItemInfo](#CollectionItemInfo) script와 연결된다.

## Explain
- 마우스를 올리면 해당하는 Collection에 대한 설명 출력

<img src="https://user-images.githubusercontent.com/102153681/216556213-267a216b-8d13-4119-89c0-ec6ce91ff09e.png" width="340">

#### ExplainBG
UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216556441-adaeeb81-e024-45e7-bb76-0a0660888dad.png" width="400">

#### WeaponImage
UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216556478-5c89316f-a979-49f9-8034-8584a075f687.png" width="400">

#### WeaponName
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216556502-9ed54572-c535-4f87-b5d3-a7dcd9560793.png" width="400">

#### WeaponExplain
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216556533-287c8fde-97cd-48fd-b5d1-3a07839da8b4.png" width="400">

## ButtonBack
- 뒤로 가기 버튼
<img src="https://user-images.githubusercontent.com/102153681/216552544-63e3b57a-2160-4ce4-bbb5-985c355e4d02.png" width="80">

UI - Button-TextMeshPro을 선택한다.   
다음 그림과 같이 세팅한다.

**Rect Transform**

<img src="https://user-images.githubusercontent.com/102153681/216552402-6fd24ce0-8921-4c9c-acd0-06f80c816fd1.png" width="400">

**Script**

다음 그림과 같이 OnClick()에 ToBack을 적용시킨다.

<img src="https://user-images.githubusercontent.com/102153681/216242537-ef29793f-3da2-45c7-9331-d264ec3ff595.png" width="400">

[ToBack](#ToBack) script 설명

**ButtonBack 안의 Text 설정**

다음 그림과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216243281-713a8eba-5f08-4a19-b0a2-cd0899cdc32c.png" width="400">

Text Input에 Back을 써넣는다.   
Font Style : Bold.    
Font Size : 24.  
Vertex Color : White

## Money
- User가 가지고 있는 돈의 양 출력
<img src="https://user-images.githubusercontent.com/102153681/216552642-5e4d5760-af3e-42fc-89f3-eb8a0b62837f.png"  width="110">

Hierarchy에서 MoneyBG안에 MoneyIcon, Money를 넣는다.

#### MoneyBG
- money의 배경화면    

UI - Image를 선택한다.   
다음 사진과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216552190-40620d6c-bd4e-4f04-8b9f-c3784845e868.png" width="400">

#### MoneyIcon
- money의 돈 모양 아이콘    

UI - Image를 선택한다.
다음 사진과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216552268-97af7277-a72c-43c7-8b29-9ff4954d5c6d.png" width="400">

#### MoneyText
- money의 글자    

UI - Text-TextMeshPro를 선택한다.
다음 사진과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216273550-2ae5ef82-20f3-412c-90d4-27bfd59414c5.png" width="400">

Font Size : 40

## Script

#### CollectionItemInfo
- [item](#Item)에서 마우스를 올리면 해당하는 정보가 [Explain](#Explain)에 적용되도록 하는 기능
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.EventSystems; // 마우스 포인터가 올라간 걸 감지하려면 필요하다.

using System;
using TMPro;

public class CollectionItemInfo : MonoBehaviour, IPointerEnterHandler // 마우스 포인터가 올라간 걸 감지하려면 필요하다.
{
    public int weapon; // 아래 switch문에 모든 Collection정보를 넣어놨기 때문에 무기 번호를 통해 구분
    public Image itemImage; // Explain에 들어갈 이미지
    public Image thisItemIamge; // 현재 item이 가지고 있는 이미지
    public Sprite blackImage; // rank 색깔에 따른 이미지
    public Sprite greenImage;
    public Sprite pinkImage;
    public Sprite purpleImage;

    public TMP_Text weaponitemName; // Explain에 들어갈 이름
    public TMP_Text weaponExplain; // Explain에 들어갈 설명

    string itemName; // 아이템 이름
    string explain; // 아이템 설명
    string rank; // 아이템 랭크 색깔

    // Start is called before the first frame update
    void Start(){
        switch(weapon){ // 다음과 같이 정보를 저장
            case 1:
                this.itemName = "채찍[Whip]";
                this.explain = "좌우로 적을 관통해 공격합니다.(Attacks horizontally, passes through enemies.)";
                this.rank = "black";
                break;
            
            case 2:
                this.itemName = "피눈물[Blood Tear]";
                this.explain = "채찍의 진화형. 치명타 피해를 입히고 HP를 흡수합니다.(Evolved Whip. Can deal critical damage and absorb HP.)";
                this.rank = "black";
                break;
        }
        
        if (!UserInfo.userItem[weapon-1]) { // User가 아이템을 가지고 있지 않다면 다음과 같이 정보를 수정한다.
            this.itemName = "???";
            this.explain = "아직 발견하지 못했습니다.";
            if(this.rank == "black"){
                thisItemIamge.GetComponent<Image>().sprite = blackImage;
            }
            else if(this.rank == "green"){
                thisItemIamge.GetComponent<Image>().sprite = greenImage;
            }
            else if(this.rank == "pink"){
                thisItemIamge.GetComponent<Image>().sprite = pinkImage;
            }
            else{
                thisItemIamge.GetComponent<Image>().sprite = purpleImage;
            }
        }
    }

    public void OnPointerEnter(PointerEventData eventData) { // 마우스 포인터가 올라감을 감지한다.
        weaponitemName.text = this.itemName; // Explain의 Name을 마우스가 올라간 item의 이름으로 바꾼다.
        weaponExplain.text = this.explain; // Explain의 Explain을 마우스가 올라간 item의 설명으로 바꾼다.
        itemImage.GetComponent<Image>().sprite = thisItemIamge.GetComponent<Image>().sprite; // Explain의 image를 마우스가 올라간 item의 이미지로 바꾼다.
    }

}
```

#### UserColltection
- [CollectionName](#CollectionName)과 [MoneyText](#MoneyText)를 [UserInfo](#UserInfo)클래스에서 정보를 가져와 출력하는 기능
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;
using TMPro;

public class UserCollection : MonoBehaviour
{
    public TMP_Text moneyText;
    public TMP_Text collectText;

    int collectionCount = 0;
    // Start is called before the first frame update
    void Start()
    {
        SetMoneyText();
        SetCollectionText();
    }

    // Update is called once per frame
    void Update()
    {
        if(Input.GetKeyDown(KeyCode.Escape)){
            SceneManager.LoadScene("MainScreen");
        }
    }

    void SetMoneyText(){
        moneyText.text = UserInfo.money.ToString();  // User가 가지고 있는 Money를 가져옴
    }

    void SetCollectionText(){
        for(int i = 0; i < UserInfo.itemCount; i++){ // User가 가지고 있는 Collection개수 확인
            if(UserInfo.userItem[i]){
                collectionCount++;
            }
        }
        collectText.text = "Collection : " + collectionCount.ToString() + " / " + UserInfo.itemCount;
    }
}
```

#### UserInfo
- static class로 유저가 가진 돈과 얻은 아이템, 얻은 업적을 저장하는 기능을 한다.
```cs
public static class UserInfo
{
    public static int money;
    public static int itemCount = 131;
    public static int achiCount = 159;
    public static bool[] userItem = new bool[itemCount];
    public static bool[] userAchi = new bool[achiCount];
}
```

#### ToBack
- SceneChange() 함수   
MainScreen으로 돌아가는 기능
```cs
public void SceneChange()
    {
        SceneManager.LoadScene("MainScreen");
    }
```


## 폰트

Font Asset : Maplestory Bold SDF


