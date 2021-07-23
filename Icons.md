### Using Icons in Descriptions
Icons can be added to the descriptions of Cards, Tooltips, and probably other things I didn't test yet...
To use an Icon in your text, it works the same for Base Icons and Custom Icons: Simply add the icon tag to the text string

Card
```Json
  "YourModID:Strike": {
    "NAME": "Strike",
    "DESCRIPTION": "Deal !D! [FireIcon] damage."
  }
```
Keywords
```Json
  {
    "PROPER_NAME": "Augmented [GearIcon]",
    "NAMES": [
      "augmented"
    ],
    "DESCRIPTION": "This card has #yBoosters attached to it."
  },
  {
    "PROPER_NAME": "Forcefully Upgrade [IncreaseIcon]",
    "NAMES": [
      "Forcefully Upgrade",
      "forcefully_upgrade"
    ],
    "DESCRIPTION": "#yUpgrades a card, bypassing most upgrade restrictions. Allows upgrading most cards #bany #bnumber of times."
  },
```

### Making custom icons
To make a custom icon, first, define the icon class by extending AbstractDamageTypeIcon. Your tag will automatically be generated based off the name. In this example code, the tag will be [YourModIDCoolIcon]
```Java
public class CoolIcon extends AbstractDamageTypeIcon {

    private static CoolIcon singleton;

    public static CoolIcon get()
    {
        if (singleton == null) {
            singleton = new CoolIcon();
        }
        return singleton;
    }


    @Override
    public String name() {
        return "YourModIDCool";
    }

    @Override
    public int getImgSize() {
        return theSizeOfYourImage;
    }

    @Override
    public TextureAtlas.AtlasRegion getTexture() {
        Texture tex = TextureLoader.getTexture("YourModResources/images/icons/Cool.png");
        return new TextureAtlas.AtlasRegion(tex, 0, 0, IMG_SIZE, IMG_SIZE);
    }
}
```

Then, add your new Icon to the DamageTypeIconHelper during receivePostInitialize
```Java
    @Override
    public void receivePostInitialize() {
        //Add Icon
        if (Loader.isModLoaded("IconsAddon")) {
            IconsAddonMod.DamageTypeIconHelper.add(CoolIcon.get());
        }
        
        ...
    }