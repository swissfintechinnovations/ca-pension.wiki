# Structure of the APIs
The APIs offered are structured into blocks as shown in the following figure. These blocks are developed independently and can be implemented individually by the pension fund.


![API Structure](https://github.com/swissfintechinnovations/ca-pension/assets/145990118/7b896aa7-9fa1-4135-b826-b90707bd5650)

## Consent API
With the Consent API, an application queries for which data the user has given access rights.

## Policies API
The policy data API can be used to query information about the insured person and the insurance policy. In addition, insurance certificates can be generated as PDF files or already generated ones can be downloaded.

## Purchases API
The Purchases API allows to simulate the effects of a voluntary purchase into the pension fund and to start a purchase.

## Transactions API
The account transactions API returns the account transactions of the retirement assets of a policy.

## Directory API
The centrally operated Directory API provides information on all parties involved. This includes, on the one hand, pension funds that implement the common API and, on the other hand, applications that access data via the common API. Unlike the other APIs, this API is not implemented by the pension funds, but only once by the OpenPK project.