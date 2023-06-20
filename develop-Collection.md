# Colltection

## 목차
* [Script](#Script)
* [BackGround](#BackGround)
* [Collection](#Collection)
* [Item](#Item)
* [Explain](#Explain)
* [ButtonBack](#ButtonBack)
* [Money](#Money)
* [CollectionManager](#CollectionManager)
* [폰트](#폰트)
* [ScriptCode](#ScriptCode)

## 완성본
![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/81e05521-7108-4fa9-9f43-72e425c52c53)

## 완성 Hierarchy
![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/3cd54ee8-d0c3-435e-8cfe-49a97c885de6)

## Script

#### CollectionItemInfo.cs

- 필요한 변수 선언
```cs
[SerializeField] int mItemIndex;           // 해당 Item별 인덱스로 각 Item을 구분한다.
[SerializeField] GameObject mContext;      // Item을 Child로 가지고 있는 Parent Component
[SerializeField] GameObject mExplainBG;    // 해당 아이템을 설명할 Image, Name, Explain을 담고 있는 Parent Component
[SerializeField] Sprite mBlackImage;       // 획득하지 않았을 때 보여주는 Rank == Black 이미지
[SerializeField] Sprite mGreenImage;       // 획득하지 않았을 때 보여주는 Rank == Green 이미지
[SerializeField] Sprite mPinkImage;        // 획득하지 않았을 때 보여주는 Rank == Pink 이미지
[SerializeField] Sprite mPurpleImage;      // 획득하지 않았을 때 보여주는 Rank == Purple 이미지

private Image mExplainBGItemImage;         // Explain의 ItemImage를 구성하는 ExplainBG의 Child인 Image Component
private TMP_Text mExplainBGItemName;       // Explain의 ItemName를 구성하는 ExplainBG의 Child인 Text Component
private TMP_Text mExplainBGItemExplain;    // Explain의 ItemExplain를 구성하는 ExplainBG의 Child인 Text Component

private CollectionInfoData mInfoData;      // Json파일에서 받아올 정보를 저장하는 변수
private Image mThisItemImage;              // 해당 Item의 Image
private string mItemName;                  // 해당 Item의 Name
private string mExplain;                   // 해당 Item의 Explain
private string mRank;                      // 해당 Item의 Rank

private void Awake()                       // Inspector창에서 하나하나 Object를 넣어주는 일을 줄이기 위한 Find 기능
{
    Transform item = mContext.transform.GetChild(mItemIndex - 1); // Parent인 Context의 Child 중 해당 Index를 통해 찾으면 해당하는 Item을 찾을 수 있다.
    mThisItemIamge = item.transform.GetComponent<Image>(); // 해당하는 Item의 Image Component를 찾는다.
    mExplainBGItemName = mExplainBG.transform.Find("ItemName").GetComponent<TextMeshProUGUI>(); // ExplainBG의 Child에서 필요한 Component를 Find한다.
    mExplainBGItemExplain = mExplainBG.transform.Find("ItemExplain").GetComponent<TextMeshProUGUI>(); // ExplainBG의 Child에서 필요한 Component를 Find한다.
    mExplainBGItemImage = mExplainBG.transform.Find("ItemImage").GetComponent<Image>(); // ExplainBG의 Child에서 필요한 Component를 Find한다.
}
```

- [item](#Item)에서 마우스를 올리면 해당하는 정보가 [Explain](#Explain)에 적용되도록 하는 기능
```cs
public void OnPointerEnter(PointerEventData eventData) {
    mExplainBGItemName.text = this.mItemName;
    mExplainBGItemExplain.text = this.mExplain;
    mExplainBGItemImage.GetComponent<Image>().sprite = mThisItemImage.GetComponent<Image>().sprite;
}
```

- 획득하지 못한 Collection일 경우 해당하는 그림을 보여주는 기능
```cs
if (!UserInfo.instance.UserDataSet.Collection[mItemIndex]) {
    this.mItemName = "???";
    this.mExplain = "아직 발견하지 못했습니다.";
    if(this.mRank == "black"){
        mThisItemImage.GetComponent<Image>().sprite = mBlackImage;
    }
    else if(this.mRank == "green"){
        mThisItemImage.GetComponent<Image>().sprite = mGreenImage;
    }
    else if(this.mRank == "pink"){
        mThisItemImage.GetComponent<Image>().sprite = mPinkImage;
    }
    else{
        mThisItemImage.GetComponent<Image>().sprite = mPurpleImage;
    }
}
```

- [Json 파일에서 정보를 불러오는 기능](https://github.com/SUST22Unity/HumanSurvival/wiki/explain-Using-Json-Data#Collection)

#### UserColltection.cs
- 필요한 변수 선언
```cs
[SerializeField] TMP_Text mMoneyText;    // Money를 보여줄 수 있는 Text Object
[SerializeField] TMP_Text mCollectText;  // Collection : 0/60 처럼 보유하고 있는 개수와 총 개수를 보여줄 수 있는 Text Object

private int mCollectionCount = 0;                // 보유하고 있는 Collection의 개수
```

- [MoneyText](#MoneyText)를 UserInfo 클래스에서 정보를 가져와 출력하는 기능
```cs
private void SetMoneyText(){
    mMoneyText.text = UserInfo.instance.UserDataSet.Gold.ToString();
}
```

- [CollectionName](#CollectionName)에 UserInfo 클래스에서 Collection의 총 개수와 획득하고 있는 개수 정보를 가져와 출력하는 기능
```cs
private void SetCollectionText(){
    for(int i = 0; i < Constants.MaxCollectionNumber; i++){
        if(UserInfo.instance.UserDataSet.Collection[i]){
            mCollectionCount++;
        }
    }
    mCollectText.text = "Collection : " + mCollectionCount.ToString() + " / " + Constants.MaxCollectionNumber;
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

## Collection
- 컬렉션을 나열한 것

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/c2e57499-3238-4d47-8a3a-d72d442d0a4f)

Hierarchy에서 CollectionBG안에 Collection, Scroll View, ExplainBG를 넣는다.

#### CollectionBG
- 컬렉션 배경

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/c4323047-b11a-474c-b9dc-f3218c3e715f)

#### CollectionName
- 컬렉션이 총 몇 개 있는지 출력

UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/d66c4d87-6c81-4b61-acd3-b0ea0a620da3)

#### ScrollView
UI - ScrollView를 선택한다.

다음 그림과 같이 세팅한다.

![4](https://user-images.githubusercontent.com/102153681/216618031-713fbdf9-0657-49a4-b95f-ca84d04c0d48.PNG)

Viewport

다음 그림과 같이 세팅한다.

![9](https://user-images.githubusercontent.com/102153681/216618372-7893772c-d41a-41b7-be38-d831f9965527.PNG)

Content
- Content안에 [item](#Item)을 넣는다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/4d614f0a-a3a0-4d04-8270-4cdfa5e1bdc1)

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
- [CollectionItemInfo.cs](#CollectionItemInfo) script와 연결된다.

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/b9e0b279-4623-4322-a05b-d2718fc33e72)

## Explain
- 마우스를 올리면 해당하는 Collection에 대한 설명 출력

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/07e34278-8fa7-47d8-88a6-ce3e3eb1e04f)

#### ExplainBG
UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216556441-adaeeb81-e024-45e7-bb76-0a0660888dad.png" width="400">

#### ItemImage
UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/02e5f67f-29d7-45dc-a5fb-483f75999578)

#### ItemName
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/5cc03220-fd19-4536-801c-5a044b6e2feb)

#### ItemExplain
UI - Text-TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/9dadece6-1a1a-40c9-8b49-13efcb185b4a)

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

## CollectionManager
- UserCollection.cs와 SceneMove.cs를 넣어준다.

Create Empty를 선택한다.

다음 사진과 같이 세팅한다.

![image](https://github.com/SUST22Unity/HumanSurvival/assets/102153681/127e40e3-f14f-44b9-8138-ad5188d5140f)

## 폰트

Font Asset : Maplestory Bold SDF

## ScriptCode
- [CollectionItemInfo.cs](#CollectionItemInfo)
- [UserColltection.cs](#UserColltection)

#### CollectionItemInfo
```cs
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.EventSystems;
using TMPro;

[System.Serializable]
class CollectionInfo
{
    public string Name;
    public string Explain;
    public string Rank;
}

[System.Serializable]
class CollectionInfoData
{
    public CollectionInfo[] Collection;
}

public class CollectionItemInfo : MonoBehaviour, IPointerEnterHandler
{
    [SerializeField] int mItemIndex;
    [SerializeField] GameObject mContext;
    [SerializeField] GameObject mExplainBG;
    [SerializeField] Sprite mBlackImage;
    [SerializeField] Sprite mGreenImage;
    [SerializeField] Sprite mPinkImage;
    [SerializeField] Sprite mPurpleImage;

    private Image mThisItemIamge;
    private Image mExplainBGItemImage;
    private TMP_Text mExplainBGItemName;
    private TMP_Text mExplainBGItemExplain;

    private CollectionInfoData mInfoData;
    private string mItemName;
    private string mExplain;
    private string mRank;

    private void Awake() 
    {
        Transform item = mContext.transform.GetChild(mItemIndex - 1);
        mThisItemImage = item.transform.GetComponent<Image>();
        mExplainBGItemName = mExplainBG.transform.Find("ItemName").GetComponent<TextMeshProUGUI>();
        mExplainBGItemExplain = mExplainBG.transform.Find("ItemExplain").GetComponent<TextMeshProUGUI>();
        mExplainBGItemImage = mExplainBG.transform.Find("ItemImage").GetComponent<Image>();
    }

    private void Start(){
        mInfoData = JsonUtility.FromJson<CollectionInfoData>(Resources.Load<TextAsset>("GameData/ItemExplainDataKorean").ToString());
        this.mItemName = mInfoData.Collection[mItemIndex-1].Name;
        this.mExplain = mInfoData.Collection[mItemIndex-1].Explain;
        this.mRank = mInfoData.Collection[mItemIndex-1].Rank;

        
        if (!UserInfo.instance.UserDataSet.Collection[mItemIndex]) {
            this.mItemName = "???";
            this.mExplain = "아직 발견하지 못했습니다.";
            if(this.mRank == "black"){
                mThisItemImage.GetComponent<Image>().sprite = mBlackImage;
            }
            else if(this.mRank == "green"){
                mThisItemImage.GetComponent<Image>().sprite = mGreenImage;
            }
            else if(this.mRank == "pink"){
                mThisItemImage.GetComponent<Image>().sprite = mPinkImage;
            }
            else{
                mThisItemImage.GetComponent<Image>().sprite = mPurpleImage;
            }
        }
    }
    public void OnPointerEnter(PointerEventData eventData) {
        mExplainBGItemName.text = this.mItemName;
        mExplainBGItemExplain.text = this.mExplain;
        mExplainBGItemImage.GetComponent<Image>().sprite = mThisItemImage.GetComponent<Image>().sprite;
    }
}
```

#### UserColltection
```cs
using UnityEngine;
using UnityEngine.SceneManagement;
using TMPro;

public class UserCollection : MonoBehaviour
{
    [SerializeField] TMP_Text mMoneyText;
    [SerializeField] TMP_Text mCollectText;

    int mCollectionCount = 0;

    private void Start()
    {
        SetMoneyText();
        SetCollectionText();
    }

    private void Update()
    {
        if(Input.GetKeyDown(KeyCode.Escape)){
            GetComponent<SceneMove>().ToBack();
        }
    }

    private void SetMoneyText(){
        mMoneyText.text = UserInfo.instance.UserDataSet.Gold.ToString();
    }

    private void SetCollectionText(){
        for(int i = 0; i < Constants.MaxCollectionNumber; i++){
            if(UserInfo.instance.UserDataSet.Collection[i]){
                mCollectionCount++;
            }
        }
        mCollectText.text = "Collection : " + mCollectionCount.ToString() + " / " + Constants.MaxCollectionNumber;
    }
}
```

