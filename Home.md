
***
# Whatsapp Business Template Request API

### Table of Content
&gt; Request Template API
*  [Overview](#Overview)
*  [Endpoint](#Endpoint-API)
*  [Input Parameter](#Input-Parameter)
*  [Request API e.g](#request-api-eg)
*  [Success Response](#Success-Response)
&gt;  Check Status Template
*  [Endpoint](#endpoint-api-1)
*  [Input Parameter](#input-parameter-1)
*  [Request API e.g](#request-api-eg-1)
*  [Success Response](#Success-Response-1)

## Request Template API
This is documentation which means to explain how to request a template content of messages which want to be broadcast with WA Business Official Channel.

### Endpoint API
http://203.166.197.162/ApiSendWhatsapp/template_request.php

### Input Parameter
| Parameter | Type | Require | Description |
--- | --- | --- | ---
| uid | string | Yes | Username used to access API
| pwd | string | Yes | Username used to access API
| template_title | string | Yes | Template title which will be registered to Whatsapp Business, use _ (underscore) to separate the template name
| template_content | string | Yes | The content from the template, if there are any dynamic values from the content, use [value_number]

### Request API e.g
http://203.166.197.162/ApiSendWhatsapp/template_request.php?uid=reksan&pwd=xxx&template_title=transaksi_belanja_user&template_content=Hai+[1],+terimakasih+telah+berbelanja+di+[2]+sebesar+[3].+Cek+akunmu+untuk+mendapatkan+kesempatan+voucher+[4].+Terimakasih

### Success Response
_&lt;?xml version='1.0' encoding='UTF-8'?&gt;
&lt;PUSH&gt;
	&lt;STATUS&gt;0&lt;/STATUS&gt;
	&lt;TEMPLATEID&gt;TEMPLATE_TITLE&lt;/TEMPLATEID&gt;
	&lt;MSG&gt;SUCCESS&lt;/MSG&gt;
&lt;/PUSH&gt;_

## Check Status Template

### Endpoint API
http://203.166.197.162/ApiSendWhatsapp/check_template.php

### Input Parameter
| Parameter | Type | Require | Description |
--- | --- | --- | ---
| uid | string | Yes | Username used to access API
| pwd | string | Yes | Username used to access API
| template_title | string | Yes | Template title which will be registered to Whatsapp Business, use _ (underscore) to separate the template name

### Request API e.g
http://203.166.197.162/ApiSendWhatsapp/check_template.php?uid=reksan&pwd=xxx&template_title=transaksi_belanja_user

### Success Response
_&lt;?xml version='1.0' encoding='UTF-8'?&gt;
&lt;PUSH&gt;
	&lt;STATUS&gt;0&lt;/STATUS&gt;
	&lt;TEMPLATEID&gt;TEMPLATE_TITLE&lt;/TEMPLATEID&gt;
	&lt;MSG&gt;APPROVED&lt;/MSG&gt;
&lt;/PUSH&gt;_

_&lt;?xml version='1.0' encoding='UTF-8'?&gt;
&lt;PUSH&gt;
	&lt;STATUS&gt;0&lt;/STATUS&gt;
	&lt;TEMPLATEID&gt;TEMPLATE_TITLE&lt;/TEMPLATEID&gt;
	&lt;MSG&gt;REJECTED&lt;/MSG&gt;
&lt;/PUSH&gt;_
