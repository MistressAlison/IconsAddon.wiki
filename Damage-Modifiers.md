### Making Damage Modifiers

To make a custom damage modifier, simply create a new class that extends AbstractDamageModifier and override the functions you wish to use. By default, damage modifiers will **automatically bind** when applied to a card, requiring no special functions to work in the cards use() method. This functionality can be overridden if you wish to manually control when damage modifiers activate. Damage modifiers can be applied to just about anything else, such as monsters or relics, though binding must be done manually in these cases. A full list of hooks provided are at the bottom of the page.

### Using Damage Modifiers

To use a Damage Modifier on a card, stance, relic, orb, etc, first add the Damage Modifier to the object (in this example we add during the initialization)
```Java
    public ShadeFist() {
        super(ID, IMG, COST, TYPE, COLOR, RARITY, TARGET);
        baseDamage = damage = DAMAGE;
        DamageModifierManager.addModifier(this, new FireDamage());
    }
```
Then any time you want your object to use its modified damage, bind the object to the Damage Info **OR** the action (if there is no Damage Info, such as with DamageAllEnemiesAction). Again, cards will handle this step automatically by default, and no extra steps from the modder are required.
```Java
    @Override
    public void use(AbstractPlayer p, AbstractMonster m) {
        this.addToBot(new DamageAction(m, DamageModifierHelper.makeBoundDamageInfo(this, p, damage, damageTypeForTurn), AbstractGameAction.AttackEffect.SLASH_HORIZONTAL));
    }
```

DamageModifierHelper.java comes packaged with bound versions of all Base Game damage actions. If you have a custom damage action that **does not take a DamageInfo param**, instead bind the object to the action. When the action creates the DamageInfo in it's update() function, it will bind automatically.
```Java
    @Override
    public void use(AbstractPlayer p, AbstractMonster m) {
        MyComplicatedAction action = new MyComplicatedAction(p, p.hand.size(), getAverageMonsterHP(), p.currentHealth >= 42);
        DamageModifierHelper.bindAction(this, action)
        this.addToBot(action);
    }
```



### Example Modifier
This modifier heals the damage dealer equal to unblocked damage dealt. If it is applied to a card it will also add a tooltip and a descriptor to the card.
```Java
public class LeechDamage extends AbstractDamageModifier {
    public static final String ID = YourModID.makeID("LeechDamage");
    public final CardStrings cardStrings = CardCrawlGame.languagePack.getCardStrings(ID);

    TooltipInfo leechTooltip = null;

    public LeechDamage() {}

    //This hook grabs the lastDamageTaken once it is updated upon attacking the monster.
    //This lets us heal the attacker equal to the damage that was actually dealt to the target
    @Override
    public void onLastDamageTakenUpdate(DamageInfo info, int lastDamageTaken, int overkillAmount, AbstractCreature targetHit) {
        if (lastDamageTaken > 0) {
            this.addToBot(new HealAction(info.owner, info.owner, lastDamageTaken));
        }
    }

    //This hook allows up to add a custom tooltip to any cards it is added to.
    //In this case, we are using cardstrings to get the localized data
    @Override
    public TooltipInfo getCustomTooltip() {
        if (leechTooltip == null) {
            leechTooltip = new TooltipInfo(cardStrings.DESCRIPTION, cardStrings.EXTENDED_DESCRIPTION[0]);
        }
        return leechTooltip;
    }

    //This allows us to add an stslib descriptor to the card
    // If it was originally an Attack, it will now read "Attack | Leech"
    @Override
    public String getCardDescriptor() {
        return cardStrings.NAME;
    }

    //Overriding this to true tells us that this damage mod is considered part of the card and not just something added on to the card later.
    //If you ever add a damage modifier during the initialization of a card, it should be inherent. 
    public boolean isInherent() {
        return true;
    }

}
```
**Accompanying Json**
```Json
  "YourModID:LeechDamage": {
    "NAME": "Leech",
    "DESCRIPTION": "Leech Damage [DrainIcon]",
    "EXTENDED_DESCRIPTION": ["Heals the attacker equal to unblocked damage dealt."]
  }
```

### Example Card
Here an an example card using the above modifier. It deals 8 leech damage.
```Java
public class LifeTap extends AbstractDynamicCard {

    public static final String ID = YourModID.makeID(LifeTap.class.getSimpleName());
    public static final String IMG = makeCardPath("LifeTap.png");

    private static final CardRarity RARITY = CardRarity.RARE;
    private static final CardTarget TARGET = CardTarget.ENEMY;
    private static final CardType TYPE = CardType.ATTACK;
    public static final CardColor COLOR = YourColorHere;

    private static final int COST = 3;
    private static final int DAMAGE = 8;
    private static final int UPGRADE_PLUS_DMG = 2;

    public LifeTap() {
        super(ID, IMG, COST, TYPE, COLOR, RARITY, TARGET);
        baseDamage = damage = DAMAGE;
        DamageModifierManager.addModifier(this, new LeechDamage());
    }

    // Actions the card should do.
    @Override
    public void use(AbstractPlayer p, AbstractMonster m) {
        //This hit will automatically bind as it is in the cards use() method
        this.addToBot(new DamageAction(m, new DamageInfo(p, damage, damageTypeForTurn), AbstractGameAction.AttackEffect.SLASH_HORIZONTAL));
    }

    // Upgraded stats.
    @Override
    public void upgrade() {
        if (!upgraded) {
            upgradeName();
            upgradeDamage(UPGRADE_PLUS_DMG);
            initializeDescription();
        }
    }
}
```
**Accompanying Json**
```Json
  "YourModID:LifeTap": {
    "NAME": "Life Tap",
    "DESCRIPTION": "Deal !D! [DrainIcon] damage."
  },
```



