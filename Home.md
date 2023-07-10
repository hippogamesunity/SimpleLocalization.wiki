### Welcome to Simple Localization wiki!
Localizing games and apps with this asset is really simple and fun. In short, how it works:
1) We work with localization sheets on Google Sheets where columns are languages and rows are keys + localized text data. We can invite other team members like devs, translators and editors to work together.
2) Localization sheets can be exported to Unity in CSV format with `LocalizationSettings`.
3) Inside Unity we use LocalizedText component for static texts and localize strings in code with `LocalizationManger`.

### Features
- Localize UI in your project to deliver your game to larger audience
- Switch localization at runtime
- Invite other devs, translators, editors to your document on Google Sheets
- Download localization sheets to your project with `LocalizationSettings`
- Clean and simple C# code
- Unity 2020+ support
- Unity uGUI + TextMeshPro
- Any platform (Standalone, Android, iOS, WebGL)
- No impact to build size and performance

### Dependencies (added automatically)
- com.unity.editorcoroutines
- com.unity.nuget.newtonsoft-json

### Usage
- Create a new document in `Google Sheets`
- Create and fill localization sheets (rows are keys with data and columns are languages)
- Set **public read permissions** for your table (otherwise, refer to **Plan B**)
- In Unity, navigate to `Window / Simple Localization / Settings`
- Set `Table Id` and press `Resolve Sheets` (or set sheets manually)
- Localization settings are stored in a scriptable object `Settings.asset` that provides the same functionality as `Settings` window
- Press `Download Sheets`, all sheets shall be downloaded to `SimpleLocalization / Resources / Localization`
- Add `LocalizedText` component to static `Text` components
- Add `LocalizedDropdown` component to static `Dropdown` components
- If you’re using **TextMeshPro**, create a new script `LocalizeTextTMP` based on `LocalizeText`
- When your app starts (in Start or Awake), call `LocalizationManager.Read` to read localization sheets (please refer to `Example.cs`)
- Change the active language by setting `LocalizationManager.Language`
- Press `Review` button to write a review and make me happy =)

### Plan B
- If you can't set public permissions for some reasons, you can export sheets manually
- Export each sheet to CSV format
- Put sheets to `SimpleLocalization / Resources / Localization`

### How to get Table Id and Sheet Id:
Let's say your table has the following URL: https://docs.google.com/spreadsheets/d/1RvKY3VE_y5FPhEECCa5dv4F7REJ7rBtGzQg9Z_B_DE4/edit#gid=331980525

In this case, your Table Id is `1RvKY3VE_y5FPhEECCa5dv4F7REJ7rBtGzQg9Z_B_DE4` and Sheet Id is `331980525` (the `gid` parameter).

### What about paid features?
You can support my asset by purchasing the **paid version**. It contains `LocalizationEditor` that provides a few useful features:
- Edit localization texts and add new keys in Unity directly
- Upload new data from Unity to Google Sheets
- Auto-translate missing localization cells

Please note, that `LocalizationEditor` requires **public write permissions** in Google Sheets.

### Contact me:
- On Discord: https://discord.gg/4ht2AhW
- In your review: http://u3d.as/1cWr
- By email: hippogamesunity@mail.com




