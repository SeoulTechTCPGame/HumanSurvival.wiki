# 메인화면 Colltection

## 준비
* [BackGround](#BackGround)
* [ID](#ID)
* [Collection](#Collection)
* [Explain](#Explain)
* [ButtonBack](#ButtonBack)
* [Money](#Money)
* [폰트](#폰트)

## 완성본
<img src="https://user-images.githubusercontent.com/102153681/216274539-e5131ae8-1a12-436b-8917-94c19b84fe71.png" width = "400">

## BackGround
- 배경화면

UI - Image를 선택한다.

**Rect Transform**

다음 그림과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216212194-2ed69a18-41e5-403d-b129-d93d01b11324.png" width = "400">

center middle로 선택 후 PosX : 0, PosY : 0   
width : 1920, height : 1080 으로 세팅한다.

**Image**

Source Image 에 배경 이미지를 넣는다.

<img src="https://user-images.githubusercontent.com/102153681/216239745-812ee9d0-1b04-4497-85ae-4c2185472724.png" width="400">

배경 이미지

<img src="https://user-images.githubusercontent.com/102153681/216239650-4a42877d-b6e2-45dc-9e03-c19e99282f15.png" width = "400">

## ID
UI - Text-TextMeshPro를 선택한다.

**Rect Transform**

다음 그림과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216240108-ca005d2e-35ed-4ccd-b325-b2835c22261f.png" width="400">

center middle로 선택 후 PosX : -680, PosY : 450   
width : 200, height : 50 으로 세팅한다.  
Text Input에 id를 써넣는다.  
Font Size : 36.  
Vertex Color : Black

## Collection

## Explain

#### ExplainBG

## ButtonBack
UI - Button-TextMeshPro을 선택한다.   
다음 그림과 같이 세팅한다.

**Rect Transform**

<img src="https://user-images.githubusercontent.com/102153681/216241829-c82e1f47-7156-4db6-b3e5-e36592dcb7e2.png" width="400">

**Script**

다음 그림과 같이 OnClick()에 ToBack을 적용시킨다.

<img src="https://user-images.githubusercontent.com/102153681/216242537-ef29793f-3da2-45c7-9331-d264ec3ff595.png" width="400">

**SceneChange() 함수**

```
public void SceneChange()
    {
        SceneManager.LoadScene("MainScreen");
    }
```

**ButtonBack 안의 Text 설정**

다음 그림과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216243281-713a8eba-5f08-4a19-b0a2-cd0899cdc32c.png" width="400">

Text Input에 Back을 써넣는다.   
Font Style : Bold.    
Font Size : 24.  
Vertex Color : White

## Money

#### MoneyBG
- money의 배경화면    

UI - Image를 선택한다.   
다음 사진과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216273192-f42b87e5-e812-45a1-ba34-0547a4310037.png" width = "400">

#### MoneyIcon
- money의 돈 모양 아이콘    

UI - Image를 선택한다.
다음 사진과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216273282-ccf031fc-6ac6-4def-a2fb-d196c59418e5.png" width="400">

#### Money
- money의 글자    

UI - Text-TextMeshPro를 선택한다.
다음 사진과 같이 세팅한다.

<img src="https://user-images.githubusercontent.com/102153681/216273550-2ae5ef82-20f3-412c-90d4-27bfd59414c5.png" width="400">

Font Size : 40

## 폰트

Font Asset : Maplestory Bold SDF


