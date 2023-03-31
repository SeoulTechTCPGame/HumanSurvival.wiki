
![image](https://user-images.githubusercontent.com/69620036/228901956-5332a6d5-48bc-4b0a-8d4f-61196b57b51b.png)
![image](https://user-images.githubusercontent.com/69620036/228902102-17584e53-4bdb-4c0a-a35f-06b57ef2dcc1.png)
![image](https://user-images.githubusercontent.com/69620036/228902215-1999e559-c2d5-403c-9727-6567b56470b0.png)
![image](https://user-images.githubusercontent.com/69620036/229079702-e4d65f2b-169f-4ea9-bf57-c2ab39963397.png)



```cs
[SlotUI.cs]
public class SlotUI : MonoBehaviour
{
    public enum slotType { Weapon,Accessory} //0 ,1
    GridLayoutGroup grid;
    GameObject slotprefab;
    public GameObject list;
    private void Awake()
    {
        grid = gameObject.GetComponent<GridLayoutGroup>();
    }
    public void AddSlot(int index,int type)
    {
        string resourceName;
        switch (type)
        {
            case 0:
                resourceName = "Weapons/"+index;
                slotprefab = Resources.Load<GameObject>(resourceName);
                break;
            case 1:
                resourceName = "Accessory/" + index;
                slotprefab = Resources.Load<GameObject>(resourceName);
                break;
        }
        GameObject slot=(GameObject)Instantiate(slotprefab);
        slot.transform.SetParent(list.transform);
    }
}


[EquipmentManagementSystem.cs]

 public void Set(int startingWeapon){
        GetWeapon(startingWeapon);
}
 public void GetWeapon(int weaponIndex)
    {
        .
        .
        .
        GameManager.instance.WeaponSlot.GetComponent<SlotUI>().AddSlot(weaponIndex, 0);
    }

```