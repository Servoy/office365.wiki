Welcome to the office365 wiki!

This plugin enables the [Javascript API for Office](https://dev.office.com/reference/add-ins/javascript-api-for-office) into a Servoy solution which can run as a Microsoft Office [Add-In](https://dev.office.com/docs/add-ins/overview/office-add-ins).

Microsoft Office Add-in runs interactive HTML5 Web Application, as the Servoy NGClient, allowing you to write/read rich text from/to the document using the Office Javascript API. 

All the API implemented in the office365 plugin are synchronous, execution is resumed only once the task is completed making the programming much easier compared to the asynchronous implementation of the standard Javascript API for Office.
Each API can invoke an optional onError handler, containing the error message, in case of failed operation. 

**Table of contents**
* [Word](https://github.com/Servoy/office365/wiki/Word)