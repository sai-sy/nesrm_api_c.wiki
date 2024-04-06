# API Authorization
This API acts as a non-public-facing database connection middleware. Other services such as NESRM ADMIN and EventSpark will need to connect to the database and will do so through this API. API Keys can be provisioned for each service. 

# End User Access & Row Level Security Design
A lot of thought has been given as to how to manage this data. A SaaS would manage some sort of multi-tenant environment, but that seems inconducive to rapid growth and initial SwaS usage. Here is an outline of how permission to data will work. You can have access to “campaign”s, which will give you access to “campaign card”s, which will give you access to all the “person”s that have a “campaign card” associated with that “campaign”. That way as you work on more campaigns, you are ever growing your audience and your own history. You only have access to information related to “campaign”s and “campaign card”s you have access to.
## Implementation
This logic is too complicated and too important to leave for the end products to all apply. This needs to be implemented at the API level. This means we need to authorize the service that is calling the API but also authorize the end user being allowed to access the resource being called. Bearer JWT.
