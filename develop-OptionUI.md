# OptionUI

## 목차
* [Script](#Script)
* [Canvas](#Canvas)
* [OptionUI](#OptionUI)
* [Items](#Items)
* [Stat](#Stat)
* [Option](#Option)
* [Button](#Button)
* [폰트](#폰트)
* [ScriptCode](#ScriptCode)

## 완성본
![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/5999a7f5-03a0-471c-988e-97b17f59f278)

## 완성 Hierarchy
- OptionUI는 Prefab이다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/9ae73ba4-0d3f-48e1-bbf9-ee92d8ba2924)

## Script
- 알게된 점 : Time.timeScale이 0이면 게임이 멈추고 1이면 1배속으로 게임 시간이 흘러간다.

- 변수 선언
```cs
[SerializeField] MiniLevels[] mWeaponLevelsUI;       // Items의 Weapon의 Level을 표시해주는 Object
[SerializeField] Image[] mOwnWeaponImages;           // Items의 Weapon의 Image를 표시해주는 Object
[SerializeField] MiniLevels[] mAccessoryLevelsUI;    // Items의 Accessory의 Level을 표시해주는 Object
[SerializeField] Image[] mOwnAccessoryImages;        // Items의 Accessory의 Image를 표시해주는 Object
 
[SerializeField] GameObject mItemUI;                 // Items Object
[SerializeField] GameObject mStatUI;                 // Stat Object
[SerializeField] GameObject mOptionPageUI;           // OptionPage Object
[SerializeField] GameObject mOptionButtonUI;         // Option(옵션) Button Object
[SerializeField] GameObject mBackButtonUI;           // Back(계속하기) Button Object
[SerializeField] GameObject mQuitButtonUI;           // Quit(종료) Button Object
[SerializeField] GameObject mPlayer;                 // Player Object

[SerializeField] TextMeshProUGUI mStatVarText;       // Stat Value를 표시하는 Object

[SerializeField] Sprite[] mWeaponImages;             // Weapon별 이미지
[SerializeField] Sprite[] mAccessoryImages;          // Accessory별 이미지
[SerializeField] Sprite[] mEtcImages;                // etc별 이미지
[SerializeField] Sprite[] mMiniLevelImages;          // MiniLevel의 이미지
```

- Scene이 시작시 OptionUI를 감추는 코드
```cs
private void Awake()
{
    mItemUI.SetActive(false);
    mStatUI.SetActive(false);
    mOptionPageUI.SetActive(false);
    mOptionButtonUI.SetActive(false);
    mBackButtonUI.SetActive(false);
    mQuitButtonUI.SetActive(false);
    UnSetItemUI();
}
```

- Esc키를 이용해 OptionUI를 열고 닫는 코드
```cs
private void Update()
{
    if(Input.GetKeyDown(KeyCode.Escape))
    {
        if(!mbPauseGame)
        {
            var weapons = GameManager.instance.EquipManageSys.Weapons;
            var accessories = GameManager.instance.EquipManageSys.Accessories;
            var characterStats =  GameManager.instance.CharacterStats;
            Time.timeScale = 0f;     // 시간을 멈추게 하는 코드
            mItemUI.SetActive(true);
            mStatUI.SetActive(true);
            mOptionButtonUI.SetActive(true);
            mBackButtonUI.SetActive(true);
            SetItemUI(weapons, accessories);
            SetStatUI(characterStats);
            mPlayer.GetComponent<PlayerMovement>().enabled = false;
            mbPauseGame = true;
        }
        else
        {
            mItemUI.SetActive(false);
            mStatUI.SetActive(false);
            mOptionPageUI.SetActive(false);
            mOptionButtonUI.SetActive(false);
            mBackButtonUI.SetActive(false);
            mQuitButtonUI.SetActive(false);
            Time.timeScale = 1f;    // 시간을 다시 흐르게 하는 코드
            mPlayer.GetComponent<PlayerMovement>().enabled = true;
            mbPauseGame = false;
        }
        
    }
}
```

- [계속하기 버튼](#BackButton)이 실행하는 Resume 코드
```cs
public void Resume()
{
    if(EventSystem.current.IsPointerOverGameObject())
    {  
        mItemUI.SetActive(false);
        mStatUI.SetActive(false);
        mOptionPageUI.SetActive(false);
        mOptionButtonUI.SetActive(false);
        mBackButtonUI.SetActive(false);
        mQuitButtonUI.SetActive(false);
        Time.timeScale = 1f;
        mPlayer.GetComponent<PlayerMovement>().enabled = true;
    }
}
```

- [Items](#Items)를 세팅하는 코드
```cs
public void SetItemUI(List<Weapon> weapons, List<Accessory> accessories)
{
    SetWeaponUI(weapons);
    SetAccessoryUI(accessories);
}
private void SetWeaponUI(List<Weapon> weapons)
{
    for (int i = 0; i < weapons.Count; i++)
    {
        mOwnWeaponImages[i].sprite = mWeaponImages[weapons[i].WeaponIndex];
        mOwnWeaponImages[i].enabled = true;

        int j = 0;
        for (; j < weapons[i].WeaponLevel; j++)
        {
            mWeaponLevelsUI[i].MiniLevel[j].sprite = mMiniLevelImages[1];
            mWeaponLevelsUI[i].MiniLevel[j].enabled = true;
        }
        for (; j < weapons[i].WeaponMaxLevel; j++)
        {
            mWeaponLevelsUI[i].MiniLevel[j].sprite = mMiniLevelImages[0];
            mWeaponLevelsUI[i].MiniLevel[j].enabled = true;
        }
    }
}
private void SetAccessoryUI(List<Accessory> accessories)
{
    for (int i = 0; i < accessories.Count; i++)
    {
        mOwnAccessoryImages[i].sprite = mAccessoryImages[accessories[i].AccessoryIndex];
        mOwnAccessoryImages[i].enabled = true;

        int j = 0;
        for (; j < accessories[i].AccessoryLevel; j++)
        {
            mAccessoryLevelsUI[i].MiniLevel[j].sprite = mMiniLevelImages[1];
            mAccessoryLevelsUI[i].MiniLevel[j].enabled = true;
        }
        for (; j < accessories[i].AccessoryMaxLevel; j++)
        {
            mAccessoryLevelsUI[i].MiniLevel[j].sprite = mMiniLevelImages[0];
            mAccessoryLevelsUI[i].MiniLevel[j].enabled = true;
        }
    }
}
```

- [Stat](#Stat)을 세팅하는 코드 -> Stat과 관련된 [문서](https://github.com/SeoulTechTCPGame/HumanSurvival/wiki/explain-Stat)
```cs
public void SetStatUI(float[] characterStats)
{
    mStatVarText.text =
        (GameManager.instance.CharacterData.MaxHealth * characterStats[(int)Enums.EStat.MaxHealth]).ToString() + "\n" +
        ((int)(characterStats[(int)Enums.EStat.Recovery] * 10) == 0 ? "-" : "+" +(characterStats[(int)Enums.EStat.Recovery]).ToString()) + "\n" +
        ((int)(characterStats[(int)Enums.EStat.Armor]) == 0 ? "-" : "+" + ((int)(characterStats[(int)Enums.EStat.Armor])).ToString()) + "\n" +
        ((int)((characterStats[(int)Enums.EStat.MoveSpeed] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.MoveSpeed] - 1) * 100 )).ToString() + "%") + "\n\n" +
        ((int)((characterStats[(int)Enums.EStat.Might] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Might] - 1) * 100 )).ToString() + "%") + "\n" +
        ((int)((characterStats[(int)Enums.EStat.ProjectileSpeed] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.ProjectileSpeed] - 1) * 100 )).ToString() + "%") + "\n" +
        ((int)((characterStats[(int)Enums.EStat.Duration] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Duration] - 1) * 100 )).ToString() + "%") + "\n" +
        ((int)((characterStats[(int)Enums.EStat.Area] - 1) * 100 ) == 0 ? "-" : ((int)((characterStats[(int)Enums.EStat.Area] - 1)) == 0 ? "+" + ((int)((characterStats[(int)Enums.EStat.Area] - 1) * 100)).ToString() + "%" : "+" + ((int)(characterStats[(int)Enums.EStat.Area] * 100)).ToString() + "%")) + "\n\n" + // 초기 공격 범위가 1이 아닌 4일 때 즉 400% 일 때 300%로 표기되는 것을 막기 위해서 if문 하나 더 사용
        ((int)((characterStats[(int)Enums.EStat.Cooldown] - 1) * 100 ) == 0 ? "-" : ((int)((characterStats[(int)Enums.EStat.Cooldown] - 1) * 100 )).ToString() + "%") + "\n" +
        ((int)(characterStats[(int)Enums.EStat.Amount]) == 0 ? "-" : "+" + ((int)(characterStats[(int)Enums.EStat.Amount])).ToString()) + "\n" +
        ((int)(characterStats[(int)Enums.EStat.Revival]) == 0 ? "-" : "+" + ((int)(characterStats[(int)Enums.EStat.Revival])).ToString()) + "\n" +
        ((int)((characterStats[(int)Enums.EStat.Magnet] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Magnet] - 1) * 100 )).ToString() + "%") + "\n\n" +
        ((int)((characterStats[(int)Enums.EStat.Luck] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Luck] - 1) * 100 )).ToString() + "%") + "\n" +
        ((int)((characterStats[(int)Enums.EStat.Growth] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Growth] - 1) * 100 )).ToString() + "%") + "\n" +
        ((int)((characterStats[(int)Enums.EStat.Greed] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Greed] - 1) * 100 )).ToString() + "%") + "\n" +
        ((int)((characterStats[(int)Enums.EStat.Curse] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Curse] - 1) * 100 )).ToString() + "%") + "\n\n" +
        ((int)(characterStats[(int)Enums.EStat.Reroll]) == 0 ? "-" : "+" + ((int)(characterStats[(int)Enums.EStat.Reroll])).ToString()) + "\n" +
        ((int)(characterStats[(int)Enums.EStat.Skip]) == 0 ? "-" : "+" + ((int)(characterStats[(int)Enums.EStat.Skip])).ToString()) + "\n" +
        ((int)(characterStats[(int)Enums.EStat.Banish]) == 0 ? "-" : "+" + ((int)(characterStats[(int)Enums.EStat.Banish])).ToString());
}
```

- Sound와 EffectSound를 조절하는 코드
```cs
private void Start()
{
    // 저장된 볼륨 값 로드
    SoundManager soundManager = SoundManager.instance;

    // defaultPanel의 자식 요소들을 가져와서 슬라이더를 초기화
    Slider[] sliders = mOptionPageUI.GetComponentsInChildren<Slider>();
    foreach (Slider slider in sliders)
    {
        switch (slider.name)
        {
            case "BgmSlider":
                slider.value = soundManager.BgmVolume;
                slider.onValueChanged.AddListener(OnBgmVolumeChanged);
                break;
            case "SoundEffectSlider":
                slider.value = soundManager.SoundEffectVolume;
                slider.onValueChanged.AddListener(OnSoundEffectVolumeChanged);
                break;
        }
    }
}
private void OnBgmVolumeChanged(float value)
{
    SoundManager soundManager = SoundManager.instance;
    soundManager.BgmVolume = value;
    Debug.Log(soundManager.BgmVolume);
}
private void OnSoundEffectVolumeChanged(float value)
{
    SoundManager soundManager = SoundManager.instance;
    soundManager.SoundEffectVolume = value;
    Debug.Log(soundManager.SoundEffectVolume);
}
```

## Canvas
- OptionUI를 표시할 수 있는 Canvas

UI - Canvas를 선택한다.

InGame Scene에는 UI가 많으니 하나의 Canvas에 UI Prefab을 넣는다.

다음 그림과 같이 적용시킨다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/d4d96234-0be7-4a7f-b031-ab1ca2347230)

## OptionUI
- OptionUI를 구성하는 parnet Object
- [OptionUIManager.cs](#OptionUIManagercs) script와 연결된다.

Create Empty를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/256294bd-7600-4f8b-9360-2e090a722d26)

## Items
- 현재 보유하고 있는 무기, 장신구를 표시

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/caaffec4-a919-4471-8b27-f2943136d604)

Create Empty Children을 선택한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/17980408-22a7-44f7-b7a5-0330f42cf36f)

### ItemUI

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/0fce9e60-f53c-48f5-af2e-74c80efe0415)

#### WeaponLevels

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/4da68429-2d58-4480-a5e3-cb6f15ebc60e)

Create Empty Children을 선택한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/0000b917-6f5b-420d-8771-30874ce99b64)

WeaponLevel

Create Empty Children을 선택한다.

Horizontal Layout Group Component를 추가한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/2a8598ee-50b2-4e4f-89cd-b6c395ea0ed8)

WeaponGrid 6개

Create Empty Children을 선택한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/83e92ae9-dbd6-49be-b97d-8da3a141dfd9)

WeaponMiniLevel 9개

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/6e42e26e-04ce-4fbe-a890-2ead139ceb42)

#### Weapons

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/69c58e17-18a2-48fe-9091-8727c02b8373)

Create Empty Children을 선택한다.

Horizontal Layout Group Component를 추가한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/77873c2f-0b6a-4b22-b5aa-909a26812246)

