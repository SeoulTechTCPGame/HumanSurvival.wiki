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
- Esc를 누르면 OptionUI가 실행되는 기능
- Items, Stat 업데이트해서 표시하는 기능
- 버튼이 실행시킬 함수 내장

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
    [SerializeField] MiniLevels[] WeaponLevelsUI;
    [SerializeField] Image[] OwnWeaponImages;
    [SerializeField] MiniLevels[] AccessoryLevelsUI;
    [SerializeField] Image[] OwnAccessoryImages;

    [SerializeField] GameObject ItemUI;
    [SerializeField] GameObject StatUI;
    [SerializeField] GameObject OptionPage1UI;
    [SerializeField] GameObject OptionPage2UI;
    [SerializeField] GameObject OptionButtonUI;
    [SerializeField] GameObject BackButtonUI;
    [SerializeField] GameObject QuitButtonUI;
    [SerializeField] GameObject player;

    [SerializeField] TextMeshProUGUI StatVarText;

    [SerializeField] Sprite[] WeaponImages;
    [SerializeField] Sprite[] AccessoryImages;
    [SerializeField] Sprite[] EtcImages;
    [SerializeField] Sprite[] MiniLevelImages;

    // Start is called before the first frame update
    void Start()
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
        if(Input.GetKeyDown(KeyCode.Escape))
        {
            var weapons = player.GetComponent<Character>().Weapons;
            var accessories = player.GetComponent<Character>().Accessories;
            var characterStats = player.GetComponent<Character>().CharacterStats;
            Time.timeScale = 0f;
            ItemUI.SetActive(true);
            StatUI.SetActive(true);
            OptionButtonUI.SetActive(true);
            BackButtonUI.SetActive(true);
            SetItemUI(weapons, accessories);
            SetStatUI(characterStats);
            player.GetComponent<PlayerMovement>().enabled = false;
        }
        
    }

    public void Resume()
    {
        if(EventSystem.current.IsPointerOverGameObject())
        {  
            ItemUI.SetActive(false);
            StatUI.SetActive(false);
            OptionPage1UI.SetActive(false);
            OptionPage2UI.SetActive(false);
            OptionButtonUI.SetActive(false);
            BackButtonUI.SetActive(false);
            QuitButtonUI.SetActive(false);
            Time.timeScale = 1f;
            player.GetComponent<PlayerMovement>().enabled = true;
        }
        
    }

    public void UnSetItemUI()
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

    public void SetStatUI(float[] characterStats)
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

    public void SetItemUI(List<Weapon> weapons, List<Accessory> accessories)
    {
        SetWeaponUI(weapons);
        SetAccessoryUI(accessories);
    }

    private void SetWeaponUI(List<Weapon> weapons)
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

    private void SetAccessoryUI(List<Accessory> accessories)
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