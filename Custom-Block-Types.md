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