### Making Custom Block Types
To make a Custom Block Type, simply make a new class that extends AbstractCustomBlockType and override the methods you wish to use

### Using Custom Block Types
To make your card use a Custom Block Type, simply use the provided GainCustomBlockAction
```Java
    @Override
    public void use(AbstractPlayer p, AbstractMonster m) {
        this.addToBot(new GainCustomBlockAction(new FireBlock(p, block)));
    }
```

### All Hooks
The hooks provided for use with Custom Block Types are as follows:
```Java
    int amountLostAtStartOfTurn()

    float onModifyBlock(float block, AbstractCard card)

    float onModifyBlockFinal(float block, AbstractCard card)

    float atDamageGive(float damage, DamageType type, AbstractCreature target, AbstractCard card)

    float atDamageFinalGive(float damage, DamageType type, AbstractCreature target, AbstractCard card)

    float atDamageReceive(float damage, DamageType type)

    float atDamageFinalReceive(float damage, DamageType type)

    int onHeal(int healAmount)

    void onStartOfTurnBlockLoss(int blockLost)

    void onApplication()

    void onStack(int amount)

    void onRemove()

    void onThisBlockDamaged(int lostAmount)

    void onAttack(DamageInfo info, int damageAmount, AbstractCreature target)

    void onAttacked(DamageInfo info, int damageAmount)

    void onAttackedPostBlockReductions(DamageInfo info, int damageAmount)

    void atEndOfRound()

    void onCardDraw(AbstractCard card)

    void onPlayCard(AbstractCard card, AbstractMonster m)

    boolean shouldStack()

    abstract String getName();

    abstract String getDescription();

    void addToTop(AbstractGameAction action)

    void addToBot(AbstractGameAction action)

    void reduceThisBlock(int amount)

    void removeThisBlock()
```