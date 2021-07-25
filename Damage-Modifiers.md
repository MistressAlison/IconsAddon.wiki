### Making Damage Modifiers

To make a custom damage modifier, simply extend AbstractDamageModifier and override the functions you wish to use. The hooks provided are as follows.
```Java
public boolean ignoresBlock() {
        return false;
    }

    public boolean ignoresThorns() {
        return false;
    }

    public float atDamageGive(float damage, DamageType type, AbstractCreature target, AbstractCard card) {
        return damage;
    }

    public float atDamageFinalGive(float damage, DamageType type, AbstractCreature target, AbstractCard card) {
        return damage;
    }

    public void onAttack(DamageInfo info, int damageAmount, AbstractCreature target) {
    }

    public int onAttackToChangeDamage(DamageInfo info, int damageAmount, AbstractCreature target) {
        return damageAmount;
    }

    public void onDamageModifiedByBlock(DamageInfo info, int unblockedAmount, int blockedAmount, AbstractCreature target) {
    }

    public String getCardDescriptor() {
        return null;
    }

    public TooltipInfo getCustomTooltip() {
        return null;
    }

    public boolean removeWhenActivated() {
        return false;
    }

    protected void addToTop(AbstractGameAction action) {
        AbstractDungeon.actionManager.addToTop(action);
    }

    protected void addToBot(AbstractGameAction action) {
        AbstractDungeon.actionManager.addToBottom(action);
    }
```