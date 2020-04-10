## AirQualityMx high level system design
===
### Concepts/Acronyms
- AQI: Air Quality Index
- AWS: Amazon Web Services
- US EPA: United States Environmental Protection Agency
- MIT License: Permissive License by Massachusetts Institute of Technology used in open-source software.
- WAQI: [The World Air Quality Index project](https://waqi.info/)
===
### Abstract
This project aims to use public data of air quality stations located in Mexico, and use this data to send notifications to a given user in a near-realtime fashion. The system will be Cloud based and notifications may be published to the public while providing corresponding attribution(s) to the data source(s).

### Goal/Objectives

To freely provide near-realtime notifications regarding air quality in Mexico. This will allow users to get notified if air quality changes allowing them to knowingly take actions to safeguard their health, for instance _deciding not to go out if airquality is not good, or doing outdoors activities when air quality is good_. Provided AQI will use the AQI US-EPA 2016 standard.

Additionally, this project targets the open-source software development community, to share the code of this project, as long as guidance/practices/methodologies used in its development.

#### Stakeholders
- Project owner: [@Jorge Villalobos](https://github.com/jorgevgut) 
- Users: anyone interested in using or actively using this system with the intention of receiving air quality notifications in a supported area(Mexico).
- Open-source community: anyone insterested in using this software for learning purposes or those allowed by MIT License.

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

### Proposed Architecture
![AirQuality high level design](https://drive.google.com/file/d/1liwriiaWPon6-SPuzpTqVH4fJyxkmu_7/view?usp=sharing)
### End-to-End flow of notifications sequence diagram

### Cost
