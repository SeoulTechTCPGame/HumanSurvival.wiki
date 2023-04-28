![image](https://user-images.githubusercontent.com/69620036/235118994-a78f5821-43a6-417d-9ca5-a947ecc4d37c.png)   

![image](https://user-images.githubusercontent.com/69620036/235119070-2efe20e9-72ad-40d5-afb1-109c399c9e76.png)   

```cs
[StageData.cs]

public enum StageEventType
{
    SpawnEnemy,
    SpawnEnemyBoss, 
    SpawnObjcet,
    WinStage
}
[Serializable]
public class StageEvent
{
    public StageEventType eventType;
    public float time;
    public string message;

    public EnemyScriptableObject enemyToSpawn;
    public int count;

}
[CreateAssetMenu]
public class StageData : ScriptableObject
{
    public List<StageEvent> stageEvents;
}


[StageManager.cs]
public class StageManager : MonoBehaviour
{
    [SerializeField] StageData stageData;
    [SerializeField] EnemySpawner enemySpawner;
    int eventIndexer;

private void Update()
    {
        if (eventIndexer >= stageData.stageEvents.Count) return;
        //시간에 따른 스테이지 이벤트 
        if (GameManager.instance.gameTime > stageData.stageEvents[eventIndexer].time)
        {
            Debug.Log(stageData.stageEvents[eventIndexer].message);
            switch (stageData.stageEvents[eventIndexer].eventType)
            {
                case StageEventType.SpawnEnemy:
                    SpawnEnemy(false);
                    break;
                case StageEventType.SpawnEnemyBoss:
                    SpawnEnemy(true);
                    break;
                case StageEventType.SpawnObjcet://chest spawn
                    break;
                case StageEventType.WinStage:
                    break;
            }
            
            
            eventIndexer += 1;
        }   
    }
    private void SpawnEnemy(bool isBose)
    {
        for(int i = 0; i < stageData.stageEvents[eventIndexer].count; i++)
        {
            enemySpawner.SpawnEnemy(stageData.stageEvents[eventIndexer].enemyToSpawn);

        }
    }
}

```