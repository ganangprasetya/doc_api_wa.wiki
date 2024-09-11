
***
# Whatsapp Business Hit Request API

### Table of Content
&gt; Request Hit API
*  [Overview](#Overview)
*  [Endpoint](#Endpoint-API)
*  [Input Parameter](#Input-Parameter)
*  [Request API e.g](#request-api-eg)
*  [Request API e.g for Carousel](#request-api-eg-for-carousel)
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

### Request API e.g
https://pesanwa.net/ApiSendWhatsapp/template_request.php?uid=reksan&pwd=xxx&template_title=transaksi_belanja_user&template_content=Hai+[1],+terimakasih+telah+berbelanja+di+[2]+sebesar+[3].+Cek+akunmu+untuk+mendapatkan+kesempatan+voucher+[4].+Terimakasih&button1Name=Call+Us&button1Data=62821xxxx&button2Name=Pay+Bill&button2Data=dynamic&imageUrl=https://www.fifgroup.co.id/uploads/images/fifgroup.jpg

### Success Response
```xml
<?xml version="1.0" encoding="UTF-8"?>
<PUSH>
  <STATUS>0</STATUS>
  <TRANSID>123456</TRANSID>
  <MSG>Success Quota : -1.0 Valid Period : 31/12/2026</MSG>
</PUSH>
```
```xml
<?xml version="1.0" encoding="UTF-8"?>
<PUSH>
  <STATUS>0</STATUS>
  <TRANSID>123456</TRANSID>
  <MSG>Success Quota : -1.0 Valid Period : 31/12/2026</MSG>
</PUSH>
```

