## Game Over Panel

1. 캐릭터의 체력이 0보다 작거나 같으면 GameOver가 된다.
[Character.cs]
 ```cs
[Character.cs]
 public void TakeDamage(float damage)
    {
        if (isDead == true) return;
        currentHp -= damage;
        if (currentHp <= 0)//현재 체력으로 Gameover
        {
            GameManager.instance.GameOverPanelUp();
            isDead = true;
        }

        HpBar.SetState(currentHp, maxHp);
        
    }

[GameManager.cs]
public void GameOverPanelUp()
    {
        Debug.Log("Game over");
        player.enabled = false; // Character object 비활성화
        gameoverPanel.SetActive(true); // 판넬 활성화

    }
```
2. 
2.1 scene에 판넬 생성

![image](https://user-images.githubusercontent.com/69620036/221476320-bc5b26d8-a47b-4c4b-a3d8-7ccbf884bf46.png)

2.2 판넬에 text와 button 생성, button에 text 생성      
![image](https://user-images.githubusercontent.com/69620036/221477173-0a3311e5-629f-4a54-86ab-085fe4459e7f.png)

2.3 button 클릭시 결과 씬으로 이동하는 함수 호출   
![image](https://user-images.githubusercontent.com/69620036/222482151-9d70d6d5-0d17-40b9-aef9-20b7ead0f429.png)


3. GameResultScene 생성 후 File>Build Settings에 씬 추가   
![image](https://user-images.githubusercontent.com/69620036/221548814-32d50df1-ad69-4470-b11b-c986e5d75423.png)


***
## Game Result Scene
![image](https://user-images.githubusercontent.com/69620036/222670701-8f3cc581-4013-4c07-8226-d4b4e6275227.png)   

1. ResultUI에 스크립트 추가, SerializeField 설정   

![image](https://user-images.githubusercontent.com/69620036/222670867-70b138e8-8df6-4c46-ad6c-c0e09a28ad36.png)
```cs
public class GameResult : MonoBehaviour
{
    [SerializeField] TMP_Text map=null;
    [SerializeField]TMP_Text  time=null;
    float gameTime;
    [SerializeField] TMP_Text coin=null;
   [SerializeField] TMP_Text level=null;
    [SerializeField] TMP_Text kill =null;
    
    Weapon weapon;
    int Weaponname;
    int Weaponlevel;
    int Weapondamage;
    int WeapondamagePerSec;

    void Start()
    {
        level.text = string.Format("{0}",GameManager.instance.level);
        kill.text =string.Format( "{0}",GameManager.instance.kill);
        coin.text = string.Format("{0}",GameManager.instance.coin);
        gameTime = GameManager.instance.gameTime;
        float seconds = Mathf.Floor(gameTime % 60);
        float minutes = Mathf.Floor(gameTime / 60);
        time.text = string.Format("{0:00}:{1:00}", minutes, seconds);
          
    }
   
```
![image](https://user-images.githubusercontent.com/69620036/222670785-6355a192-58be-46df-9424-70101dabb70a.png)

