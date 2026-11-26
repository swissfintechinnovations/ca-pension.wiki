# Structure of the involved APIs
The involved APIs are structured into blocks as shown in the following figure. These blocks are developed independently and can be implemented individually by the pension fund (or its service provider). CA-Pension only defines the Pension API.

![API Structure](https://github.com/swissfintechinnovations/ca-pension/assets/145990118/440ecc75-1bf3-4936-908b-3e8f8440a0c2)

## Pension API
The Pension API can be used to query information about the insured person, the pension statement, the insurance policy and pension plans. In addition, pension statements can be generated as PDF files or already generated ones can be downloaded. The API further allows to simulate the effects of salary changes and of a voluntary purchase into the pension fund. Finally account transactions of the retirement assets of a policy can be retrieved.

## Consent API
With the Consent API, an application queries for which data the user has given access rights.

## Directory API
The centrally operated Directory API provides information on all parties involved. This includes, on the one hand, pension funds that implement the common API and, on the other hand, applications that access data via the common API. Unlike the other APIs, this API is not implemented by the pension funds, but only once by a central governing body.