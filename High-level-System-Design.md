## AirQualityMx high level system design


### Definitions Acronyms
- AQI: Air Quality Index
- AWS: Amazon Web Services
- US EPA: United States Environmental Protection Agency
- MIT License: Permissive License by Massachusetts Institute of Technology used in open-source software.
- WAQI: [The World Air Quality Index project](https://waqi.info/)
- City feed: represents the data feed from a supported city, includes one or more stations.


### Abstract
This project aims to use public data of air quality stations located in Mexico, and use this data to send notifications to a given user in a near-realtime fashion. The system will be Cloud based and notifications may be published to the public while providing corresponding attribution(s) to the data source(s).

### Goal/Objectives

To freely provide near-realtime notifications regarding air quality in Mexico. This will allow users to get notified if air quality changes allowing them to knowingly take actions to safeguard their health, for instance _deciding not to go out if airquality is not good, or doing outdoors activities when air quality is good_. Provided AQI will use the AQI US-EPA 2016 standard.

Additionally, this project targets the open-source software development community, to share the code of this project, as long as guidance/practices/methodologies used in its development.

#### Stakeholders
- Project owner: [@Jorge Villalobos](https://github.com/jorgevgut) 
- Users: anyone interested in using or actively using this system with the intention of receiving air quality notifications in a supported area(Mexico).
- Open-source community: anyone insterested in using this software for learning purposes or those allowed by MIT License.

### Assumptions
- Each "feed" or "city feed" represents all the stations within a Mexican city.
- Mexico city is an exception and counts as 16 "feeds" due to it's town hall("delegaciones") system.
- Adding support to a new city(becoming a "supported city feed") is treated as separate from this design, assume this is done manually. 

### Supported use-cases
- System is able to access AQI data from WAQI's programmatic API.
- Users can be notified when any station located in a determined city reaches 51 points or more in the [AQI scale](https://aqicn.org/scale/)
- Users are notified via twitter(users should follow a determined Twitter account to access messages)
- Notified users can access a text message containing the AQI, Air Pollution Level(Good, Moderate, Unhealthy for sensitive groups, Unhealthy and Very Unhealthy) according to the [AQI scale](https://aqicn.org/scale/)
- System is able to publish text messages as tweets on a determined twitter account with AQI 
- Text messages delivered by the System must include attribution to WAQI and any other data source(such as, but not limited to organizations, institutions, public APIs, person/people, etc).
- System design should to support **email** notifications in the long term.

### Out of scope
- Any form of user data collection: no data will be collected at this stage. However if a thirdparty uses the source code of this project under the terms of the MIT License, they might be able to do so.
- Notifications messages specific to an individual "station" within a city.
- Notifications on areas that are not located in Mexico.
- Search/Lookup functionality
- Automation of setup for adding support of cities.

### Proposed Architecture
![airQuality-mx-design](https://shared-jogeavi.s3-us-west-2.amazonaws.com/public-read/AirQuality-MX.png)

### End-to-End flow of notifications sequence diagram
![airQuality-mx-sequence-diagram](https://shared-jogeavi.s3-us-west-2.amazonaws.com/public-read/AirQuality+notification+flow.svg)
### Monthly Cost (30 day)
_Costs exclude email/sms publishing_
- Up to **$20.66** (Mexico city, Guadalajara, Monterrey)
- Up to **$58.63** for 100 cities (Mexico city is special case, counts as 16 cities on its own)

#### Details: how cost was calculated

Main cities to support are Mexico City, Guadalajara and Monterrey, as Mexico city is separated in 16 town halls, we shall consider initial estimation of 18 city feeds. And also calculate cost in the long term to support up to 100 city feeds in Mexico.

Initial monthly cost (Considering up to 18 city feeds): 19.90 + 0.57(CloudWatch) + 0.19(Sqs) = **$20.66 USD**

Long Term monthly cost (up to 100 city feeds): 55.00 + 2.60(CloudWatch) + 1.03 (Sqs)= **58.63**

Estiamted cost goes as follows (per supported city feed):
- Cloudwatch events: $1.00US per 1 Million
- - Estimated calls per month: 8640 (every 5 mins for 30 days)
- - cloudwatch cost per feed per month: $0.02592 USD
- SNS topic messages: No charge for deliveries to Lambdas or SQS on proposed design
- - _If opt for SNS email/email-JSON delivery, cost is $2.00 per 100,000__
- - _SMS messages maximum price for both USA and Mexico networks is 0.027$USD per message_
- SQS standard queue: $0.0000004 per request
- - **Max Monthly cost per feed**: $0.010368‬ USD
- Lambda functions: combined cost based on number of requests (assuming 128MB memory and execution lasting 10 seconds)
- - Waqi Get City Feed (avg **8640  requests** per 30 day executions per **City feed**)
- - Feed Processor (avg **8640 requests** per 30 day executions per **City feed**) 
- - Publisher Lambda:(avg **8640 requests** per 30 day execution per **City feed**)
- - **total cost detailed**: given (1M requests / (3*8640) requests) -> 1Million is 38.59x monthly requests per feed. Hence 21.03 / 38.59 would be the approximate cost of monthly usage. per feed.
-- **total cost**: ~$0.55USD x NumberCityFeeds Monthly(30 day).
-- ** 30 day number of requests per City Feed **: 25920

#### Lambda detailed pricing reference
Memory:  $0.0000002083 - 128MB memory on 100ms -> **0.00002083 per 10 seconds/128MB**
Request: $0.20 per 1M requests 

Combined: assuming each lambda request lasted 10 seconds and used 128mb of memory during this execution.
Duration cost per 1 Million requests: 0.00002083 * 1000000 = $20.83
Estimated combined cost of 1 Million requests: 20.83 + 0.20 = **$21.03 USD**
