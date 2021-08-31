**How can remove default "Member Group" with Edit Permissions.**

1. add action "Send an HTTP request to SharePoint
2. select the site collection
3. set Methode to "POST"
4. set the Url "/_api/Lists/GetByTitle('List Title')/items('add id field')/roleassignments/removeroleassignment(principalid='groupID',roledefid='permission level')"

**groupID:**
```javascript
Member Group = 5
Visitor Group = 4
Owner Group = 3
```

**permission level:**
```javascript
Edit = 1073741830
Read = 1073741826
Full Control = 1073741829
Contribute = 1073741827
```

![](https://github.com/BorisLand/SharePoint-REST-API-V1/blob/main/Images/Remove%20default%20Member%20Group%20with%20Edit%20Permissions.png)