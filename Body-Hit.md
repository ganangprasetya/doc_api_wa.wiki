
***
# Whatsapp Business Template Request API

### Table of Content
&gt; Request Template API
*  [Overview](#Overview)
*  [Endpoint](#Endpoint-API)
*  [Input Parameter](#Input-Parameter)
*  [Request API e.g](#request-api-eg)
*  [Request API e.g for Carousel](#request-api-eg-for-carousel)
*  [Success Response](#Success-Response)
&gt;  Check Status Template
*  [Endpoint](#endpoint-api-1)
*  [Input Parameter](#input-parameter-1)
*  [Request API e.g](#request-api-eg-1)
*  [Success Response](#Success-Response-1)

## Request Template API
This is documentation which means to explain how to request a template content of messages which want to be broadcast with WA Business Official Channel.

### Endpoint API
https://pesanwa.net/ApiSendWhatsapp/template_request.php

### Input Parameter
| Parameter | Type | Require | Description |
--- | --- | --- | ---
| uid | string | Yes | Username used to access API
| pwd | string | Yes | Username used to access API
| template_title | string | Yes | Template title which will be registered to Whatsapp Business, use _ (underscore) to separate the template name
| template_content | string | Yes | The content from the template, if there are any dynamic values from the content, use [value_number]
| imageUrl| string | No| The URL from image
| button1Name| string | No| the name of action button 1
| button2Name| string | No| the name of action button 2
| button3Name| string | No| the name of action button 3
| button1Data| string | No| the data of action button 1 (URL or phone number, if the parameter is dynamic, please fill with dynamic)
| button2Data| string | No| the data of action button 2 (URL or phone number, if the parameter is dynamic, please fill with dynamic)
| button3Data| string | No| the data of action button 3 (URL or phone number, if the parameter is dynamic, please fill with dynamic)
| button3Data| string | No| the data of action button 3 (URL or phone number, if the parameter is dynamic, please fill with dynamic)
| carousel1Body| string | No| the data of carousel body 1 (content from the card 1 can use parameterized with [1])
| carousel1Image| string | Yes if carousel1Body Filled| The URL from image carousel card 1
| carousel1Button| string | Yes if carousel1Body Filled| the data of action caorousel 1 button 1 (example fill : QUICK_REPLY\|Mau or if use URL : URL\|Buy now\|https://bit.ly/xxx )
| carousel1Button2| string | No| the data of action caorousel 1 button 2 (example fill : QUICK_REPLY\|Mau or if use URL : URL\|Buy now\|https://bit.ly/xxx )
| carousel2Body| string | No| the data of carousel body card 2 (content from the card 1 can use parameterized with [1])
| carousel2Image| string | Yes if carousel2Body Filled| The URL from image carousel card 2
| carousel2Button| string | Yes if carousel2Body Filled| the data of action caorousel 2 button 1 (example fill : QUICK_REPLY\|Mau or if use URL : URL\|Buy now\|https://bit.ly/xxx )
| carousel2Button2| string | No| the data of action caorousel 2 button 2 (example fill : QUICK_REPLY\|Mau or if use URL : URL\|Buy now\|https://bit.ly/xxx )
| carousel3Body| string | No| the data of carousel body 1 (content from the card 1 can use parameterized with [1])
| carousel3Image| string | Yes if carousel3Body Filled| The URL from image carousel card 3
| carousel3Button| string | Yes if carousel3Body Filled| the data of action caorousel 3 button 1 (example fill : QUICK_REPLY\|Mau or if use URL : URL\|Buy now\|https://bit.ly/xxx )
| carousel3Button2| string | No| the data of action caorousel 3 button 2 (example fill : QUICK_REPLY\|Mau or if use URL : URL\|Buy now\|https://bit.ly/xxx )

### Request API e.g
https://pesanwa.net/ApiSendWhatsapp/template_request.php?uid=reksan&pwd=xxx&template_title=transaksi_belanja_user&template_content=Hai+[1],+terimakasih+telah+berbelanja+di+[2]+sebesar+[3].+Cek+akunmu+untuk+mendapatkan+kesempatan+voucher+[4].+Terimakasih&button1Name=Call+Us&button1Data=62821xxxx&button2Name=Pay+Bill&button2Data=dynamic&imageUrl=https://www.fifgroup.co.id/uploads/images/fifgroup.jpg

### Request API e.g for Carousel
[https://pesanwa.net/ApiSendWhatsapp/template_request.php?uid=admin&pwd=internet123&template_title=transaksi_belanja_user&template_content=Hai [1] mantap sekali gas [2]&carousel1Body=Rare lemons for unique cocktails. Use code 12345 off all produce.&carousel1Image=https://fifgroup.co.id/uploads/images/1724214177-fcg-promotion-moxa-mart-1042x429.jpg&carousel1Button=QUICK_REPLY|Mau&carousel1Button2=URL|Buy now|https://bit.ly/xxx&carousel2Body=Rare lemons for unique cocktails. Use code 12345 off all produce.&carousel2Image=https://fifgroup.co.id/uploads/images/1724297029-whatsapp-image-2024-08-22-at-102040.jpeg&carousel2Button=QUICK_REPLY|mantap sekali&carousel2Button2=URL|Buy now|https://bit.ly/xxx](https://pesanwa.net/ApiSendWhatsapp/template_request.php?uid=admin&pwd=internet123&template_title=transaksi_belanja_user&template_content=Hai+[1]+mantap+sekali+gas+[2]&carousel1Body=Rare+lemons+for+unique+cocktails.+Use+code+12345+off+all+produce.&carousel1Image=https://fifgroup.co.id/uploads/images/1724214177-fcg-promotion-moxa-mart-1042x429.jpg&carousel1Button=QUICK_REPLY|Mau&carousel1Button2=URL|Buy+now|https://bit.ly/xxx&carousel2Body=Rare+lemons+for+unique+cocktails.+Use+code+12345+off+all+produce.&carousel2Image=https://fifgroup.co.id/uploads/images/1724297029-whatsapp-image-2024-08-22-at-102040.jpeg&carousel2Button=QUICK_REPLY|mantap+sekali&carousel2Button2=URL|Buy+now|https://bit.ly/xxx)

### Success Response
_&lt;?xml version='1.0' encoding='UTF-8'?&gt;
&lt;PUSH&gt;
	&lt;STATUS&gt;0&lt;/STATUS&gt;
	&lt;TEMPLATEID&gt;TEMPLATE_TITLE&lt;/TEMPLATEID&gt;
	&lt;MSG&gt;SUCCESS&lt;/MSG&gt;
&lt;/PUSH&gt;_

## Check Status Template

### Endpoint API
https://pesanwa.net/ApiSendWhatsapp/check_template.php

### Input Parameter
| Parameter | Type | Require | Description |
--- | --- | --- | ---
| uid | string | Yes | Username used to access API
| pwd | string | Yes | Username used to access API
| template_title | string | Yes | Template title which will be registered to Whatsapp Business, use _ (underscore) to separate the template name

### Request API e.g
https://pesanwa.net/ApiSendWhatsapp/check_template.php?uid=reksan&pwd=xxx&template_title=transaksi_belanja_user

### Success Response
_&lt;?xml version='1.0' encoding='UTF-8'?&gt;
&lt;PUSH&gt;
	&lt;STATUS&gt;0&lt;/STATUS&gt;
	&lt;TEMPLATEID&gt;TEMPLATE_TITLE&lt;/TEMPLATEID&gt;
	&lt;MSG&gt;WAITING&lt;/MSG&gt;
&lt;/PUSH&gt;_

_&lt;?xml version='1.0' encoding='UTF-8'?&gt;
&lt;PUSH&gt;
	&lt;STATUS&gt;0&lt;/STATUS&gt;
	&lt;TEMPLATEID&gt;TEMPLATE_TITLE&lt;/TEMPLATEID&gt;
	&lt;TYPE&gt;MARKETING&lt;/TYPE&gt;
	&lt;MSG&gt;APPROVED&lt;/MSG&gt;
&lt;/PUSH&gt;_

_&lt;?xml version='1.0' encoding='UTF-8'?&gt;
&lt;PUSH&gt;
	&lt;STATUS&gt;0&lt;/STATUS&gt;
	&lt;TEMPLATEID&gt;TEMPLATE_TITLE&lt;/TEMPLATEID&gt;
	&lt;MSG&gt;REJECTED&lt;/MSG&gt;
&lt;/PUSH&gt;_
