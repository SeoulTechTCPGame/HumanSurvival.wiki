# KnockBack

## 목차
* [설명](#설명)
* [Script](#Script)
* []()

## 설명

## Script
```cs
public void TakeDamage(float damage, int weaponIndex)
{
    mHealth -= damage;
    GameManager.instance.WeaponDamage[weaponIndex] += damage;

    if (mHealth > 0)
    {
        StartCoroutine(KnockBack());
        mAnim.SetTrigger("Hit");
        Debug.Log("Hit");
        if(weaponIndex == 6)
        {
            if(mKnockbackpower < 3)
            {
                mKnockbackpower++;
            }
        }
    }
    else
    {
        mbLive = false;
        mColl.enabled = false;
        mRb.simulated = false;
        mSpriter.sortingOrder = 1;
        mAnim.SetBool("Dead", true);
        GameManager.instance.Kill++;
        Dead();
        GameManager.instance.KillCount[weaponIndex]++;
    }
}
private IEnumerator KnockBack()
{
    yield return mWait;
    Vector3 playerPos = GameManager.instance.Player.transform.position;
    Vector3 dirVec = transform.position - playerPos;
    mRb.AddForce(dirVec.normalized * (3 + mKnockbackpower), ForceMode2D.Impulse);
}
```