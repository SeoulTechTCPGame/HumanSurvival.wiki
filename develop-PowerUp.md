# PowerUp

## 목차
* [Script](#Script)
* [BackGround](#BackGround)
* [PowerUp](#PowerUp-1)
* [Accessory](#Accessory)
* [Explain](#Explain)
* [ButtonBack](#ButtonBack)
* [Money](#Money)
* [PowerUpManager](#PowerUpManager)
* [폰트](#폰트)
* [ScriptCode](#ScriptCode)

## 완성본
![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/2b07f512-179d-4ad6-be8c-85f67f3f6979)

## 완성 Hierarchy
![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/2e35ab36-93bb-463c-b009-1da4c199ade3)

## Script

#### ChargePowerUp.cs

#### PowerUpInfo.cs
- 필요한 변수 선언
```cs
[SerializeField] int mAchi;                // 해당 도전과제별 인덱스로 각 도전과제을 구분한다.
[SerializeField] GameObject mContext;      // 도전과제(Toggle)을 Child로 가지고 있는 Parent Component
[SerializeField] GameObject mExplainBG;    // 해당 아이템을 설명할 Image, Name, Explain을 담고 있는 Parent Component

private Toggle mThisAchiToggle;            // 해당 도전과제의 Toggle, 즉 체크 표시를 담당하는 Component
private TMP_Text mThisAchiName;            // 해당 도전과제의 Name을 의미하는 Component
private Image mThisAchiIamge;              // 해당 도전과제의 Image를 의미하는 Component
private Image mAchiImageBG;                // ExplainBG의 배경을 구성하는 ExplainBG의 Child인 Image Component
private Image mAchiImage;                  // Explain의 도전과제 Image를 구성하는 ExplainBG의 Child인 Image Component
private TMP_Text mAchiName;                // Explain의 도전과제 Name("획득")을 구성하는 ExplainBG의 Child인 Image Component
private TMP_Text mAchiExplain;             // Explain의 도전과제 설명을 구성하는 ExplainBG의 Child인 Image Component
private TMP_Text mAchiObtain;              // Explain의 도전과제 획득조건을 구성하는 ExplainBG의 Child인 Image Component

private AchiInfoData mInfoData;            // Json파일에서 받아올 정보를 저장하는 변수
private string mExplain;                   // 해당 Item의 Explain
private string mObtain;                    // 해당 Item의 획득조건

private void Awake()                       // Inspector창에서 하나하나 Object를 넣어주는 일을 줄이기 위한 Find 기능
{
    Transform achi = mContext.transform.GetChild(mAchi - 1); // Parent인 Context의 Child 중 해당 Index를 통해 찾으면 해당하는 도전과제를 찾을 수 있다.
    
    mThisAchiToggle = achi.GetComponent<Toggle>(); // 해당하는 도전과제의 Toggle을 Find한다.(왜냐하면 Context에 담긴게 Toggle Component이기 때문이다.)
    mThisAchiName = achi.transform.Find("ObtainExplain").GetComponent<TextMeshProUGUI>(); // 해당하는 도전과제의 획득조건을 표시해주는 TMP Component를 Find한다.
    mThisAchiIamge = achi.transform.Find("AchiImage").GetComponent<Image>(); // 해당하는 도전과제의 이미지를 표시해주는 Image Component를 Find한다.
    mAchiImageBG = mExplainBG.GetComponent<Image>(); // ExplainBG가 Image이기 때문에 ExplainBG의 Image Component를 Find한다.
    mAchiImage = mExplainBG.transform.Find("AchiImage").GetComponent<Image>(); // ExplainBG의 Child에서 필요한 Component를 Find한다.
    mAchiName = mExplainBG.transform.Find("AchiName").GetComponent<TextMeshProUGUI>(); // ExplainBG의 Child에서 필요한 Component를 Find한다.
    mAchiExpl1an = mExplainBG.transform.Find("AchiExplain").GetComponent<TextMeshProUGUI>(); // ExplainBG의 Child에서 필요한 Component를 Find한다.
    mAchiObtain = mExplainBG.transform.Find("AchiObtain").GetComponent<TextMeshProUGUI>(); // ExplainBG의 Child에서 필요한 Component를 Find한다.
}
```

- [Achi](#Achi)에서 마우스를 올리면 해당하는 정보가 [Explain](#Explain)에 적용되도록 하는 기능
```cs
public void OnPointerEnter(PointerEventData eventData) {
    if (UserInfo.instance.UserDataSet.BAchievements[mAchi])
    {
        mAchiName.text = "획득";                         // UserDataSet에서 도전과제를 획득했다면 Name에 "획득"을 표시한다.
        mAchiImageBG.color = new Color(0f, 1f, 1f, 1f); // 도전과제가 있다면 ExplainBG의 밝기를 올린다.
    }
    else
    {
        mAchiName.text = "";                                  // 도전과제를 없다면 아무것도 표시하지 않는다.
        mAchiImageBG.color = new Color(0.5f, 0.5f, 0.5f, 1f); // 도전과제가 없다면 ExplainBG의 밝기를 내린다.
    }

    mAchiExplain.text = this.mExplain;
    mAchiObtain.text = this.mObtain;
    mAchiImage.GetComponent<Image>().sprite = mThisAchiIamge.GetComponent<Image>().sprite;
}
```

- 획득한 도전과제일 경우 해당하는 Toggle(체크 표시)을 표시하는 기능
```cs
if (UserInfo.instance.UserDataSet.BAchievements[mAchi]) 
{
    mThisAchiToggle.GetComponent<Toggle>().isOn = true;
}
```

- [Json 파일에서 정보를 불러오는 기능](https://github.com/SUST22Unity/HumanSurvival/wiki/explain-Using-Json-Data#Achievement)

#### UserPowerUp.cs
- 필요한 변수 선언
```cs
[SerializeField] TMP_Text mMoneyText;    // Money를 보여줄 수 있는 Text Object
```

- [MoneyText](#MoneyText)를 UserInfo 클래스에서 정보를 가져와 출력하는 기능
```cs
private void SetMoneyText(){
    mMoneyText.text = UserInfo.instance.UserDataSet.Gold.ToString();
}
```

- Esc키를 누르면  Main화면으로 돌아가게 하는 기능
```cs
private void Update()
{
    if(Input.GetKeyDown(KeyCode.Escape)){
        GetComponent<SceneMove>().ToBack();
    }
}
```

- [UserInfo.cs의 구조](https://github.com/SUST22Unity/HumanSurvival/wiki/explain-UserInfo-&-UserDataManager)

## BackGround
- 배경화면

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216552020-cb17e7d7-04f5-4603-97f2-528cf346f670.png" width="400">

**Image**

Source Image 에 배경 이미지를 넣는다.

## PowerUp
- 강화할 Accessory를 나열한 것

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/4f42c6e6-647e-478b-92a4-1e0c73104c2b)

Hierarchy에서 PowerUpBG안에 AccessoryChoose, ButtonRefund, Scroll View, ExplainBG를 넣는다.

#### PowerUpBG
- 강화할 Accessory의 배경

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/ee3baedf-d87d-4156-9a2b-4222c3429bd5)

#### AccessoryChoose
- "강화 선택" 출력

UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/626c73dd-b8ea-4578-95a3-7edf26904fe2)

#### ButtonRefund
- 강화 골드 환불 버튼
- [ChargePowerUp.cs](#ChargePowerUp) script와 연결된다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/33d39727-f231-479e-a0c9-77babdca7d63)

UI - Button를 선택한다.

ChargeButton(#ChargeObject)을 Button에 넣고 가지고 있는 ChargePowerUp의 Refund를 연결한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/f4539a5b-6a12-4750-ab05-a73d709cca08)  
![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/095b1e55-7f8b-44d3-8183-6aedb5ebe9d0)

Text(TMP)

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/b3a8d72f-6ccb-4680-9eb0-6cec68c5865b)

#### ScrollView

UI - ScrollView를 선택한다.

다음 그림과 같이 세팅한다.

![4](https://user-images.githubusercontent.com/102153681/216618031-713fbdf9-0657-49a4-b95f-ca84d04c0d48.PNG)

Viewport

다음 그림과 같이 세팅한다.

![9](https://user-images.githubusercontent.com/102153681/216618372-7893772c-d41a-41b7-be38-d831f9965527.PNG)

Content
- Content안에 [Accessory](#Accessory)를 넣는다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/f99f9e51-87db-44c8-b123-0d496a7e39ba)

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

## Accessory
- Scroll View의 Content 내용이다.
- Text, AccessoryImage, AccessoryLevel들로 구성되어 있다.
- [PowerUpInfo.cs](#PowerUpInfo) script와 연결된다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/ed8c329b-d058-4b3d-817c-d6619aec32fe)

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/1d3bb6f9-1bfd-4b73-bc0d-b25d4612242a)

#### Text(TMP)
- 강화할 Accessory의 이름이다.

UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/7ab4565c-751a-4789-b6ea-e364d39333ba)

#### AccessoryImage
- 강화할 Accessory의 Image이다.

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/f52dc8d6-5489-48e7-aebb-5587a2b74271)

#### AccessoryLevel
- 강화할 Accessory의 레벨 표시할 Toggle이다.

UI - Toggle를 선택한다.

다음 그림과 같이 세팅한다.  
이때 PosX좌표는 Accessory의 레벨에 맞게 잘 설정하면 된다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/65f39f3b-0479-4050-af29-9a933c36c0fc)

Background
- Toggle의 배경이다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/02576487-e4a0-429b-8e12-9d6762d90099)

Checkmark
- Toggle의 체크표시다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/d9ae7519-63c8-4764-a897-a83604034870)

## Explain
- 마우스를 올리면 해당하는 강화할 목록에 대한 설명 출력

Hierarchy에서 ExplainBG안에 AccessoryName, AccessoryImage, AccessoryExplain, ChargeObject, ActiveObject을 넣는다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/2d8cc315-5f9a-49b6-8ff5-bcb8d0092fff)

#### ExplainBG
UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/ad44f08a-c055-4afc-9bb5-b63e4bc9e6fc)

#### AccessoryName
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/976c9315-3856-4e75-b328-576cfcd4aded)

#### AccessoryImage
UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/1a2f8e55-bf01-42bd-bef1-91ea7764e083)

#### AccessoryExplain
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/d3bc019b-4e45-47f1-a5e3-688a4505dfed)

#### ChargeObject
- 강화하는 데 드는 비용과 구입 Button이다.

Create Empty Child를 선택한다.

Hierarchy에서 ChargeObject안에 ChargeButton, Charge를 넣는다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/b7abb712-9587-4754-8a64-7a31668aebef)

ChargeButton
- [ChargePowerUp.cs](#ChargePowerUp) script를 넣고 ChargePowerUp의 Charge를 Button과 연결한다.

UI - Button를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/3b7945f4-bbd7-445b-8352-4ed8d57d8245)  
![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/100b229c-c4d4-4f10-90ae-5726a1e760c0)

Text(TMP)

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/e63c2274-59c5-4e29-8781-c9a1c5d0214e)

Charge

UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/d8426ec6-cdf6-41f3-914d-0652f4727206)

MoneyIcon(1)

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/024f4a77-139c-46f4-9c68-c10ef0384393)

#### ActiveObject
- 전부 강화하면 해당 Accessory를 활성화/비활성화를 결정하는 Toggle이다.

Create Empty Child를 선택한다.

Hierarchy에서 ActiveObject안에 InGameActiveToggle, InGameActive를 넣는다.

그리고 SetActive를 false로 한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/d2265104-151e-409c-abde-0cff288ea69c)

