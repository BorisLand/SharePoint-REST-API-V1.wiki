How can send no-reply E-Mail form SharePoint Online REST API.



add action "Send an HTTP request to SharePoint
select the site collection
set Methode to "POST"
set the Url to "_api/SP.Utilities.Utility.SendEmail"
add parameter Headers
add the Headers values



Accept	application/json;odata=verbose
content-type	application/json;odata=verbose
​​​​​​​
add parameter Body
add the JSON Body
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

if you don't want to add the importance high flag, remove the "AdditionalHeaders" json-property.
if you wont add another properties change the "AdditionalHeaders" json-property.


