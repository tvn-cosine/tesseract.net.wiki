### Example how to create an instance of the TessBaseAPI


`string dataPath= "./tessdata/";`
`string language = "eng";`
`OcrEngineMode oem = OcrEngineMode.DEFAULT;`
`PageSegmentationMode psm = PageSegmentationMode.AUTO_OSD;`

`TessBaseAPI tessBaseAPI = new TessBaseAPI();`

`// Initialize tesseract-ocr  `
`if (!tessBaseAPI.Init(dataPath, language, oem))`
`{`
    `throw new Exception("Could not initialize tesseract.");`
`}`

`// Set the Page Segmentation mode`
`tessBaseAPI.SetPageSegMode(psm);`
