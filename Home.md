# Tell me more about this process
This demonstration will take you through the steps for a consumer workflow to: 

1. Kick-off the Authorization Grant process [1]
2. Authenticate the consumer via the Identity Provider (IdP)
3. Authorize an application and receive an Authorization Bearer Token
4. Test each API via Postman 

# Prerequisites: 

1. Download Postman locally to your machine via the link below [0]
2. Ascertain your FHIR endpoint GUID from your Cerner contact - we'll refer to this as parameter {{tenantId}}; the GUID is an alphanumeric string that will look something like this: **0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca** 
3. Construct your Sandbox FHIR API Base URL, including your {{tenantId}} from the previous step, starting from this template: **https://fhir-myrecord.sandboxcerner.com/dstu2/{{tenantId}}**, with the end result looking like: **https://fhir-myrecord.sandboxcerner.com/dstu2/0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca**

# Launch the Authorization (AuthZ) Demo Application

1. Navigate in your browser to: https://authz-demo.sandboxcerner.com/client/demo

![](https://github.com/adamacrown/SoarianAPICalls/blob/master/Screen%20Shot%202019-10-10%20at%209.27.52%20AM.png)

2. Add your FHIR Base URL - our example being **https://fhir-myrecord.sandboxcerner.com/dstu2/0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca** - to the first box.
 
3. Click Discover Authorization URLs button.
4. A few fields will autopopulate in the AuthZ Demo App, including Auth Server URI and the Token URI 

# AuthZ Demo Application - Authorization

1. 

# Postman


# References
[0] https://www.getpostman.com/
[1] http://fhir.cerner.com/authorization/#requesting-authorization-on-behalf-of-a-user