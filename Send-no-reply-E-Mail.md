How can send no-reply E-Mail form SharePoint Online REST API.

1. add action "Send an HTTP request to SharePoint
2. select the site collection
3. set Methode to "POST"
4. set the Url to "_api/SP.Utilities.Utility.SendEmail"
5. add parameter Headers
6. add the Headers values

`   Accept   application/json;odata=verbose`
   `content-type   application/json;odata=verbose`


7. add parameter Body
   add the JSON Body

`{`
`     'properties': {`
`         '__metadata': { 'type': 'SP.Utilities.EmailProperties' },`
`         'From': '<mail adress>',`
`         'To': { 'results': ['<mail adress>'] },`
`         'Subject': 'Subject Text',`
`         'Body': 'Body Text',`
`         "AdditionalHeaders":{`
`             "__metadata":{ "type": "Collection(SP.KeyValue)" },`
`             "results":`
`             [`
`                 {`
`                     "__metadata": {"type": 'SP.KeyValue'},`
`                     "Key": "Importance",`
`                     "Value": 'High',`
`                     "ValueType": "Edm.String"`
`                 }`
`             ]`
`         }`
`     }`
` }`

if you don't want to add the importance high flag, remove the "AdditionalHeaders" json-property.
if you wont add another properties change the "AdditionalHeaders" json-property.

![](https://github.com/BorisLand/SharePoint-REST-API-V1/blob/main/Images/SP.Utilities.Utility.SendEmail.png)