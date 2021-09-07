
***
# Whatsapp Business Template Request API

### Table of Content
*  [Endpoint](###Endpoint-API)
*  [Input Parameter](###Input-Parameter)


### Endpoint API
http://203.166.197.162/ApiSendWhatsapp/template_request.php

### Input Parameter
| Parameter | Type | Require | Description |
--- | --- | --- | ---
| uid | string | Yes | Username used to access API
| pwd | string | Yes | Username used to access API
| template_name | string | Yes | Template name which will be registered to Whatsapp Business, use _ (underscore) to separate the template name
| template_content | string | Yes | The content from the template, if there are any dynamic values from the content, use {value_number}




