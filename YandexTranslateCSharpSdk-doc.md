**YandexTranslateCSharpSdk** 

Public class you should use is called

**YandexTranslateSdk**

You are able to get access to all the functionality of Yandex.Translate with the help of this wrapper class.

You can translate a piece of text from one language to another.

    YandexTranslateSdk wrapper = new YandexTranslateSdk();
    wrapper.ApiKey = "theKeyYouGotFromYandexHere";
    string englishText = "Hello, World";
    string translatedText = await wrapper.TranslateText(englishText, "en-ru");

Ggetting the list of languages supported by API is also possible:

    YandexTranslateSdk wrapper = new YandexTranslateSdk();
    wrapper.ApiKey = "theKeyYouGotFromYandexHere";
    List<string> languages = await wrapper.GetLanguages();            

This class is able to detect language if it has some text.

    YandexTranslateSdk wrapper = new YandexTranslateSdk();
    wrapper.ApiKey = "theKeyYouGotFromYandexHere";
    string result = await wrapper.DetectLanguage("Hello, World");