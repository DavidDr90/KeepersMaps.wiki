# API Welcome Party!
#### Date: 04.02.2019, Location: Keepers Office
## Present
* David Recanati
* Philip – Keepers Server-Side Expert

## Subject to discuss
1. Current progress on the location's issues and subject NLP.
2. API introduction and discussion.
3. Estimate development time for new requests.

## Decisions
1. On the new NLP process – for now there is no progress in this area, the dictionary is ready, but the Keepers team need to assigned a team member for at least four days to connect between words and topics.
in the locations area – for now the new API return only the child main location, meaning the first place that the app was install in. All the messages the child send or receive will be under this location. We discuss on why this approach does not meet the system use cases and why the user cannot use this system in the meaner which the Keepers team initially though.
2. The Keepers team introduce the new API system they created. For now, the system support one query. The API user can enter a location (lat and lng) and radius and retrieve all the messages in this radius. As we discuss this query is not good enough, we suggest replacing this query with the one that get date range and some other parameters like severity and subject and retrieve all the messages that suitable to thous parameters.
3. After all the dissection we ask Philip to estimate who long it going to take to make the requested changes.
Changing the locations logic – one week of work.
Changing the query – two days of work.
Implement the subject NLP – four days of work.

## Delivery
The Keepers team send me all the necessary materials to start and working with the new API in his current shape. In the future, after the Keepers team will finish working on all the changes the implementation will be easy.