Weapon 6개

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/aa7b3d4a-c6b0-419e-b3ce-584a33466a1f)

#### AccessoryLevels

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/da1a8af3-7716-4078-a8e7-579a4485d033)

Create Empty Children을 선택한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/1e07008e-1a65-4980-8afc-65d0116282c3)

AccessoryLevel

Create Empty Children을 선택한다.

Horizontal Layout Group Component를 추가한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/b4e6d528-160b-475b-90a9-3e9942ccc308)

AccessoryGrid 6개

Create Empty Children을 선택한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/8532d23c-08f5-457f-a86a-288a74cd6b76)

AccessoryMiniLevel 9개

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/632414ce-1010-4e8b-bf83-fd2d00fd89f1)

#### Accessories

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/6ef34f44-8352-4a20-a972-00036a0134ed)

Create Empty Children을 선택한다.

Horizontal Layout Group Component를 추가한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/ea0519f6-4bb2-43db-af2f-e0828eaac495)

Accessory 6개

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/94416cbd-cf85-49b7-a019-3a5bd9fd1944)

## Stat
- 현재 player의 stat을 표시

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/59f1945d-f6ed-4c4f-bd3d-f054e0c395e8)

Create Empty Children을 선택한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/f8c1cdf1-47dd-4113-812a-0bcf6d485170)

