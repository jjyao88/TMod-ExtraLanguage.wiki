## Introduction
There are two approaches to creating new translations other than official supported languages.

## For Vanilla Game
### Steps
1. First, modify [ExtraLanguage.Culture.cs](https://github.com/jjyao88/TMod-ExtraLanguage/blob/main/ExtraLanguage.Culture.cs) to add new CultureID and CustomCulture.
> For language culture name, please refer to [this page](https://www.alchemysoftware.com/livedocs/ezscript/Topics/Catalyst/Language.htm)

```csharp
namespace ExtraLanguage
{
	public partial class ExtraLanguage
	{
		// In Terraria.Main, the maxMenuItems is only 16, thus we can't add more than 6 custom languages.
		internal static HashSet<CustomCulture> SupportedLanguages { get; } = new()
		{
			{ new CustomCulture(CultureID.ChineseTraditional, "zh-Hant", "正體中文 (Traditional Chinese)") },
			// After adding the CultureID, and then append new CustomCulture here.
			{ new CustomCulture(CultureID.YourLanguage, "Language Culture Name", "The localized text (The language name in English)") },
			
		};
	}

	public enum CultureID
	{
		ChineseTraditional = 10,
		// Add new CultureID here, the Enum value must greater than 10.
	}
}
```

2. In the game's main menu, go to `Workshop/Resource Packs` section and click **Open Folder** button.

3. Create a new folder and follow [this guide](https://www.reddit.com/r/Terraria/comments/on6amf/guide_to_creating_languagedialogueword_packs_in) to create the target language pack.
Your resource pack's file structure should look like this!
```
YourResourcePackName/
├─ icon.png
├─ pack.json
├─ Content/
│  ├─ Localization/
│  │  ├─ {CultureName}.Game.json
│  │  ├─ {CultureName}.Items.json
│  │  ├─ {CultureName}.json
│  │  ├─ {CultureName}.Legacy.json
│  │  ├─ {CultureName}.Projectiles.json
│  │  ├─ {CultureName}.tModLoader.json
│  │  ├─ {CultureName}.Town.json
```

3. Compile the mod source, and then start the game and load the mod!

4. Select the new language you just created and enable your language resource pack.

5. Done!

## For tModLoader mods
### Steps
1. In the game, change the game language to the one you newly created.
2. Open the mod info, which is the one you want to translate with, and then click **Extract Localization** button.
3. The target mod localization folder will pop up, localize each file.
4. Create a new translation mod, and magic will work!
> You can refer to [official tModLoader guidance](https://github.com/tModLoader/tModLoader/wiki/Contributing-Localization) on how to create translation mod!
