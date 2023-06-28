# BugFix - Multiple Scene Loading and Layer Controll

## 준비
* [씬 로드시 충돌 발생 해결](#SceneLoadBug)
* [Layer 다루기](#LayerControll)
* [화면 Layer 순서](#화면-Layer-순서)
* [Camera Layer 보이기](#Camera-Layer-보이기)

## SceneLoadBug
- 여러개의 Scene을 로드할 때 발생하는 오류

File - Build Settings에 들어가서 다음과 같이 세팅한다.   
후에 Add Open Scenes를 클릭하고 Scene 순서를 설정하면 된다.

<img src="https://user-images.githubusercontent.com/102153681/218291912-8c2f4f50-218f-4228-8922-76f114e9c979.png" width="500">

## LayerControll
- 플레이어와 적, 적과 무기는 호환되어야 하지만 플레이어와 무기는 호환되면 안되기 때문에 Layer를 나눠야 한다.

Edit - Project Setting...에 들어가서 다음과 같이 세팅한다.   
Physics 2D에서 호환되면 안되는 layer를 해제한다.

<img src="https://user-images.githubusercontent.com/102153681/218293408-e75bda23-6578-48a9-bf31-3f8f400eaee1.png" width="500">

## 화면 Layer 순서
- 화면에서 Object가 안보인다면 순서에 맞게 Object의 순서를 정하는 법

다음과 같은 Inspector에서 Sprite Renderer Component에서 **Order in Layer**를 높여준다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/7d2a454d-2587-41d7-8236-9bab055774ce)

## Camera Layer 보이기
- Camera에 Layer를 골라서 보이고 안보이게 하는 법

다음과 같이 Camera - Camera - Culling Mask에서 보이고 싶은 Layer를 체크, 보이고 싶지 않은 Layer를 체크 해제하면 된다.

![image](https://github.com/SeoulTechTCPGame/HumanSurvival/assets/102153681/309860ef-970c-4df6-af5e-343144cfbac0)
