# 메인화면 개발 과정

## 목차
- [image](#image)
- [button](#button)
- [scene change](#scene-change)
- [font](#font)
- [reference](#reference)

## image 
Hierarchy 창에서 우클릭 -> UI -> Image 로 생성 후 Inspector 창에서 Image - Source Image에 원하는 이미지를 넣으면 됨  
**이미지의 우선순위는 Hierarchy창의 같은 깊이에서 아래에 있을 수록 앞으로 나옴**
<br><br>

## button  
UI -> Button - TextMeshPro 생성  
위의 image의 경우처럼 버튼 이미지 변경 가능, text는 Hierarcy창에서 해당 button에 속한 Text(TMP)에서 변경 가능  
![image](https://user-images.githubusercontent.com/86285421/212444336-31e398b7-ebf4-4a3d-974f-6be474e2fac5.png)  
버튼 클릭시 발생하는 이벤트는 Inspector 창에서 Button -> On Click () 에 +를 누른 후 해당 버튼을 끌어다 넣은 후 script를 버튼에 생성해주고 해당 스크립트에서 실행 될 함수를 선택해주면 된다.
<br><br>

## scene change
![image](https://user-images.githubusercontent.com/86285421/212444493-2960c3eb-3e4f-42f9-8a1b-73a89435335c.png)  
![image](https://user-images.githubusercontent.com/86285421/212444474-2d0bd1b9-39b2-4f7b-8c93-334c153deaf9.png)  
using UnityEngine.SceneManagement -> SceneManager.LoadScence("scene name") 으로 다음 장면을 불러올 수 있다.
<br><br>

## font

<br><br>

## reference
[font-korean](https://blaupowder.tistory.com/107)