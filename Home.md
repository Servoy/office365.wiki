Welcome to the office365 wiki!


# Word API
| Method | Params | Return       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| isOfficeEnabled | | Boolean | Returns true if Office API are correctly enabled. |
| getDownloadUrl |  | String | Returns the url to download the document. |
| getDocumentUrl |  | String | Returns the url to the online document. |
| getSelectedData | onError:Function | String | Returns the selected data. |
| setSelectedData | text:String, coercionType:String, onError:Function | Boolean | Set data into the current selection. |
| selectBody | selectionMode:String, onError:Function | Boolean | Set selection in the body. |
| searchBody | searchText:String, searchOptions:Object, onError:Function | Boolean | Search for text in the body. |
| getBodyText | loadOptions:Object, onError:Function | String | Returns the body of the document as a text. |
| getBodyOoxml | onError:Function | String | Returns the body of the document as a Ooxml. |
| getBodyHtml | onError:Function | String | Returns the body of the document as HTML. |
| insertTextToBody | text:String, [insertLocation](#insertlocation):String, onError:Function | Boolean | Inserts text at the given location. Default end. |
| insertHtmlToBody | htmlText:String, [insertLocation](#insertlocation):String, onError:Function | Boolean | Inserts text at the given location. Default end. |
| insertOoxmlToBody | ooxmlText:String, [insertLocation](#insertlocation):String, onError:Function | Boolean | Inserts the ooxml at the given location. Default end. |
| insertBindingToBody | text:String, insertLocation:text, onError:Function | String |  |
| getAllBindings | onError:Function | Object |  |
| getBinding | id:String, onError:Function | Object |  |
| goToBinding | id:String, selectBinding:Boolean, onError:Function | Boolean |  |
| addBindingFromSelection | bindingType:String, id:String ,onError:Function | Boolean |  |
| setBindingData | text:String, [insertLocation](#insertlocation):String, onError:Function | String |  |
| addBindingFromPrompt|  |  |  |

### insertLocation

| Value       | Description
| :---------  | :-------------------------------------------------------------------|
| End | Insert at the end. |
| Replace | Replace the content. |
| Start | Insert at the beginnint. |

