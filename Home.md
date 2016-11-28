Welcome to the office365 wiki!


# Word API
| Method | Params | Return       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| isOfficeEnabled | | Boolean | Returns true if Office API are correctly enabled. |
| getDownloadUrl |  | String | Returns the url to download the document. |
| getDocumentUrl |  | String | Returns the url to the online document. |
| getSelectedData | onError:Function | String | Returns the selected data. |
| setSelectedData | text:String, coercionType:String, onError:Function | Boolean | Set data into the current selection. |
| getText | loadOptions:Object, onError:Function | String | Returns the body of the document as a text. |
| getOoxml | onError:Function | String | Returns the body of the document as a Ooxml. |
| getHtml | onError:Function | String | Returns the body of the document as HTML. |
| insertText | text:String, insertLocation:text, onError:Function | Boolean | Inserts text at the given location. |
| insertOoxml | ooxmlText:String, insertLocation:text, onError:Function | Boolean | Inserts the ooxml at the given location. |
| insertBinding | text:String, insertLocation:text, onError:Function | String |  |
| setBindingData| text:String, insertLocation:text, onError:Function | String |  |