InGameActiveToggle
- ChargeButton을 Toggle Object에 넣고 ChargePowerUp의 StatActive를 Toggle과 연결한다.

UI - Toggle를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/98b78aee-7ab0-4c9d-9a35-30917dc6b7e2)

Background

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/d3c01722-1635-42a3-8ed3-76af958b7014)

Checkmark

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/03d30980-6aca-40fa-ab85-6cfcf9715f2e)

InGameActive

UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/7532120b-f34f-4dc4-967d-ee556a74361e)

## ButtonBack
- 뒤로 가기 버튼
- [SceneMove.cs](https://github.com/SUST22Unity/HumanSurvival/wiki/explain-SceneMove)와 script 연결되어 ToBack 메소드를 사용한다.
<img src="https://user-images.githubusercontent.com/102153681/216552544-63e3b57a-2160-4ce4-bbb5-985c355e4d02.png" width="80">

UI - Button-TextMeshPro을 선택한다.   
다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/c71de4e6-9d5a-4453-8c03-4dd4d14c71aa)

다음 그림과 같이 OnClick()에 ToBack을 적용시킨다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/91adf27c-c672-4a1a-9e94-653957042656)

[ToBack](https://github.com/SUST22Unity/HumanSurvival/wiki/explain-SceneMove) script 설명

ButtonBack 안의 Text 설정 다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/26859f32-22c8-4e6e-b64e-5eab916d79a3)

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

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/5687f7f6-67d6-412d-a35e-ab42c047d29d)

