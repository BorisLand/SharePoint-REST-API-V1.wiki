How can add an user to SharePoint group with REST API. V1

1. add action "Send an HTTP request to SharePoint
2. select the site collection
3. set Methode to "POST"
4. set the Url to "_api/SP.Utilities.Utility.SendEmail"
5. add parameter Headers
6. add the Headers values

| Key  | Value |
| ------------- | ------------- |
| Accept | application/json;odata=verbose |
| content-type | application/json;odata=verbose |

7. add parameter Body
   add the JSON string



![](https://github.com/BorisLand/SharePoint-REST-API-V1/blob/main/Images/SP.Utilities.Utility.SendEmail.png)