### StatUI

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/61e37698-6982-4bbe-aa50-cff56b23e0fb)

#### StatName

UI - TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/f96c6a34-b667-4e09-b25d-42fa721d38c8)

#### StatVar

UI - TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/01f2cacf-86ea-4258-9d51-066e5a094201)

## Option
- [OptionPage](#OptionPage) 표시

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/1e40afde-1a85-4b4f-9857-2c2af3bc1aa0)

Create Empty Children을 선택한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/2237bb5e-5dad-4147-b75b-b88ce075b044)

### OptionPage

UI - Image를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/9f401fe2-23fe-4273-bd34-699d99edc366)

#### SoundControl

Create Empty Children을 선택한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/e6dc0cbd-3bde-4c8f-aaec-8c8dd646e72d)

Label

UI - TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/8cb03810-39e0-43c4-b209-0f566c4b71d5)

SoundControlBar

UI - Slider를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/ba19073c-3f1f-4e29-aefb-91b238723408)

#### MusicControl

Create Empty Children을 선택한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/5b5ec7dd-1adb-4741-9416-02ca8b43f86f)

Label

UI - TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/66e52e9c-8604-4997-b0df-bdeb9484ed2f)

MusicControlBar

UI - Slider를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/5e9016c1-f93c-4777-bd43-dfcfe8ec35e9)

