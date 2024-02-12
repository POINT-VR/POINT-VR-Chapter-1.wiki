# Preface
This guide features a quick tutorial on how to do some tasks related to the localization of *UI text* in the simulation. For localization of subtitles, please refer to [Subtitles](https://github.com/POINT-VR/POINT-VR-Chapter-1/wiki/Subtitles) instead.

We are using Unity's Localization Package ([Quick Start Guide](https://docs.unity3d.com/Packages/com.unity.localization@1.2/manual/QuickStartGuide.html)) to handle translations for UI text.

# Adding a new language
## For translators
1. Download the `Translations.csv` file from this GitHub repository.
> If you already have it downloaded, please make sure that it is fully updated with the latest changes, otherwise you may overwrite someone else's translations!
2. Look for the [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) for the language that you are going to add.
3. Open up `Translations.csv` (you can use Excel) and add a column with the corresponding translations. The column header should follow the format <Language Name in English>(<ISO 639-1 code>).

![image](https://github.com/POINT-VR/POINT-VR-Chapter-1/assets/69097387/3368a2df-89c9-4f95-943a-220fcff6a094)

4. Upload the new file to the GitHub repository at the same place at its original location. If you are not able to do so, let Mireille / Sonali know on Discord!

## For developers
1. Pull from the `develop` / `main` branch (whichever one has the updated translations).
2. Open the POINT VR project on Unity, and navigate to `LocalizationSettings.asset`. In the Inspector, click on `Locale Generator`.

![image](https://github.com/POINT-VR/POINT-VR-Chapter-1/assets/69097387/3aada803-bd1a-4fdc-8732-2051ba6c143c)

3. In the Locale Generator, find the language(s) to be added, ensure that they are selected, then click `Generate Locales`. Save to the `LocalizationAssets` folder.
> At this stage, also help ensure that the column headers in `Translations.csv` match the format `<Name>(Code)` as is listed in the Locale Generator table.

![image](https://github.com/POINT-VR/POINT-VR-Chapter-1/assets/69097387/a0fc4341-e672-4996-91c3-4b92e3c5d00f)

4. From Project View, click on `UI Localization.asset`. Then, click on `Create` in the Inspector for any new locales added.

![image](https://github.com/POINT-VR/POINT-VR-Chapter-1/assets/69097387/5392c663-ea71-41d1-91a0-90fad1b4eed9)

5. Click on `Open in Table Editor`.

![image](https://github.com/POINT-VR/POINT-VR-Chapter-1/assets/69097387/742cd95c-7ffe-4f68-9e55-b9355d3221c5)

6. Within the Table Editor, click on the menu (...) on the top right, Import > CSV and select `Translations.csv`.

![image](https://github.com/POINT-VR/POINT-VR-Chapter-1/assets/69097387/795c8cd8-80e4-4cca-b71e-cbf4bd12bd10)

The table should populate with the new translations and you should be good to go!

# Set Up a UI Element for Localization (Developers Only)

1. Find the TextMeshPro (Text also works but is not used in the project) component that requires localization. Right-click on the component in the Inspector and select `Localize`.

![image](https://github.com/POINT-VR/POINT-VR-Chapter-1/assets/69097387/b9a2b400-5b4c-4236-9c3d-7049866d78c4)

2. This will add a `Localize String Event` to the Inspector. Click on `String Reference` and select the correct key from the dropdown.

![image](https://github.com/POINT-VR/POINT-VR-Chapter-1/assets/69097387/5ff0362f-99cb-46d2-929a-a45d5559080d)

You are all set!


