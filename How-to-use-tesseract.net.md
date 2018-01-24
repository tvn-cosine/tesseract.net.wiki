# How to use tesseract.net api.

### Installing tesseract.net
1. Download nuget from [tesseract.net](https://www.nuget.org/packages/tesseract.net/)
2. Ensure the dll's are set to CopyToOutputDirectory as below
![Set to include](https://github.com/tvn-cosine/tvn-cosine/blob/master/local/images/CopyIfNewerLibv2.jpg)

### Using the api 
```java
    string dataPath = @"C:/Tesseract/tessdata/";
    string language = @"eng";
    using (var api = new TessBaseAPI(dataPath, language))
    {
        api.Process(inputFile, true);
        string text = api.GetUTF8Text();
    }
```
 
## To understand how the TessBaseApi objects work visit this link:
[https://github.com/tesseract-ocr/tesseract/wiki/APIExample](https://github.com/tesseract-ocr/tesseract/wiki/APIExample)
