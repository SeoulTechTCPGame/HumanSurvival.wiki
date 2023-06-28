# Stat

## 목차
- [Character Stat](#Character-Stat)
- [PowerUp Stat](#PowerUp-Stat)
- [Weapon Stat](#Weapon-Stat)
- [Stat 적용](#Stat-적용)

## Character Stat
- [초기 Stat 값](#초기-Stat-값)
- [Stat 불러오기](#Stat-불러오기)

#### 초기 Stat 값
Character별 초기 Stat 값은 CharacterScriptableObject.cs로 분리해서 저장되어 있다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/84b7e2eb-3daf-4d46-bec6-1398bdaa48c2)  
![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/0fe037ac-a39f-41ba-a382-f8904d43c90e)

- CharacterScriptableObject.cs

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/4e2147c0-e973-450b-a29c-a2ba6efaf309)

#### Stat 불러오기
Character별 Stat을 불러오는 방법을 GamaManager.cs에서 사용했다.
```cs
string resourceName = "CharacterData/";
try
{
    resourceName += DataManager.instance.CurrentCharcter;
}
catch (NullReferenceException)
{
    resourceName += "Alchemist";
}
CharacterData = Resources.Load<CharacterScriptableObject>(resourceName);

CharacterData.Might
CharacterData.Armor
CharacterData.Recovery
// 해당 Character가 저장된 파일 경로를 입력하여 Resources.Load<>()로 불러오고 위와 같이 데이터를 사용할 수 있다.
```

## PowerUp Stat
- [초기 Stat 값](#초기-Stat-값-1)
- [Stat 불러오기](#Stat-불러오기-1)

#### 초기 Stat 값
PowerUp(강화)의 초기 Stat 값은 UserDataManager.cs에 저장되어 있다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/2ae8b37f-8fcc-4df7-8d80-1ffb9db946a2)

#### Stat 불러오기
PowerUp(강화)의 Stat을 불러오는 방법을 GamaManager.cs에서 사용했다.
```cs
UserInfo.instance.UserDataSet.PowerUpStat[(int)Enums.EStat.Might];
UserInfo.instance.UserDataSet.PowerUpStat[(int)Enums.EStat.Armor];
UserInfo.instance.UserDataSet.PowerUpStat[(int)Enums.EStat.MaxHealth];
UserInfo.instance.UserDataSet.PowerUpStat[(int)Enums.EStat.Recovery];
// 등 등 다음과 같은 방법으로 불러올 수 있다.
```

## Weapon Stat
- [초기 Stat 값](#초기-Stat-값-2)
- [Stat 불러오기](#Stat-불러오기-2)

#### 초기 Stat 값
Weapon의 초기 Stat 값은 EquipmentData.cs에 저장되어 있다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/09a4addb-8442-4d7f-8ba7-defc96480b65)

#### Stat 불러오기
Weapon의 Stat을 불러오는 방법은 Weapon.cs에서 사용했다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/e803dbb8-cc99-47e9-89aa-f909c3cc95ec)

## Stat 적용
Stat은 변화율, 또는 절대값이 저장되어 있다.
변화율이라면 해당하는 절대값에 변화율을 곱해서 값을 정하는 것이고
절대값이라면 해당 Stat을 그대로 적용시키면 되는 것이다.

Stat의 종류로는  
Might, Armor, MaxHealth, Recovery, Cooldown, Area, ProjectileSpeed, Duration, Amount, MoveSpeed, Magnet, Luck, Growth, Greed, Curse, Revival, Reroll, Skip,Banish, Ommi, Reflection 등이 있다.

그리고 Character Stat과 PowerUp(강화) Stat이 합쳐져서 Stat이 적용되는데 이 둘을 합치는 과정은 GameManager.cs에 Start() Method에서 CharacterStats이라는 변수로 관장하고 있다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/8fdb0a82-75aa-43b1-a284-ba968fbfb94b)

이 중 [Character에 적용될 Stat](#Character에-적용될-Stat), [Weapon에 적용될 Stat](#Weapon에-적용될-Stat)이 있는데 적용하는 방법은 아래와 같다.

이를 불러와서 사용하는 코드는 다음과 같다.
```cs
GameManager.instance.CharacterStats[(int)Enums.EStat.Might];
GameManager.instance.CharacterStats[(int)Enums.EStat.MaxHealth];
GameManager.instance.CharacterStats[(int)Enums.EStat.ProjectileSpeed];
```

#### Character에 적용될 Stat
Armor, MaxHealth, Recovery, MoveSpeed, Magnet, Luck, Growth, Greed, Curse, Revival, Reroll, Skip,Banish, Ommi, Reflection이 있다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/61a18672-ffe9-4d26-93c0-185d9166b1c6)

#### Weapon에 적용될 Stat
Might, Cooldown, Area, ProjectileSpeed, Duration, Amount이 있다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/48cbe498-8333-42c5-8dea-07cc38e87385)
