# OptionUI

## 준비
* [OptionCanvas](#OptionCanvas)
* [Items](#Items)
* [Stat](#Stat)
* [Option](#Option)
* [Button](#Button)
* [Script](#Script)

## 완성본

![1](https://user-images.githubusercontent.com/102153681/218259414-5e9b5832-5e89-40c0-9f56-6fbc182138a3.PNG)

## OptionCanvas
- OptionUI를 표시할 수 있는 Canvas

스크립트를 다음 그림과 같이 적용시킨다.

<img src="https://user-images.githubusercontent.com/102153681/218289973-6eedf661-54ef-4402-b14e-3cc6657c6d87.png" width="400">

## Items
- 현재 보유하고 있는 무기, 장신구를 표시
 
스크립트를 다음 그림과 같이 적용시킨다.

<img src="https://user-images.githubusercontent.com/102153681/218290170-ee90855e-2294-406d-9097-fffbbbf22270.png" width="400">

## Stat
- 현재 player의 stat을 표시

UI - Slider를 선택한다.   
Hierarchy에서 Slider를 Health로 이름을 바꾸고 Handle Slide Area를 지운다.

스크립트를 다음 그림과 같이 적용한다.

<img src="https://user-images.githubusercontent.com/102153681/218291257-734121a4-9dd6-48fe-b37f-272a969e2468.png" width="400">

Interactable 체크를 해제한다.

Background 세팅

<img src="https://user-images.githubusercontent.com/102153681/218291321-7f00e7d9-d3b7-494c-8526-248b8597c460.png" width="400">

Fill area 세팅

<img src="https://user-images.githubusercontent.com/102153681/218291331-c1653f61-acfe-4668-94c0-776380a6b83a.png" width="400">

Fill 세팅

<img src="https://user-images.githubusercontent.com/102153681/218291337-5da8194c-f6cb-47f1-b15f-75187c27d6b2.png" width="400">

## Option
- [OptionPage1](#OptionPage1), [OptionPage2](#OptionPage2) 표시

#### OptionPage1

#### OptionPage2

## Button
- [Option](#OptionButton), [Back](#BackButton), [Quit](#QuitButton) 버튼

#### OptionButton

#### BackButton

#### QuitButton

## Script
- ESC를 누르면 OptionUI가 실행되는 기능
- Items, Stat 업데이트해서 표시하는 기능 (박지훈님의 [Wiki](https://github.com/SUST22Unity/HumanSurvival/wiki/develop-LevelUpUISystem) 참조)
- BackButton이 실행시킬 함수 내장

#### OptionUIManager

```cs
using Enums;
using System;
using System.Collections;
using System.Collections.Generic;
using TMPro;
using UnityEngine;
using UnityEngine.EventSystems;
using UnityEngine.UI;

public class OptionUIManager : MonoBehaviour
{
    [SerializeField] MiniLevels[] WeaponLevelsUI; // UI에 무기 레벨 표시하는 이미지
    [SerializeField] Image[] OwnWeaponImages; // UI에 들어갈 무기 이미지
    [SerializeField] MiniLevels[] AccessoryLevelsUI; // UI에 장신구 레벨 표시하는 이미지
    [SerializeField] Image[] OwnAccessoryImages; // UI에 들어갈 장신구 이미지

    [SerializeField] GameObject ItemUI; // 무기와 장신구 UI
    [SerializeField] GameObject StatUI; // player의 stat UI
    [SerializeField] GameObject OptionPage1UI; // OptionPage1
    [SerializeField] GameObject OptionPage2UI; // OptionPage2
    [SerializeField] GameObject OptionButtonUI; // OptionUI 나오게 하는 버튼
    [SerializeField] GameObject BackButtonUI; // 게임으로 돌아가게 하는 버튼
    [SerializeField] GameObject QuitButtonUI; // 게임을 종료하게 하는 버튼
    [SerializeField] GameObject player; // player 객체

    [SerializeField] TextMeshProUGUI StatVarText; // stat에 들어가는 text

    [SerializeField] Sprite[] WeaponImages; // 무기 이미지
    [SerializeField] Sprite[] AccessoryImages; // 장신구 이미지
    [SerializeField] Sprite[] EtcImages;
    [SerializeField] Sprite[] MiniLevelImages; // 무기 레벨을 알려주는 이미지

    // Start is called before the first frame update
    void Start() // 시작할 때 OptionUI를 안보이게 처리
    {
        ItemUI.SetActive(false);
        StatUI.SetActive(false);
        OptionPage1UI.SetActive(false);
        OptionPage2UI.SetActive(false);
        OptionButtonUI.SetActive(false);
        BackButtonUI.SetActive(false);
        QuitButtonUI.SetActive(false);
        UnSetItemUI();
    }

    // Update is called once per frame
    void Update()
    {
        if(Input.GetKeyDown(KeyCode.Escape)) // ESC키를 누르면 OptionUI를 보이게하는 기능
        {
            var weapons = player.GetComponent<Character>().Weapons; // SetItemUI에 들어갈 weapons를 가져옴
            var accessories = player.GetComponent<Character>().Accessories; // SetItemUI에 들어갈 accessories를 가져옴
            var characterStats = player.GetComponent<Character>().CharacterStats; // SetStatUI에 들어갈 characterStats를 가져옴
            Time.timeScale = 0f; // 게임 시간을 멈추는 기능
            ItemUI.SetActive(true); // 아래 SetActive 모두 OptionUI를 보이게 하는 기능
            StatUI.SetActive(true);
            OptionButtonUI.SetActive(true);
            BackButtonUI.SetActive(true);
            SetItemUI(weapons, accessories);
            SetStatUI(characterStats);
            player.GetComponent<PlayerMovement>().enabled = false; // 마우스 이벤트를 감지하여 캐릭터가 움직이는 것을 방지하고자 
                                                                   // PlayerMovement를 잠시 해제(그래야 캐릭터 안움직임)
        }
        
    }

    public void Resume() // [BackButton](#BackButton)을 누르면 실행되는 기능, 계속하기 기능
    {
        if(EventSystem.current.IsPointerOverGameObject()) // 마우스 클릭이 해당 Canvas, 즉 OptionUI를 잘 클릭했는지 확인하는 if문
        {  
            ItemUI.SetActive(false); // 아래 SetActive 모두 OptionUI를 안보이게 하는 기능
            StatUI.SetActive(false);
            OptionPage1UI.SetActive(false);
            OptionPage2UI.SetActive(false);
            OptionButtonUI.SetActive(false);
            BackButtonUI.SetActive(false);
            QuitButtonUI.SetActive(false);
            Time.timeScale = 1f; // 게임 재개하는 기능
            player.GetComponent<PlayerMovement>().enabled = true; // 잠시 해제했던 PlayerMovement를 다시 실행시키는 기능(그래야 캐릭터가 다시 움직임)
        }
        
    }

    public void UnSetItemUI() // 미리 설정해둔 무기, 장신구를 안보이게 하는 기능
    {
        foreach (var image in OwnWeaponImages)
        {
            image.enabled = false;
        }
        foreach (var weaponslevel in WeaponLevelsUI)
        {
            foreach (var weaponMiniLevel in weaponslevel.MiniLevel)
            {
                weaponMiniLevel.enabled = false;
            }
        }
        foreach (var image in OwnAccessoryImages)
        {
            image.enabled = false;
        }
        foreach (var accessorieslevel in AccessoryLevelsUI)
        {
            foreach (var accessoryMiniLevel in accessorieslevel.MiniLevel)
            {
                accessoryMiniLevel.enabled = false;
            }
        }
    }

    public void SetStatUI(float[] characterStats) // 캐릭터 스텟을 업데이트해서 보여주는 기능
    {
        StatVarText.text =
            ((int)characterStats[(int)Enums.Stat.MaxHealth] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.MaxHealth]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.Recovery] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Recovery]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.Armor] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Armor]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.MoveSpeed] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.MoveSpeed]).ToString()) + "\n\n" +
            ((int)characterStats[(int)Enums.Stat.Might] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Might]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.ProjectileSpeed] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.ProjectileSpeed]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.Duration] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Duration]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.Area] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Area]).ToString()) + "\n\n" +
            ((int)characterStats[(int)Enums.Stat.Cooldown] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Cooldown]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.Amount] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Amount]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.Revival] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Revival]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.Magnet] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Magnet]).ToString()) + "\n\n" +
            ((int)characterStats[(int)Enums.Stat.Luck] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Luck]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.Growth] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Growth]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.Greed] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Greed]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.Curse] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Curse]).ToString()) + "\n\n" +
            ((int)characterStats[(int)Enums.Stat.Reroll] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Reroll]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.Skip] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Skip]).ToString()) + "\n" +
            ((int)characterStats[(int)Enums.Stat.Banish] == 0 ? "-" : ((int)characterStats[(int)Enums.Stat.Banish]).ToString());
    }

    public void SetItemUI(List<Weapon> weapons, List<Accessory> accessories) // 보유하고 있는 무기, 장신구를 보여주는 기능
    {
        SetWeaponUI(weapons);
        SetAccessoryUI(accessories);
    }

    private void SetWeaponUI(List<Weapon> weapons) // 보유하고 있는 무기를 보여주는 기능
    {
        for (int i = 0; i < weapons.Count; i++)
        {
            OwnWeaponImages[i].sprite = WeaponImages[weapons[i].WeaponIndex];
            OwnWeaponImages[i].enabled = true;

            int j = 0;
            for (; j < weapons[i].WeaponLevel; j++)
            {
                WeaponLevelsUI[i].MiniLevel[j].sprite = MiniLevelImages[1];
                WeaponLevelsUI[i].MiniLevel[j].enabled = true;
            }
            for (; j < weapons[i].WeaponMaxLevel; j++)
            {
                WeaponLevelsUI[i].MiniLevel[j].sprite = MiniLevelImages[0];
                WeaponLevelsUI[i].MiniLevel[j].enabled = true;
            }
        }
    }

    private void SetAccessoryUI(List<Accessory> accessories) // 보유하고 있는 장신구를 보여주는 기능
    {
        for (int i = 0; i < accessories.Count; i++)
        {
            OwnAccessoryImages[i].sprite = AccessoryImages[accessories[i].AccessoryIndex];
            OwnAccessoryImages[i].enabled = true;

            int j = 0;
            for (; j < accessories[i].AccessoryLevel; j++)
            {
                AccessoryLevelsUI[i].MiniLevel[j].sprite = MiniLevelImages[1];
                AccessoryLevelsUI[i].MiniLevel[j].enabled = true;
            }
            for (; j < accessories[i].AccessoryMaxLevel; j++)
            {
                AccessoryLevelsUI[i].MiniLevel[j].sprite = MiniLevelImages[0];
                AccessoryLevelsUI[i].MiniLevel[j].enabled = true;
            }
        }
    }
}
```