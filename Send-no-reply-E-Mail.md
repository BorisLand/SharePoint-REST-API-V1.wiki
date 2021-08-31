How can send no-reply E-Mail form SharePoint Online REST API.<br/>
<br/>
1. add action "Send an HTTP request to SharePoint<br/>
2. select the site collection<br/>
3. set Methode to "POST"<br/>
4. set the Url to "_api/SP.Utilities.Utility.SendEmail"<br/>
5. add parameter Headers<br/>
6. add the Headers values<br/>
<br/>
<table>
<tr><td>Accept</td><td>application/json;odata=verbose</td></tr>
<tr><td>content-type</td><td>application/json;odata=verbose</td></tr>
</table>
<br/>
7. add parameter Body<br/>
   add the JSON Body<br/>
<br/>
`{<br/>`
     `'properties': {<br/>`
         `'__metadata': { 'type': 'SP.Utilities.EmailProperties' },<br/>`
         `'From': '<mail adress>',<br/>`
         `'To': { 'results': ['<mail adress>'] },<br/>`
         `'Subject': 'Subject Text',<br/>`
         `'Body': 'Body Text',<br/>`
         `"AdditionalHeaders":{<br/>`
             `"__metadata":{ "type": "Collection(SP.KeyValue)" },<br/>`
             `"results":<br/>`
             `[<br/>`
                 `{<br/>`
                     `"__metadata": {"type": 'SP.KeyValue'},<br/>`
                     `"Key": "Importance",<br/>`
                     `"Value": 'High',`
                     `"ValueType": "Edm.String"<br/>`
                 `}<br/>`
             `]<br/>`
         `}<br/>`
     `}<br/>`
 `}<br/>`
<br/>
if you don't want to add the importance high flag, remove the "AdditionalHeaders" json-property.<br/>
if you wont add another properties change the "AdditionalHeaders" json-property.<br/>
<br/>
![](https://github.com/BorisLand/SharePoint-REST-API-V1/blob/main/Images/SP.Utilities.Utility.SendEmail.png)