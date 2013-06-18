## Positive Acknowledgment for successful request submission

Your request has been received. Fulfillment details will follow within 24 hrs via email and text message. 


## Duplicate requests within 24 hours
We have already received your request. Please refrain from sending multiple requests. 

## PCMO Responses   _(for both web form and text messages)_
PCMO's respond to medical supply requests within 24 hours. User research conducted with Patrick Choquette revealed the following 4 variations which are presented below.
These messages are located in medlink\app\assets\javascripts\controllers\order_show.coffee

* 1)Pickup: Please pick up your request at this [enter location here] by this [enter date here].
* 2) Purchase & Reimburse: We do not have your requested item in stock please purchase elsewhere and allow us to reimburse you. 
* 3) Delivery: Your request is estimated to arrive at your location on this date [enter date here].  
* 4) Special Instructions: Please contact me via phone or email at your earliest convenience concerning your request. 

## Parse Errors

Your request was not submitted. Please resubmit your request in this Format: 
PCVID,Supply short name, dose, qty, location.  


## Validation Errors

### PCVID Invalid:  
Your request was not submitted because the PCVID was incorrect. Please resubmit your request in this format: PCVID, Supply short name, dose, qty, location.

### Supply short name invalid:  
Your request was not submitted because supply name was incorrect. Please resubmit the request in this format: PCVID, Supply short name, dose, qty, location.

### Dose Invalid:  
Your request was not submitted because dose was incorrect. Please resubmit the request in this format: PCVID, Supply short name, dose, qty, location.

### Qty Invalid:  
Your request was not submitted because quantity was incorrect. Please resubmit the request in this format: PCVID, Supply short name, dose, qty, location.

### Location Invalid:  
Your request was not submitted because your location was incorrect. Please resubmit the request in this format: PCVID, Supply short name, dose, qty, location.

