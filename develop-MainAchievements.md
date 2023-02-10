# 메인화면 Achievements

## 준비
* [BackGround](#BackGround)
* ~~[ID](#ID)~~ : 추후 회의를 통해 삭제 결정
* [ButtonHide](#ButtonHide)
* [Achievement](#Achievement)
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
- 


## Achievement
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


```

```


## 폰트

Font Asset : Maplestory Bold SDF