### Example Modifier 2
This modifier ignores Block and applies Poison instead of dealing damage to the target. If the object is a card then it also adds a Poison keyword and descriptor to the card using Icons. This modifier also allows you disabling automatic binding, which we will see a use case for in the card example below.
```Java
public class PoisonDamage extends AbstractDamageModifier {
    public static final String ID = YourModID.makeID("PoisonDamage");
    public final CardStrings cardStrings = CardCrawlGame.languagePack.getCardStrings(ID);

    TooltipInfo poisonTooltip = null;

    public PoisonDamage() {
        this(true);
    }

    public PoisonDamage(boolean autoBind) {
        this.automaticBindingForCards = autoBind;
    }

    //A simple override allows this damage to directly ignore any Block the target has
    @Override
    public boolean ignoresBlock() {
        return true;
    }

    //Using onAttackToChangeDamage here will grab the damage that would have been dealt and allows us to modify it, returning 0.
    //Since we have the damage amount at this point, we can also simply apply the Poison to the target equal this amount.
    @Override
    public int onAttackToChangeDamage(DamageInfo info, int damageAmount, AbstractCreature target) {
        this.addToTop(new ApplyPowerAction(target, info.owner, new PoisonPower(target, AbstractDungeon.player, damageAmount)));
        return 0;
    }

    @Override
    public TooltipInfo getCustomTooltip() {
        if (poisonTooltip == null) {
            poisonTooltip = new TooltipInfo(cardStrings.DESCRIPTION, cardStrings.EXTENDED_DESCRIPTION[0]);
        }
        return poisonTooltip;
    }

    @Override
    public String getCardDescriptor() {
        return cardStrings.NAME;
    }

    public boolean isInherent() {
        return true;
    }
}
```
**Accompanying Json**
```Json
  "YourModID:PoisonDamage": {
    "NAME": "Poison",
    "DESCRIPTION": "Poison Damage [PoisonIcon]",
    "EXTENDED_DESCRIPTION": ["Ignores #yBlock and applies #yPoison instead of dealing damage."]
  }
```

### Example Card 2
Here an an example card using the above modifier. It deals 4 damage, then deals 4 poison damage.
```Java
public class PoisonShock extends AbstractDynamicCard {

    public static final String ID = YourModID.makeID(PoisonShock.class.getSimpleName());
    public static final String IMG = makeCardPath("PoisonShock.png");

    private static final CardRarity RARITY = CardRarity.COMMON;
    private static final CardTarget TARGET = CardTarget.ENEMY;
    private static final CardType TYPE = CardType.ATTACK;
    public static final CardColor COLOR = YourColorHere;

    private static final int COST = 1;
    private static final int DAMAGE = 4;
    private static final int UPGRADE_PLUS_DMG = 2;

    public PoisonShock() {
        super(ID, IMG, COST, TYPE, COLOR, RARITY, TARGET);
        baseDamage = damage = DAMAGE;
        DamageModifierManager.addModifier(this, new PoisonDamage(false)); //We disable auto binding here so the mod doesnt apply to both hits
    }

    // Actions the card should do.
    @Override
    public void use(AbstractPlayer p, AbstractMonster m) {
        //This hit is unbound so it deals normal damage
        this.addToBot(new DamageAction(m, new DamageInfo(p, damage, damageTypeForTurn), AbstractGameAction.AttackEffect.SLASH_HORIZONTAL));
        //This hit is bound and will do our poison damage
        this.addToBot(new DamageAction(m, DamageModifierHelper.makeBoundDamageInfo(this, p, damage, damageTypeForTurn), AbstractGameAction.AttackEffect.SLASH_VERTICAL));
    }

    // Upgraded stats.
    @Override
    public void upgrade() {
        if (!upgraded) {
            upgradeName();
            upgradeDamage(UPGRADE_PLUS_DMG);
            initializeDescription();
        }
    }
}
```
**Accompanying Json**
```Json
  "YourModID:PoisonShock": {
    "NAME": "Poison Shock",
    "DESCRIPTION": "Deal !D! damage. NL Deal !D! [PoisonIcon] damage."
  },
```

### All Hooks
The hooks provided are as follows.
```Java
    public short priority = 0;
    public boolean automaticBindingForCards = true;

    public boolean isInherent() {
        return false;
    }

    public boolean ignoresBlock(AbstractCreature target) {
        return false;
    }

    public boolean ignoresTempHP(AbstractCreature target) {
        return false;
    }

    public boolean ignoresThorns() {
        return false;
    }

    public boolean affectsDamageType(DamageInfo.DamageType type) {
        return true;
    }

    public float atDamageGive(float damage, DamageInfo.DamageType type, AbstractCreature target, AbstractCard card) {
        return damage;
    }

    public float atDamageFinalGive(float damage, DamageInfo.DamageType type, AbstractCreature target, AbstractCard card) {
        return damage;
    }

    public void onAttack(DamageInfo info, int damageAmount, AbstractCreature target) {}

    public int onAttackToChangeDamage(DamageInfo info, int damageAmount, AbstractCreature target) {
        return damageAmount;
    }

    public void onDamageModifiedByBlock(DamageInfo info, int unblockedAmount, int blockedAmount, AbstractCreature target) {}

    public void onLastDamageTakenUpdate(DamageInfo info, int lastDamageTaken, int overkillAmount, AbstractCreature target) {}

    public String getCardDescriptor() {
        return null;
    }

    public ArrayList<TooltipInfo> getCustomTooltips() {
        return new ArrayList<>();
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

    @Override
    public int compareTo(AbstractDamageModifier other) {
        return this.priority - other.priority;
    }

    public abstract AbstractDamageModifier makeCopy();
```