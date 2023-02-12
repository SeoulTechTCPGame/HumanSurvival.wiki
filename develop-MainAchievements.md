# 메인화면 Achievements

## 준비
* [BackGround](#BackGround)
* ~~[ID](#ID)~~ : 회의를 통해 삭제 결정
* [ButtonHide](#ButtonHide)
* [Achievement](#Achievement)
* [Achi](#Achi)
* [Explain](#Explain)
* [ButtonBack](#ButtonBack)
* [Money](#Money)
* [Script](#Script)
* [폰트](#폰트)

## 완성본
<img src="https://user-images.githubusercontent.com/102153681/217698114-82020d75-4cb9-4736-b4c9-11e9fda0067f.png" width="900">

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

## ButtonHide
- 완료된 Achievement를 숨겨주는 버튼
 
![7](https://user-images.githubusercontent.com/102153681/218112223-cb84a884-f818-43eb-8993-9652ebd77c31.PNG)

Hierarchy에서 ButtonHide안에 Text(TMP), Toggle을 넣는다.

UI - Image을 선택한다.  
 
다음 그림과 같이 세팅한다.

![8](https://user-images.githubusercontent.com/102153681/218116194-3cb59b9f-ad47-440f-8ee4-766520147a0b.PNG)

#### Text(TMP)
- ButtonHide에 대한 설명 출력

UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![9](https://user-images.githubusercontent.com/102153681/218116726-c3c28e8b-6146-4829-a4ac-a3b92d37ef4d.PNG)

#### Toggle
- ButtonHide를 사용하기 위한 체크박스

UI - Toggle을 선택한다.

다음 그림과 같이 세팅한다.

![10](https://user-images.githubusercontent.com/102153681/218116770-65a8b778-6189-4ebb-bbb3-b128a613484b.PNG)

Hierarchy에서 Toggle내부에 있는 Lable을 삭제한다.

Background 세팅

![11](https://user-images.githubusercontent.com/102153681/218117169-64ab1232-f396-4d95-86b4-27f31f802ee7.PNG)

Checkmark 세팅

![12](https://user-images.githubusercontent.com/102153681/218117183-6d8b26cc-07c6-46e4-b741-1c860c3914c6.PNG)

## Achievement
- Achievement를 나열한 내용이다.

![13](https://user-images.githubusercontent.com/102153681/218118091-18375cd5-dab1-471a-88d3-2d00a9561b8c.PNG)

Hierarchy에서 AchiBG안에 Achi, Scroll View, ExplainBG를 넣는다.

#### AchiBG
- Achievement 배경

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![14](https://user-images.githubusercontent.com/102153681/218118539-3749e4d4-acb2-4547-a982-d6714dba872f.PNG)

#### AchievementName
- Achievement이 총 몇 개 있는지 출력

UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![15](https://user-images.githubusercontent.com/102153681/218118555-b682884a-7f3f-4f0d-8915-aa52e94309e5.PNG)

#### ScrollView
UI - ScrollView를 선택한다.

다음 그림과 같이 세팅한다.

![16](https://user-images.githubusercontent.com/102153681/218119467-f7ecf01b-0924-4eb7-be3c-2e8219c83cef.PNG)

Viewport

다음 그림과 같이 세팅한다.

![17](https://user-images.githubusercontent.com/102153681/218119481-7d346d8a-d4ca-405f-8321-5c4b0f9d1205.PNG)

Content
- Content안에 [Achi](#Achi)을 넣는다.

다음 그림과 같이 세팅한다.

![18](https://user-images.githubusercontent.com/102153681/218119521-f5658bcf-7067-464b-9d55-4d549da45553.PNG)

Grid Layout Group에서   
Cell Size는 Content안에 내용물의 크기를 조정한다.   
Spacing은 각 Cell간의 거리를 조정한다.   
Constraint는 Constraint Count의 개수를 가로를 기준으로 체크할지 세로를 기준으로 체크할지 정한다.


#### Scrollbar
UI - Scrollbar를 선택한다.

![19](https://user-images.githubusercontent.com/102153681/218119541-67e33028-339c-4606-a0b5-bfffa3bc2f2f.PNG)

Sliding Area

다음 그림과 같이 세팅한다.

![20](https://user-images.githubusercontent.com/102153681/218119545-80db7db5-bdc8-4cb3-9799-a295ebaef1d0.PNG)

Handle

다음 그림과 같이 세팅한다.

![21](https://user-images.githubusercontent.com/102153681/218119573-31104e57-2fc0-40fc-b877-d6a078d4484d.PNG)

## Achi
- Scroll View의 Content 내용이다.

Hierarchy에서 Achi안에 Label을 삭제한 후 Background를 그대로 두고 ObtainExplain, AchiIamge를 넣는다.

UI - Toggle을 선택한다.

다음 그림과 같이 세팅한다.

![22](https://user-images.githubusercontent.com/102153681/218120065-5d9933f8-ae43-407e-a16b-7ecae698248b.PNG)

Background 세팅

![23](https://user-images.githubusercontent.com/102153681/218126407-a5565834-0c6a-415e-9297-bccc0883a82c.PNG)

Checkmark 세팅

![24](https://user-images.githubusercontent.com/102153681/218126421-fdbf8385-5bbd-4a7b-b30f-d4f180922cae.PNG)

ObtainExplain 세팅

![25](https://user-images.githubusercontent.com/102153681/218126458-b7467280-c801-474e-96ee-33037a9cd11f.PNG)

AchiImage 세팅

![26](https://user-images.githubusercontent.com/102153681/218126624-53a0761a-0f4f-45e1-82b6-bc3c2d548c32.PNG)

[AchiInfo](#AchiInfo) script와 연결된다.

## Explain
- 마우스를 올리면 해당하는 Achievement에 대한 설명 출력

![5](https://user-images.githubusercontent.com/102153681/218110367-bef5e6c2-78f5-4f6e-8a91-5adf15d34fe1.PNG)

#### ExplainBG
UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![6](https://user-images.githubusercontent.com/102153681/218110721-5389c699-4a8c-4db4-865c-fbe9015a6336.PNG)

#### AchiImage
UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![1](https://user-images.githubusercontent.com/102153681/218109447-04da0f75-07a7-4f8a-839e-278a62e53f4b.PNG)

#### AchiName
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![2](https://user-images.githubusercontent.com/102153681/218109466-8ab8c528-33fe-41d7-a094-162e562900c5.PNG)

#### AchiExplain
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![3](https://user-images.githubusercontent.com/102153681/218109482-da153e93-b266-4649-92d5-05ff1af4f774.PNG)

#### AchiObtain
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![4](https://user-images.githubusercontent.com/102153681/218109490-82881c4a-9f95-468e-abcb-741fb626fb0e.PNG)

색깔 R:255, G:176, B:0, A:255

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

#### AchiInfo
- [Achi](#Achi)에서 마우스를 올리면 해당하는 정보가 [Explain](#Explain)에 적용되도록 하는 기능
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.EventSystems; // 마우스 포인터가 올라간 걸 감지하려면 필요하다.

using System;
using TMPro;

public class AchiInfo : MonoBehaviour, IPointerEnterHandler // 마우스 포인터가 올라간 걸 감지하려면 필요하다.
{
    [SerializeField] int mAchi; // 아래 switch문에 모든 Achievement정보를 넣어놨기 때문에 도전과제 번호를 통해 구분
    [SerializeField] Toggle mAchiToggle; // Content 내부의 Achi(Toggle)
    [SerializeField] Image mAchiImage; // Explain에 들어갈 AchiImage
    [SerializeField] Image mThisAchiIamge; // Content 내부의 AchiImage
    [SerializeField] Image mAchiImageBG; // Explain에 들어갈 ExplainBG(배경 색깔 변경을 위함)
    [SerializeField] TMP_Text mThisAchiName; // Content 내부의 ObtainExplain
    [SerializeField] TMP_Text mAchiName; // Explain에 들어갈 AchiName
    [SerializeField] TMP_Text mAchiExplain; // Explain에 들어갈 AchiExplain
    [SerializeField] TMP_Text mAchiObtain; // Explain에 들어갈 AchiObtain

    string mExplain; // 도전과제 설명
    string mObtain; // 도전과제 결과물

    // Start is called before the first frame update
    void Start(){
        switch(mAchi){
            case 1:
                this.mExplain = "레벨 5에 도달";
                this.mObtain = "날개";
                break;
            
            case 2:
                this.mExplain = "레벨 10에 도달";
                this.mObtain = "왕관";
                break;
        }

        if (UserInfo.IsUserAchi[mAchi-1]) {
            mAchiToggle.GetComponent<Toggle>().isOn = true; // 획득했다면 Toggle의 체크를 한다.
        }
        mThisAchiName.text = this.mExplain; // Content에 있는 Achi 설명을 해당하는 설명으로 바꾼다.
    }
    public void OnPointerEnter(PointerEventData eventData) { // 마우스 포인터가 올라감을 감지한다.
        if (UserInfo.IsUserAchi[mAchi-1]) {
            mAchiName.text = "획득"; // Explain의 Name을 획득으로 바꾼다.
            mAchiImageBG.color = new Color(0f, 1f, 1f, 1f); // 획득했다면 AchiImageBG의 색깔을 밝게 바꾼다.
        }
        else{
            mAchiName.text = ""; // Explain의 Name을 빈칸으로 바꾼다.
            mAchiImageBG.color = new Color(0.5f, 0.5f, 0.5f, 1f); // 획득했다면 AchiImageBG의 색깔을 어둡게 바꾼다.
        }
        
        mAchiExplain.text = this.mExplain; // Explain의 Explain을 마우스가 올라간 Achievement의 설명으로 바꾼다.
        mAchiObtain.text = this.mObtain; // Explain의 Obtain을 마우스가 올라간 Achievement의 결과물 설명으로 바꾼다.
        mAchiImage.GetComponent<Image>().sprite = mThisAchiIamge.GetComponent<Image>().sprite; // Content의 AchiImage를 Explain의 AchiImage에 적용시킨다.
    }

}
```

#### UserAchi
- [AchiName](#AchiName)과 [MoneyText](#MoneyText)를 [UserInfo](#UserInfo)클래스에서 정보를 가져와 출력하는 기능
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;
using TMPro;

public class UserAchi : MonoBehaviour
{
    [SerializeField] TMP_Text mMoneyText;
    [SerializeField] TMP_Text mAchiText;

    int achiCount = 0;
    void Start()
    {
        SetMoneyText();
        SetCollectionText();
    }
    void Update()
    {
        if(Input.GetKeyDown(KeyCode.Escape)){
            SceneManager.LoadScene("MainScreen");
        }
    }

    void SetMoneyText(){
        mMoneyText.text = UserInfo.Money.ToString(); // User가 가지고 있는 Money를 가져옴
    }

    void SetCollectionText(){
        for(int i = 0; i < Constants.achiCount; i++){ // User가 가지고 있는 Achievement개수 확인
            if(UserInfo.IsUserAchi[i]){
                achiCount++;
            }
        }
        mAchiText.text = "잠금 해제됨 : " + achiCount.ToString() + " / " + Constants.achiCount;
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


