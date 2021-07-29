### Making Custom Block Types
To make a Custom Block Type, simply make a new class that extends AbstractCustomBlockType and override the methods you wish to use. Your Custom Block always overrides getName and getDescription so the Block Manager can display your Block successfully.

### Using Custom Block Types
To make your card use a Custom Block Type, simply use the provided GainCustomBlockAction
```Java
    @Override
    public void use(AbstractPlayer p, AbstractMonster m) {
        this.addToBot(new GainCustomBlockAction(new FireBlock(p, block)));
    }
```

The Block Manager will then add your block to the list of block types for the owner. If the list is not empty, Block Manager will render a power on the creature (placeholder, this will changed to a UI icon with a Tooltip) that shows the list of active blocks and their order. The Block Manager uses a **First In -> Last Out** system. If you add customs blocks 1, 2, 3, then when taking damage, block 3 will be the *first* to be reduced.

### Example Custom Block Type
This is an example of a Block Type that only decreases by 5 at the start of your turn, but when it does decrease this way, you gain Vigor equal to the amount lost
```Java
public class SpicyBlock extends AbstractCustomBlockType {

    public static final String ID = YourModID.makeID("SpicyBlock");
    public final CardStrings cardStrings = CardCrawlGame.languagePack.getCardStrings(ID);

    public SpicyBlock(AbstractCreature owner, int amount) {
        super(owner, amount);
    }

    @Override
    public int amountLostAtStartOfTurn() {
        return 5;
    }

    @Override
    public void onStartOfTurnBlockLoss(int blockLost) {
        this.addToBot(new ApplyPowerAction(owner, owner, new VigorPower(owner, blockLost)));
    }

    @Override
    public String getName() {
        return cardStrings.NAME;
    }

    @Override
    public String getDescription() {
        return cardStrings.DESCRIPTION;
    }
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