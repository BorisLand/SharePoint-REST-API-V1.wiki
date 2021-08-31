**How can break role inheritance for listItem.**

1. add action "Send an HTTP request to SharePoint
2. select the site collection
3. set Methode to "POST"
4. set the Url "/_api/Lists/GetByTitle('List Title')/items(add id field)/breakroleinheritance(copyRoleAssignments=true,clearSubscopes=false)"

![](https://github.com/BorisLand/SharePoint-REST-API-V1/blob/main/Images/Break%20List%20Item%20Permissions.png)