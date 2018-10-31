# DB Design, Locations and API
#### Date: 31.10.2018, Location: Keepers Office
## Present
* David Recanati
* Doron Yaakobi - Keepers VP
* David Hakakyan - Keepers NLP Expert
* Philip ??? - Keepers Server Side Expert

## Subject to discuss
1. Locations - How to get the locations from the users and how to manage all the data in the DB.
2. Subject NLP - Basic dictionary approach, and how to deal with multi subjects message.
3. Project time line.

## Decisions
1. We will use the exciting system. Right now the keepers app save the child location evrey 15 minutes, so in the future when a new message will arrive the system will match the message time stemp to the last location of the child and will save this location to the DB. In this approach we will not change anything in the client side and all the loctions collection will happend in the server side.
2. for now we will use a basic dictionary approach for categories the input messages. The keepers team will create a new subjects dictionary and will insert it after the currnet NPL dictionary. For multi subject messages the message will categories to each of the subject in it, for example if in one message the child wrote on drugs and crime there will be two new entris one for drugs and one for crime.
3. We decided on the following deadlines: <br/>
Subject NLP - 1.12.18 <br/>
Locations - 1.1.19 <br/>
Keepers REST API - 15.1.19 <br/>
