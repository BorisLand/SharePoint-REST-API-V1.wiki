Get:
```javascript
Invoke-PnPSPRestMethod -Method Get -Url "<Site Collection Url>/_api/web/lists/GetByTitle('Site%20Pages')/GetItemById(2)/Comments" -ContentType "application/json;odata=verbose"
```

Get replies:
```javascript
Invoke-PnPSPRestMethod -Method Get -Url "<Site Collection Url>/_api/web/lists('1f583899-0f2d-4b14-8646-286846e16cb0')/GetItemById(2)/Comments(3)/replies" -ContentType "application/json;odata=verbose"
```

Delete:
```javascript
Invoke-PnPSPRestMethod -Method Delete -Url "<Site Collection Url>/_api/web/lists/GetByTitle('Site%20Pages')/GetItemById(2)/Comments(1)" -ContentType "application/json;odata=verbose"
```