#### VFXShow

UI - Toggle을 선택한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/ff8cdf08-3bd2-47e3-bc98-feba7e05482a)

Label

UI - TextMeshPro를 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/17124273-25c1-4330-984e-aeb13a0b2ff5)

Background

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/a0e362af-0ad0-41b0-9736-7bb406a5e7de)

#### DamageShow

UI - Toggle을 선택한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/d4192c4f-9829-492d-9b3c-7b577483a126)

Label

UI - TextMeshPro를 선택한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/592669af-b9ad-4a18-876d-f5ddaaa150e7)

다음 그림과 같이 세팅한다.

Background

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/a0e362af-0ad0-41b0-9736-7bb406a5e7de)

## Button
- [Option](#OptionButton), [Back](#BackButton), [Quit](#QuitButton) 버튼

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/48d86e0a-f144-4df2-ae3e-f2f95f022347)
![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/f60d315d-9b53-4cf8-acb8-41d3f557bc16)
![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/180e9639-d5ec-4876-84d2-5b4e7588b35d)

Create Empty Children을 선택한다.
 
다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/eac35bd1-28c2-459a-b376-58ccd30baf60)

#### OptionButton

UI - Button-TextMeshPro을 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/42d8b238-f7df-4c45-864c-ed8027311de6)
![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/56d13c22-2cbc-4b3e-b922-c040355e2c68)

