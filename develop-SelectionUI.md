## 준비
* [유혁진-develop MainCollection의 Collection 참고 바람](https://github.com/SUST22Unity/HumanSurvival/wiki/develop-MainCollection)

## CharacterSelectionUI
### 세팅
* MainCollection을 복사 붙여 놓기 하여 CharacterSelectionUI에 필요한 부분 빼고 삭제한다.(Content내부)

![image](https://user-images.githubusercontent.com/50050003/218304674-68182bab-8f8a-4483-b180-ae03c2b04814.png)

### 스크립트
<pre>
using UnityEngine.UI;
using UnityEngine.EventSystems;
using TMPro;

public class CharacterInfo : MonoBehaviour, IPointerEnterHandler
{
    [SerializeField] int mCharacter;
    [SerializeField] Image mInfoImage;
    [SerializeField] Image mButtonIamge;
    [SerializeField] TMP_Text mCharacterName;
    [SerializeField] TMP_Text mCharacterName1;
    [SerializeField] TMP_Text mCharacterExplain;
    [SerializeField] TMP_Text mCharacterMaxStamina;
    [SerializeField] TMP_Text mCharacterRecovery;
    [SerializeField] TMP_Text mCharacterDefense;
    [SerializeField] TMP_Text mCharacterSpeed;
    [SerializeField] TMP_Text mCharacterDamage;
    [SerializeField] TMP_Text mCharacterProjectileSpeed;
    [SerializeField] TMP_Text mCharacterDuration;
    [SerializeField] TMP_Text mCharacterAttackRange;
    [SerializeField] TMP_Text mCharacterCooldown;
    [SerializeField] TMP_Text mCharacterNumberOfProjectiles;
    [SerializeField] TMP_Text mCharacterMagnet;
    [SerializeField] TMP_Text mCharacterLuck;
    [SerializeField] TMP_Text mCharacterGrowth;

    string mName;
    string mExplain;
    float mMaxStamina;
    float mRecovery;
    float mDefense;
    float mSpeed;
    float mDamage;
    float mProjectileSpeed;
    float mDuration;
    float mAttackRange;
    float mCooldown;
    int mNumberOfProjectiles;
    float mMagnet;
    float mLuck;
    float mGrowth;

    void Start()
    {
        switch (mCharacter)
        {
            case 1:
                this.mName = "캐릭터 이름1";
                this.mExplain = "캐릭터 설명1";
                this.mMaxStamina = 101;
                this.mRecovery = (float)0.1;
                this.mDefense = 1;
                this.mSpeed = 11;
                this.mDamage = 11;
                this.mProjectileSpeed = 11;
                this.mDuration = 11;
                this.mAttackRange = 11;
                this.mCooldown = -1;
                this.mNumberOfProjectiles = 1;
                this.mMagnet = 1;
                this.mLuck = 11;
                this.mGrowth = 11;
                break;
...
        }
    }

    public void OnPointerEnter(PointerEventData eventData)
    {
        //지정한 텍스트 대입
        mCharacterName.text = this.mName;
        mCharacterName1.text = this.mName;
        mCharacterExplain.text = this.mExplain;
        mCharacterMaxStamina.text = "Max stamina" + this.mMaxStamina.ToString();
        mCharacterRecovery.text = "Recovery" + this.mRecovery.ToString();
        mCharacterDefense.text = "Defense" + this.mDefense.ToString();
        mCharacterSpeed.text = "Speed" + this.mSpeed.ToString() + "%";
        mCharacterDamage.text = "Damage" + this.mDamage.ToString() + "%";
        mCharacterProjectileSpeed.text = "Projectile Speed" + this.mProjectileSpeed.ToString() + "%";
        mCharacterDuration.text = "Duration" + this.mDuration.ToString() + "%";
        mCharacterAttackRange.text = "AttackRange" + this.mAttackRange.ToString() + "%";
        mCharacterCooldown.text = "Cooldown" + this.mCooldown.ToString() + "%";
        mCharacterNumberOfProjectiles.text = "Number of projectiles" + this.mNumberOfProjectiles.ToString();
        mCharacterMagnet.text = "Magnet" + this.mMagnet.ToString() + "%";
        mCharacterLuck.text = "Luck" + this.mLuck.ToString() + "%";
        mCharacterGrowth.text = "Growth" + this.mGrowth.ToString() + "%";
        mInfoImage.GetComponent<Image>().sprite = mButtonIamge.GetComponent<Image>().sprite;  //이미지 대입
    }
}
</pre>

## StageSelectionUI
### 세팅
* CharacterSelectionUI을 복사 붙여 놓기 하여 StageSelectionUI에 필요한 부분 빼고 삭제한다.(Content내부와 Explain)

![image](https://user-images.githubusercontent.com/50050003/218304821-317d7204-0875-4d3a-b2db-4703ca756088.png)

### 스크립트
<pre>
using UnityEngine.UI;
using UnityEngine.EventSystems;
using TMPro;

public class StageInfo : MonoBehaviour, IPointerEnterHandler
{
    [SerializeField] int mStage;
    [SerializeField] TMP_Text mStageName;
    [SerializeField] TMP_Text mStageName1;
    [SerializeField] TMP_Text mStageExplain;
    [SerializeField] TMP_Text mStagePlayTime;
    [SerializeField] TMP_Text mStageDoubleSpeed;
    [SerializeField] TMP_Text mStageGoldCoinBonus;
    [SerializeField] TMP_Text mStageLuckBonus;
    [SerializeField] TMP_Text mStageExperienceBonus;

    string mSName;
    string mExplain;
    string mPlayTime;
    float mDoubleSpeed;
    float mGoldCoinBonus;
    float mLuckBonus;
    float mExperienceBonus;

    void Start()
    {
        switch (mStage)
        {
            case 1:
                this.mSName = "스테이지 1";
                this.mExplain = "스테이지 설명 1";
                this.mPlayTime = "30:01";
                this.mDoubleSpeed = 1;
                this.mGoldCoinBonus = 1;
                this.mLuckBonus = 1;
                this.mExperienceBonus = 1;
                break;
...
        }
    }

    public void OnPointerEnter(PointerEventData eventData)
    {
        mStageName.text = this.mSName;
        mStageName1.text = this.mSName;
        mStageExplain.text = this.mExplain;
        mStagePlayTime.text = "Play Time " + this.mPlayTime;
        mStageDoubleSpeed.text = "Double Speed " + this.mDoubleSpeed.ToString() + "%";
        mStageGoldCoinBonus.text = "Gold Coin Bonus " + this.mGoldCoinBonus.ToString() + "%";
        mStageLuckBonus.text = "Luck Bonus " + this.mLuckBonus.ToString() + "%";
        mStageExperienceBonus.text = "Experience Bonus " + this.mExperienceBonus.ToString() + "%";
    }
}
</pre>

## 참고자료
- [유니티 유용한 함수](https://supersoftware.tistory.com/entry/%EC%9C%A0%EB%8B%88%ED%8B%B0-%EC%9C%A0%EC%9A%A9%ED%95%9C-%ED%95%A8%EC%88%98%EB%93%A4)
- [SerializeField에 대하여](https://luv-n-interest.tistory.com/352)