## PowerUpManager
- UserPowerUp.cs와 SceneMove.cs를 넣어준다.

Create Empty를 선택한다.

다음 사진과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/4f61c371-ad33-416e-837e-597524512286)

## 폰트

Font Asset : Maplestory Bold SDF

## ScriptCode
- [ChargePowerUp.cs](#ChargePowerUp)
- [PowerUpInfo.cs](#PowerUpInfo)
- [UserPowerUp.cs](#UserPowerUp)

#### ChargePowerUp
```cs
using UnityEngine;
using UnityEngine.UI;

public class ChargePowerUp : MonoBehaviour
{
    public int NowAccessoryIndex;

    [SerializeField] GameObject[] mAccessory;
    [SerializeField] GameObject mChargeObject;
    [SerializeField] GameObject mActiveObject;
    [SerializeField] Toggle mActiveToggle;
    
    private float[] mUpgradeStat = new float[16] { 0.05f, 1, 0.1f, 0.1f, -0.025f, 0.05f, 0.1f, 0.15f, 1, 0.05f, 0.25f, 0.1f, 0.03f, 0.1f, 0.1f, 1 };
    private float[] mTempSaveStat = new float[16];

    public void Charge()
    {
        if(UserInfo.instance.UserDataSet.Gold > UserInfo.instance.UserDataSet.NowPowerUpCash[NowAccessoryIndex] && UserInfo.instance.UserDataSet.PowerUpLevel[NowAccessoryIndex] != mAccessory[NowAccessoryIndex].GetComponent<PowerUpInfo>().AccessoryMaxLevel)
        {
            UserInfo.instance.ConsumeGold(-UserInfo.instance.UserDataSet.NowPowerUpCash[NowAccessoryIndex]);
            for (int i = 0; i < mAccessory[NowAccessoryIndex].GetComponent<PowerUpInfo>().AccessoryMaxLevel; i++)
            {
                if (UserInfo.instance.UserDataSet.PowerUpLevel[NowAccessoryIndex] == i)
                {
                    mAccessory[NowAccessoryIndex].GetComponent<PowerUpInfo>().AccessoryToggle[i].isOn = true;
                    UserInfo.instance.UpdatePowerUpLevel(NowAccessoryIndex);
                    UserInfo.instance.UpdatePowerUpStat(NowAccessoryIndex, mUpgradeStat[NowAccessoryIndex]);
                    break;
                }
            }
            for (int i = 0; i < 16; i++)
            {
                UserInfo.instance.UpdatePowerUpCash(i);
            }
            mAccessory[NowAccessoryIndex].GetComponent<PowerUpInfo>().AccessoryCash.text = UserInfo.instance.UserDataSet.NowPowerUpCash[NowAccessoryIndex].ToString();
        }
        if(UserInfo.instance.UserDataSet.PowerUpLevel[NowAccessoryIndex] == mAccessory[NowAccessoryIndex].GetComponent<PowerUpInfo>().AccessoryMaxLevel)
        {
            mTempSaveStat[NowAccessoryIndex] = UserInfo.instance.UserDataSet.PowerUpStat[NowAccessoryIndex];
            mChargeObject.SetActive(false);
            mActiveObject.SetActive(true);
        }
    }
    public void Refund()
    {
        for (int i = 0; i < 16; i++)
        {
            for (int j = 0; j < mAccessory[i].GetComponent<PowerUpInfo>().AccessoryMaxLevel; j++)
            {
                mAccessory[i].GetComponent<PowerUpInfo>().AccessoryToggle[j].isOn = false;
            }
            UserInfo.instance.RefundPowerUpLevel(i);
            UserInfo.instance.RefundPowerUpStat(i);
            UserInfo.instance.RefundPowerUpCash(i);
        }
        UserInfo.instance.ConsumeGold(UserInfo.instance.UserDataSet.ConsumedGold);
        UserInfo.instance.RefundGold();
        mAccessory[NowAccessoryIndex].GetComponent<PowerUpInfo>().AccessoryCash.text = UserInfo.instance.UserDataSet.NowPowerUpCash[NowAccessoryIndex].ToString();
        mChargeObject.SetActive(true);
        mActiveObject.SetActive(false);
    }
    public void StatActive()
    {
        if(mActiveToggle.isOn)
        {
            UserInfo.instance.UserDataSet.PowerUpStat[NowAccessoryIndex] = mTempSaveStat[NowAccessoryIndex];
        }
        else
        {
            UserInfo.instance.UserDataSet.PowerUpStat[NowAccessoryIndex] = 0;
        }
    }
}
```

#### PowerUpInfo
```cs
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.EventSystems;
using System.Collections.Generic;
using TMPro;

[System.Serializable]
class PowerUpData
{
    public string Explain;
    public int AccessoryLevel;
}

[System.Serializable]
class PowerUpInfoData
{
    public PowerUpData[] PowerUp;
}

public class PowerUpInfo : MonoBehaviour, IPointerDownHandler
{
    public TMP_Text AccessoryCash;
    public List<Toggle> AccessoryToggle;
    public int AccessoryMaxLevel;

    [SerializeField] int mAccessoryIndex;
    [SerializeField] GameObject mContext;
    [SerializeField] GameObject mExplainBG;

    private Image mThisAccessoryIamge;
    private TMP_Text mThisAccessoryName;
    private Image mAccessoryImage;
    private TMP_Text mAccessoryName;
    private TMP_Text mAccessoryExplain;
    private Button mChargeButton;
    private GameObject mChargeObject;
    private GameObject mActiveObject;
    private PowerUpInfoData mInfoData;
    private string mExplain;

    private void Awake() 
    {
        Transform accessory = mContext.transform.GetChild(mAccessoryIndex - 1);

        mThisAccessoryName = accessory.transform.GetChild(0).GetComponent<TextMeshProUGUI>();
        mThisAccessoryIamge = accessory.transform.GetChild(1).GetComponent<Image>();
        mAccessoryImage = mExplainBG.transform.Find("AccessoryImage").GetComponent<Image>();
        mAccessoryName = mExplainBG.transform.Find("AccessoryName").GetComponent<TextMeshProUGUI>();
        mAccessoryExplain = mExplainBG.transform.Find("AccessoryExplain").GetComponent<TextMeshProUGUI>();
        mChargeObject = mExplainBG.transform.Find("ChargeObject").gameObject;
        mActiveObject = mExplainBG.transform.Find("ActiveObject").gameObject;
        mChargeButton = mChargeObject.transform.Find("ChargeButton").GetComponent<Button>();
        AccessoryCash = mChargeObject.transform.Find("Charge").GetComponent<TextMeshProUGUI>();
        for(int i = 2; i < accessory.transform.childCount; i++)
        {
            AccessoryToggle.Add(accessory.transform.GetChild(i).GetComponent<Toggle>());
        }
    }
    private void Start() 
    {   
        mInfoData = JsonUtility.FromJson<PowerUpInfoData>(Resources.Load<TextAsset>("GameData/ItemExplainDataKorean").ToString());
        this.mExplain = mInfoData.PowerUp[mAccessoryIndex-1].Explain;
        this.AccessoryMaxLevel = mInfoData.PowerUp[mAccessoryIndex-1].AccessoryLevel;

        for (int i = 0; i < UserInfo.instance.UserDataSet.PowerUpLevel[mAccessoryIndex - 1]; i++)
        {
            AccessoryToggle[i].isOn = true;
        }
    }
    public void OnPointerDown(PointerEventData eventData) 
    {
        mAccessoryName.text = mThisAccessoryName.text;
        mAccessoryExplain.text = this.mExplain;
        mAccessoryImage.GetComponent<Image>().sprite = mThisAccessoryIamge.GetComponent<Image>().sprite;
        mChargeButton.GetComponent<ChargePowerUp>().NowAccessoryIndex = mAccessoryIndex - 1;
        AccessoryCash.text = UserInfo.instance.UserDataSet.NowPowerUpCash[mAccessoryIndex - 1].ToString();
        if(UserInfo.instance.UserDataSet.PowerUpLevel[mAccessoryIndex - 1] == AccessoryMaxLevel)
        {
            mChargeObject.SetActive(false);
            mActiveObject.SetActive(true);
        }
        else
        {
            mChargeObject.SetActive(true);
            mActiveObject.SetActive(false);
        }
    }
}
```

#### UserPowerUp
```cs
using UnityEngine;
using TMPro;

public class UserPowerUp : MonoBehaviour
{
    [SerializeField] TMP_Text mMoneyText;

    private void Start()
    {
        SetMoneyText();
    }

    private void Update()
    {
        if(Input.GetKeyDown(KeyCode.Escape))
        {
            GetComponent<SceneMove>().ToBack();
        }
        SetMoneyText();
    }

    private void SetMoneyText()
    {
        mMoneyText.text = UserInfo.instance.UserDataSet.Gold.ToString();
    }
}
```