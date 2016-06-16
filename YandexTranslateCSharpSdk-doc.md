**YandexTranslateCSharpSdk** consists of three public classes:

**TranslateManager**

**LanguagesManager**

This class is intended for getting the list of languages supported by API:

    LanguagesManager langManager = new LanguagesManager();
    langManager.ApiKey = "theKeyYouGotFromYandexHere";
    List<string> languages = await langManager.GetLanguages();            

**DetectLanguageManager**
