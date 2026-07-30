LEDGEWAY PLATFORM OVERVIEW :

Ledgeway is a simulated fintech/banking application. A user can register, log in, create a wallet, view their balance, send money, schedule transfers, complete KYC, receive notifications, and view their transaction history.
Basically, when a user interacts with the application, the request starts at the web application and goes through the API Gateway. The Gateway authenticates the request and routes it to the appropriate backend service. Each service owns a specific area of the platform, such as authentication, customer profiles, wallets, transfers, notifications, or auditing.

The Ledgeway documentation confirms that the web app is the user-facing interface and that backend requests go through the API Gateway rather than directly to individual services.

FUNCTIONAL REQUREMENTS:

This is the customer point of view and what they can do on the app. 

A user should be able to:
* Create an account.
* Log in.
* View their profile.
* Complete KYC.
* Upload identity documents.
* Create a wallet.
* View their balance.
* Move money into savings pots.
* Add beneficiaries.
* Get a transfer quote.
* Send money.
* Schedule future or recurring transfers.
* View transaction history.
* Download statements.
* Receive notifications.
The platform also needs to support operational functionality, such as maintaining an audit trail and performing reconciliation checks.

NON FUNCTIONAL REQUIREMENTS :

For Ledgeway, we would be discussing:

Security
How do we protect:
* Passwords?
* Authentication tokens?
* Personal information?
* KYC documents?
* Financial data?

Scalability
What happens if Ledgeway grows from:

1,000 users
      ↓
100,000 users
      ↓
1 million users

Can we add more application capacity without redesigning everything?

Availability
What happens if one server or Availability Zone fails?
Can users still access Ledgeway?

Reliability
Can we trust the system not to:
* Lose transfers?
* Duplicate transfers?
* Lose queued work?
* Incorrectly update balances?

Observability
Can engineers answer:
"Why did this transfer fail?"
or:
"Why is the API slow?

Auditability
Can we answer:
"Who did what, when did they do it, and what happened afterwards?"

This is particularly important because, with the Ledgeway architecture, Ledgeway maintains an immutable audit trail and reconciliation functionality.

4. BACK -OF-THE-ENVELOPE CALCULATIONS.

"For this Ledgeway architecture, I am assuming Ledgeway has 100,000 registered users, with 20,000 daily active users."

Suppose each active user makes:

50 requests per day

Then:

20,000 users × 50 requests
= 1,000,000 requests per day

Average requests per second:

1,000,000 ÷ 86,400
≈ 12 requests per second

Then assume peak traffic is 5 times higher:

12 × 5
≈ 60 requests per second

"Based on these assumptions, I would initially design the application tier to handle approximately 60 requests per second at peak, with the ability to scale horizontally as demand increases."

Proposed AWS Architecture:

WEB APP- We choose React/Vite Web App - Amazon S3 - CloudFront. 

Why? Because the web app is a static frontend, so hosting the built files in S3 and delivering them through CloudFront provides scalable and efficient content delivery without managing web servers.

The platform documentation specifically says the current MinIO document storage can be replaced by Amazon S3 in AWS.

Backend Services- Choosing ECS + Fargate │ 
API Gateway 
Auth Service 
User Profile Service 
Wallet Ledger Service 
Transfer Orchestrator 
Notifications Service 
Audit Service

Why?

Ledgeway is already structured as independent services, so I would run each service as a separate containerised workload on ECS with Fargate. This allows services to be deployed and scaled independently without managing the underlying EC2 servers.

DATA BASE - Choosing Amazon RDS / Aurora PostgreSQL

Why?
Because Ledgeway currently uses PostgreSQL, and financial operations require transactional consistency. The platform documentation specifically highlights PostgreSQL transactions as essential for ensuring related financial operations succeed or fail together.

QUEUE- Choosing Redis - Amazon SQS- 

Why?

The platform already uses Redis for background transfer and notification processing and explicitly states that it can switch to SQS when deployed to AWS.- "I will use SQS because transfer processing is asynchronous. The transfer service can accept a request and return a pending response immediately, while the background worker processes the transfer independently. SQS provides durable message queuing and allows failed messages to be retried without blocking the user-facing API.


ASSUMPTIONS AND TRADE-OFFS

Assumptions - I assume the platform needs high availability but does not require multi-region active-active deployment at its initial scale.

Trade Offs- A multi-AZ architecture provides resilience against an Availability Zone failure, but the platform could still be affected by a regional outage.

