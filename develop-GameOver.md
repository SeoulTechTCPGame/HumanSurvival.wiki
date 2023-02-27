## Game Over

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
![image](https://user-images.githubusercontent.com/69620036/221548276-9892c1f6-5c28-4ae0-b927-5d186179578a.png)

```cs
 public void BackToMenu()
    {
        SceneManager.LoadScene("GameResultScene");
    }
```
3. GameResultScene 생성 후 File>Build Settings에 씬 추가   
![image](https://user-images.githubusercontent.com/69620036/221548814-32d50df1-ad69-4470-b11b-c986e5d75423.png)

