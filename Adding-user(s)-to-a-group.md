**How can add an user to SharePoint group with REST API. V1**

1. add action "Send an HTTP request to SharePoint
2. select the site collection
3. set Methode to "POST"
4. set the Url to "_api/Web/SiteGroups/GetByName('<grouname>')/users"
5. add parameter Headers

| Key  | Value |
| ------------- | ------------- |
| Accept | application/json;odata=verbose |
| content-type | application/json;odata=verbose |

6. add parameter Body JSON string

```javascript
{
    '__metadata': { 'type': 'SP.User' },
    'LoginName': '<user claims>'
}
```

![](https://github.com/BorisLand/SharePoint-REST-API-V1/blob/main/Images/AddingUsersToGroup.png)