Text

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/d3f9dde1-eff3-4e12-8386-0046cf2ca146)

#### BackButton

UI - Button-TextMeshPro을 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/a4c3c57a-1296-4a47-b0bb-5a9359dd3f17)
![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/7a600971-6430-477b-8a68-53961d6393d5)

Text

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/2d232775-b454-4bf9-be9a-e21188618f73)

#### QuitButton

UI - Button-TextMeshPro을 선택한다.

다음 그림과 같이 세팅한다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/6d4fb2ef-5215-4d32-a048-990175af4b90)
![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/15db6477-c0ba-403e-9cfa-af4fe2d025fe)

Text

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/7eb8fbe9-d0e7-4984-bd01-339a6a1820dd)

## ScriptCode

#### OptionUIManager.cs
```cs
using System.Collections.Generic;
using TMPro;
using UnityEngine;
using UnityEngine.EventSystems;
using UnityEngine.UI;

public class OptionUIManager : MonoBehaviour
{
    [SerializeField] MiniLevels[] mWeaponLevelsUI;
    [SerializeField] Image[] mOwnWeaponImages;
    [SerializeField] MiniLevels[] mAccessoryLevelsUI;
    [SerializeField] Image[] mOwnAccessoryImages;

    [SerializeField] GameObject mItemUI;
    [SerializeField] GameObject mStatUI;
    [SerializeField] GameObject mOptionPageUI;
    [SerializeField] GameObject mOptionButtonUI;
    [SerializeField] GameObject mBackButtonUI;
    [SerializeField] GameObject mQuitButtonUI;
    [SerializeField] GameObject mPlayer;

    [SerializeField] TextMeshProUGUI mStatVarText;

    [SerializeField] Sprite[] mWeaponImages;
    [SerializeField] Sprite[] mAccessoryImages;
    [SerializeField] Sprite[] mEtcImages;
    [SerializeField] Sprite[] mMiniLevelImages;

    private bool mbPauseGame = false;

    private void Awake()
    {
        mItemUI.SetActive(false);
        mStatUI.SetActive(false);
        mOptionPageUI.SetActive(false);
        mOptionButtonUI.SetActive(false);
        mBackButtonUI.SetActive(false);
        mQuitButtonUI.SetActive(false);
        UnSetItemUI();
    }
    private void Start()
    {
        // 저장된 볼륨 값 로드
        SoundManager soundManager = SoundManager.instance;

        // defaultPanel의 자식 요소들을 가져와서 슬라이더를 초기화
        Slider[] sliders = mOptionPageUI.GetComponentsInChildren<Slider>();
        foreach (Slider slider in sliders)
        {
            switch (slider.name)
            {
                case "BgmSlider":
                    slider.value = soundManager.BgmVolume;
                    slider.onValueChanged.AddListener(OnBgmVolumeChanged);
                    break;
                case "SoundEffectSlider":
                    slider.value = soundManager.SoundEffectVolume;
                    slider.onValueChanged.AddListener(OnSoundEffectVolumeChanged);
                    break;
            }
        }
    }
    private void Update()
    {
        if(Input.GetKeyDown(KeyCode.Escape))
        {
            if(!mbPauseGame)
            {
                var weapons = GameManager.instance.EquipManageSys.Weapons;
                var accessories = GameManager.instance.EquipManageSys.Accessories;
                var characterStats =  GameManager.instance.CharacterStats;
                Time.timeScale = 0f;
                mItemUI.SetActive(true);
                mStatUI.SetActive(true);
                mOptionButtonUI.SetActive(true);
                mBackButtonUI.SetActive(true);
                SetItemUI(weapons, accessories);
                SetStatUI(characterStats);
                mPlayer.GetComponent<PlayerMovement>().enabled = false;
                mbPauseGame = true;
            }
            else
            {
                mItemUI.SetActive(false);
                mStatUI.SetActive(false);
                mOptionPageUI.SetActive(false);
                mOptionButtonUI.SetActive(false);
                mBackButtonUI.SetActive(false);
                mQuitButtonUI.SetActive(false);
                Time.timeScale = 1f;
                mPlayer.GetComponent<PlayerMovement>().enabled = true;
                mbPauseGame = false;
            }
            
        }
    }
    public void Resume()
    {
        if(EventSystem.current.IsPointerOverGameObject())
        {  
            mItemUI.SetActive(false);
            mStatUI.SetActive(false);
            mOptionPageUI.SetActive(false);
            mOptionButtonUI.SetActive(false);
            mBackButtonUI.SetActive(false);
            mQuitButtonUI.SetActive(false);
            Time.timeScale = 1f;
            mPlayer.GetComponent<PlayerMovement>().enabled = true;
        }
    }
    public void UnSetItemUI()
    {
        foreach (var image in mOwnWeaponImages)
        {
            image.enabled = false;
        }
        foreach (var weaponslevel in mWeaponLevelsUI)
        {
            foreach (var weaponMiniLevel in weaponslevel.MiniLevel)
            {
                weaponMiniLevel.enabled = false;
            }
        }
        foreach (var image in mOwnAccessoryImages)
        {
            image.enabled = false;
        }
        foreach (var accessorieslevel in mAccessoryLevelsUI)
        {
            foreach (var accessoryMiniLevel in accessorieslevel.MiniLevel)
            {
                accessoryMiniLevel.enabled = false;
            }
        }
    }
    public void SetStatUI(float[] characterStats)
    {
        mStatVarText.text =
            (GameManager.instance.CharacterData.MaxHealth * characterStats[(int)Enums.EStat.MaxHealth]).ToString() + "\n" +
            ((int)(characterStats[(int)Enums.EStat.Recovery] * 10) == 0 ? "-" : "+" +(characterStats[(int)Enums.EStat.Recovery]).ToString()) + "\n" +
            ((int)(characterStats[(int)Enums.EStat.Armor]) == 0 ? "-" : "+" + ((int)(characterStats[(int)Enums.EStat.Armor])).ToString()) + "\n" +
            ((int)((characterStats[(int)Enums.EStat.MoveSpeed] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.MoveSpeed] - 1) * 100 )).ToString() + "%") + "\n\n" +
            ((int)((characterStats[(int)Enums.EStat.Might] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Might] - 1) * 100 )).ToString() + "%") + "\n" +
            ((int)((characterStats[(int)Enums.EStat.ProjectileSpeed] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.ProjectileSpeed] - 1) * 100 )).ToString() + "%") + "\n" +
            ((int)((characterStats[(int)Enums.EStat.Duration] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Duration] - 1) * 100 )).ToString() + "%") + "\n" +
            ((int)((characterStats[(int)Enums.EStat.Area] - 1) * 100 ) == 0 ? "-" : ((int)((characterStats[(int)Enums.EStat.Area] - 1)) == 0 ? "+" + ((int)((characterStats[(int)Enums.EStat.Area] - 1) * 100)).ToString() + "%" : "+" + ((int)(characterStats[(int)Enums.EStat.Area] * 100)).ToString() + "%")) + "\n\n" + // 초기 공격 범위가 1이 아닌 4일 때 즉 400% 일 때 300%로 표기되는 것을 막기 위해서 if문 하나 더 사용
            ((int)((characterStats[(int)Enums.EStat.Cooldown] - 1) * 100 ) == 0 ? "-" : ((int)((characterStats[(int)Enums.EStat.Cooldown] - 1) * 100 )).ToString() + "%") + "\n" +
            ((int)(characterStats[(int)Enums.EStat.Amount]) == 0 ? "-" : "+" + ((int)(characterStats[(int)Enums.EStat.Amount])).ToString()) + "\n" +
            ((int)(characterStats[(int)Enums.EStat.Revival]) == 0 ? "-" : "+" + ((int)(characterStats[(int)Enums.EStat.Revival])).ToString()) + "\n" +
            ((int)((characterStats[(int)Enums.EStat.Magnet] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Magnet] - 1) * 100 )).ToString() + "%") + "\n\n" +
            ((int)((characterStats[(int)Enums.EStat.Luck] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Luck] - 1) * 100 )).ToString() + "%") + "\n" +
            ((int)((characterStats[(int)Enums.EStat.Growth] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Growth] - 1) * 100 )).ToString() + "%") + "\n" +
            ((int)((characterStats[(int)Enums.EStat.Greed] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Greed] - 1) * 100 )).ToString() + "%") + "\n" +
            ((int)((characterStats[(int)Enums.EStat.Curse] - 1) * 100 ) == 0 ? "-" : "+" + ((int)((characterStats[(int)Enums.EStat.Curse] - 1) * 100 )).ToString() + "%") + "\n\n" +
            ((int)(characterStats[(int)Enums.EStat.Reroll]) == 0 ? "-" : "+" + ((int)(characterStats[(int)Enums.EStat.Reroll])).ToString()) + "\n" +
            ((int)(characterStats[(int)Enums.EStat.Skip]) == 0 ? "-" : "+" + ((int)(characterStats[(int)Enums.EStat.Skip])).ToString()) + "\n" +
            ((int)(characterStats[(int)Enums.EStat.Banish]) == 0 ? "-" : "+" + ((int)(characterStats[(int)Enums.EStat.Banish])).ToString());
    }
    public void SetItemUI(List<Weapon> weapons, List<Accessory> accessories)
    {
        SetWeaponUI(weapons);
        SetAccessoryUI(accessories);
    }
    private void OnBgmVolumeChanged(float value)
    {
        SoundManager soundManager = SoundManager.instance;
        soundManager.BgmVolume = value;
        Debug.Log(soundManager.BgmVolume);
    }
    private void OnSoundEffectVolumeChanged(float value)
    {
        SoundManager soundManager = SoundManager.instance;
        soundManager.SoundEffectVolume = value;
        Debug.Log(soundManager.SoundEffectVolume);
    }
    private void SetWeaponUI(List<Weapon> weapons)
    {
        for (int i = 0; i < weapons.Count; i++)
        {
            mOwnWeaponImages[i].sprite = mWeaponImages[weapons[i].WeaponIndex];
            mOwnWeaponImages[i].enabled = true;

            int j = 0;
            for (; j < weapons[i].WeaponLevel; j++)
            {
                mWeaponLevelsUI[i].MiniLevel[j].sprite = mMiniLevelImages[1];
                mWeaponLevelsUI[i].MiniLevel[j].enabled = true;
            }
            for (; j < weapons[i].WeaponMaxLevel; j++)
            {
                mWeaponLevelsUI[i].MiniLevel[j].sprite = mMiniLevelImages[0];
                mWeaponLevelsUI[i].MiniLevel[j].enabled = true;
            }
        }
    }
    private void SetAccessoryUI(List<Accessory> accessories)
    {
        for (int i = 0; i < accessories.Count; i++)
        {
            mOwnAccessoryImages[i].sprite = mAccessoryImages[accessories[i].AccessoryIndex];
            mOwnAccessoryImages[i].enabled = true;

            int j = 0;
            for (; j < accessories[i].AccessoryLevel; j++)
            {
                mAccessoryLevelsUI[i].MiniLevel[j].sprite = mMiniLevelImages[1];
                mAccessoryLevelsUI[i].MiniLevel[j].enabled = true;
            }
            for (; j < accessories[i].AccessoryMaxLevel; j++)
            {
                mAccessoryLevelsUI[i].MiniLevel[j].sprite = mMiniLevelImages[0];
                mAccessoryLevelsUI[i].MiniLevel[j].enabled = true;
            }
        }
    }
}
```