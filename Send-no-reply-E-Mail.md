How can send no-reply E-Mail form SharePoint Online REST API.<br/>
<br/>
1. add action "Send an HTTP request to SharePoint<br/>
2. select the site collection<br/>
3. set Methode to "POST"<br/>
4. set the Url to "_api/SP.Utilities.Utility.SendEmail"<br/>
5. add parameter Headers<br/>
6. add the Headers values<br/>

| First Header  | Second Header |
| ------------- | ------------- |
| Accept | application/json;odata=verbose |
| content-type | application/json;odata=verbose |
</table>
<br/>
7. add parameter Body<br/>
   add the JSON Body

```json
{
     'properties': {
         '__metadata': { 'type': 'SP.Utilities.EmailProperties' },
         'From': '<mail adress>',
         'To': { 'results': ['<mail adress>'] },
         'Subject': 'Subject Text',
         'Body': 'Body Text',
         "AdditionalHeaders":{
             "__metadata":{ "type": "Collection(SP.KeyValue)" },
             "results":
             [
                 {
                     "__metadata": {"type": 'SP.KeyValue'},
                     "Key": "Importance",
                     "Value": 'High',
                     "ValueType": "Edm.String"
                 }
             ]
         }
     }
 }
```

if you don't want to add the importance high flag, remove the "AdditionalHeaders" json-property.<br/>
if you wont add another properties change the "AdditionalHeaders" json-property.<br/>
<br/>
![](https://github.com/BorisLand/SharePoint-REST-API-V1/blob/main/Images/SP.Utilities.Utility.SendEmail.png)