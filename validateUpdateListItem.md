Update ListItem (example: Rename File)

![image](https://github.com/user-attachments/assets/cf5a2854-24c8-4ba4-94a4-21522462c7c3)

URI:
_api/web/lists/GetbyTitle('Kamera 1')/items(@{body('Get_file_properties')?['ID']})/validateUpdateListItem

Text:
{
  "formValues": [
    {
      "FieldName": "FileLeafRef",
      "FieldValue": "x1 - @{formatDateTime(outputs('Get_file_properties')?['body/Erstellungsdatum'], 'yyyy-MM-dd_HH-mm-ss')}.JPG"
    }
  ]
}