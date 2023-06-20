# PowerUp

## 목차
* [Script](#Script)
* [BackGround](#BackGround)
* [Achievement](#Achievement)
* [Achi](#Achi)
* [Explain](#Explain)
* [ButtonHide](#ButtonHide)
* [ButtonBack](#ButtonBack)
* [Money](#Money)
* [AchiManager](#AchiManager)
* [폰트](#폰트)
* [ScriptCode](#ScriptCode)

## 완성본
![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/afed3385-0cfe-499e-a269-ad2b5f961d3a)

## 완성 Hierarchy
![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/9f0e8d18-139c-4f68-9b91-c6c6c371ccce)

## Script

#### AchiInfo.cs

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

#### UserAchi.cs
- 필요한 변수 선언
```cs
[SerializeField] TMP_Text mMoneyText;    // Money를 보여줄 수 있는 Text Object
[SerializeField] TMP_Text mAchiText;  // 잠금해체 : 0/39 처럼 보유하고 있는 개수와 총 개수를 보여줄 수 있는 Text Object
[SerializeField] Toggle mCompleteHide; // 완료한 도전과제를 숨길 수 있는 Toggle Object
[SerializeField] GameObject[] mAchiObject; // 모든 도전과제 GameObject Array

private int mAchiCount= 0;                // 보유하고 있는 도전과제의 개수
```

- [ButtonHide](#)를 통해 완료한 도전과제를 보이지 않게 하는 기능
```cs
public void CompleteHide()
{
    if (mCompleteHide.GetComponent<Toggle>().isOn) // 완료한 도전과제를 숨기는 Toggle이 체크 되어 있다면
    {
        for (int i = 1; i <= Constants.MAX_ACHIEVEMENT_NUMBER; i++)
        {
            if (UserInfo.instance.UserDataSet.BAchievements[i]) // 모든 도전과제를 조회해서 완료된 것을 찾는다.
            {
                mAchiObject[i - 1].SetActive(false); // 해당 도전과제를 SetActive로 비활성화 시킨다.
            }
        }
    }
    else // 완료한 도전과제를 숨기는 Toggle이 체크 되어 있지 않다면
    {
        for (int i = 1; i <= Constants.MAX_ACHIEVEMENT_NUMBER; i++)
        {
            if (UserInfo.instance.UserDataSet.BAchievements[i]) // 모든 도전과제를 조회해서 완료된 것을 찾는다.
            {
                mAchiObject[i - 1].SetActive(true); // 해당 도전과제를 SetActive로 활성화 시킨다.
            }
        }
    }
}
```

- [MoneyText](#MoneyText)를 UserInfo 클래스에서 정보를 가져와 출력하는 기능
```cs
private void SetMoneyText(){
    mMoneyText.text = UserInfo.instance.UserDataSet.Gold.ToString();
}
```

- [AchiName](#AchiName)에 UserInfo 클래스에서 Achievement의 총 개수와 획득하고 있는 개수 정보를 가져와 출력하는 기능
```cs
private void SetCollectionText()
{
    for(int i = 0; i < Constants.MAX_ACHIEVEMENT_NUMBER; i++)
    {
        if(UserInfo.instance.UserDataSet.BAchievements[i])
        {
            mAchiCount++;
        }
    }
    mAchiText.text = "잠금 해제됨 : " + mAchiCount.ToString() + " / " + Constants.MAX_ACHIEVEMENT_NUMBER;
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

## Achievement
- 도전과제를 나열한 것

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/6afd3d39-c49d-4291-a8c0-0d6c55907835)

Hierarchy에서 AchiBG안에 Achi, Scroll View, ExplainBG를 넣는다.

#### AchiBG
- 도전과제 배경

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/7059b861-b3fa-4796-9276-4ebf273d60e9)

#### AchiName
- 도전과제가 총 몇 개 있는지 출력

UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/41e1266a-e212-4ff9-9c2a-21a95723dba6)

#### ScrollView
UI - ScrollView를 선택한다.

다음 그림과 같이 세팅한다.

![4](https://user-images.githubusercontent.com/102153681/216618031-713fbdf9-0657-49a4-b95f-ca84d04c0d48.PNG)

Viewport

다음 그림과 같이 세팅한다.

![9](https://user-images.githubusercontent.com/102153681/216618372-7893772c-d41a-41b7-be38-d831f9965527.PNG)

Content
- Content안에 [Achi](#Achi)를 넣는다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/98d66a59-7400-4e82-8cc4-89865030cb9e)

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

## Achi
- Scroll View의 Content 내용이다.
- Toggle, Text, Image로 구성되어 있다.
- [AchiInfo.cs](#AchiInfo) script와 연결된다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/82377667-e45e-49c8-8429-e1fe86a02fef)

UI - Toggle를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/3c8ca97c-1685-4a94-a0fa-7d90df131264)

#### Background
- Toggle의 배경이다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/560a472e-4afd-4b21-ae41-7db0010aa256)

Checkmark
- Toggle의 체크표시다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/a7489f5c-d898-4839-b7d0-91ec86c95faa)

#### ObtainExplain
- 해당 도전과제의 획득조건이다.

UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/5e562274-7fad-4162-8a19-1d02a204ee6a)

#### AchiImage
- 해당하는 도전과제 이미지다.

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/9bbbbb98-3d2f-47ea-a201-508c5cfe9e52)

## Explain
- 마우스를 올리면 해당하는 도전과제에 대한 설명 출력

Hierarchy에서 ExplainBG안에 AchiImage, AchiName, AchiExplain, AchiObtain을 넣는다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/5525d794-1f13-40e3-8ffe-bd2e8db41a0a)

#### ExplainBG
UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/f48a8ded-2b72-4570-b428-7a571e21b0df)

#### AchiImage
UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/c6abc384-7f67-46d2-a50f-284afc5e7002)

#### AchiName
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/28d2152e-fc22-4545-adea-5ef800430ba0)

#### AchiExplain
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/edc2f9df-1637-4a67-9cb7-1d46db9abd22)

#### AchiObtain
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/eb847484-39a7-40f1-9620-70d2a285d78f)

## ButtonHide
- 완료된 도전과제를 숨기는 Toggle

Hierarchy에서 ButtonHide안에 Text(TMP), Toggle을 넣는다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/06fb6e96-4751-4f39-8a1a-f7090f060f9a)

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/df608090-e67c-43f6-91cf-caeefc1cd1ed)

#### Text(TMP)
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/a32c52aa-cfc9-4aae-9912-21544461d2c5)

#### Toggle
UI - Toggle를 선택한다.

AchiManager의 CompleteHide를 Toggle에 넣어준다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/925bd90c-a489-4bf1-a58a-9e8bf99f790b)

Background

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/c04a1ee9-5958-4fdb-b008-a907c8e1fbc4)

Checkmark

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/0a792a6e-e543-4346-b489-a1d6a0b748c8)

## ButtonBack
- 뒤로 가기 버튼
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

## AchiManager
- UserAchi.cs와 SceneMove.cs를 넣어준다.

Create Empty를 선택한다.

다음 사진과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/9410acd5-7516-476c-bebe-6b4f748fb421)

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