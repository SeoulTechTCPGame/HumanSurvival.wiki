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

```