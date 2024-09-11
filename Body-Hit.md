
***
# Whatsapp Business Hit Request API

### Table of Content
&gt; Request Hit API
*  [Overview](#Overview)
*  [Endpoint](#Endpoint-API)
*  [Input Parameter](#Input-Parameter)
*  [Request API e.g](#request-api-eg)
*  [Request API with Carousel e.g](#request-api-with-carousel-e.g)
*  [Success Response](#Success-Response)

## Broadcast Template Message API
This is documentation which means to explain how to broadcast template message with WA Business Official Channel.

### Endpoint API
https://pesanwa.net/ApiSendWhatsapp/receive.php

### Input Parameter
| Parameter | Type | Require | Description |
--- | --- | --- | ---
| uid | string | Yes | Username used to access API
| pwd | string | Yes | Username used to access API
| wauser | string | Yes | Destination number of Whatsapp
| wa_template | string | Yes | Template Title From Message
| params | string | No | Params used for fill the dynamic params in the template message (use \| (pipeline) for separate each params)
| carousel_params | string | No | Carousel Params use if the template message is Carousel Template (use \| for separate between cards and use : (colon) for separate each params in card if per card have parameterized message)

### Request API e.g
https://pesanwa.net/ApiSendWhatsapp/receive.php?wa_template=template_without_carousel&uid=pesan&transid=hHi793514&pwd=xxxx&wauser=628xxxx&params=124421

### Request API with Carousel e.g
https://pesanwa.net/ApiSendWhatsapp/receive.php?wa_template=template_without_carousel&uid=pesan&transid=hHi793514&pwd=xxxx&wauser=628xxxx&carousel_params=0:param1:param2|1:param1:param2|2:param1:param2

### Success Response
```xml
<?xml version="1.0" encoding="UTF-8"?>
<PUSH>
  <STATUS>0</STATUS>
  <TRANSID>123456</TRANSID>
  <MSG>Success Quota : -1.0 Valid Period : 31/12/2026</MSG>
</PUSH>
```

