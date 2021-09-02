Get:
```javascript
Invoke-PnPSPRestMethod -Method Get -Url "<Site Collection Url>/_api/web/lists/GetByTitle('Site%20Pages')/GetItemById(2)/Comments" -ContentType "application/json;odata=verbose"
```

Delete:
```javascript
Invoke-PnPSPRestMethod -Method Delete -Url "<Site Collection Url>/_api/web/lists/GetByTitle('Site%20Pages')/GetItemById(2)/Comments(1)" -ContentType "application/json;odata=verbose"
```