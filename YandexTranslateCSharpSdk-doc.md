**YandexTranslateCSharpSdk** consists of three public classes:

**TranslateManager**

The aim of this class is translate a piece of text from one language to another.

    TranslateManager translateManager = new TranslateManager();
    translateManager.ApiKey = "theKeyYouGotFromYandexHere";
    string englishText = "Hello, World";
    string translatedText = await translateManager.TranslateText(englishText, "en-ru");

**LanguagesManager**

This class is intended for getting the list of languages supported by API:

    LanguagesManager langManager = new LanguagesManager();
    langManager.ApiKey = "theKeyYouGotFromYandexHere";
    List<string> languages = await langManager.GetLanguages();            

**DetectLanguageManager**

This class is able to detect language if it has some text.

    DetectLanguageManager detectManager = new DetectLanguageManager();
    detectManager.ApiKey = "theKeyYouGotFromYandexHere";
    string result = await detectManager.DetectLanguage("Hello, World");