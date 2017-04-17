This document details the data models and storage mentalities utilized within the app. 

## Training Data 

The training data we have extracted and are using for our `IR` and `ML` system is in the following format: 

````
{
  "category": "EVENT_CATEGORY",
  "distance": 5499.306269657295,
  "stats": {
    "attending": 13,
    "noreply": 69,
    "declined": 0,
    "maybe": 20
   },
  "description": "Event description",
  "start_time": "2017-03-15T05:00:00-0400",
  "venue": {
    "about": "Venue description",
    "name": "Venue name",
    "emails": [
      "venue.email@gmail.com"
    ],
    "profile_picture": "https://goo.gl/V3K6MY",
    "location": {
      "city": "Ithaca",
      "zip": "14850",
      "country": "United States",
      "longitude": -76.4230728,
      "state": "NY",
      "street": "123 Event Street Name",
      "latitude": 42.4723587
    },
    "cover_picture": "https://goo.gl/V3K6MY",
    "id": "232306986943399"
  },
  "profile_picture": "https://goo.gl/V3K6MY",
  "end_time": "2017-03-15T18:00:00-0400",
  "cover_picture": "https://goo.gl/V3K6MY",
  "time_from_now": -1491102246,
  "type": "public",
  "id": "123456789",
  "name": "Event name"
}
````

As we can see, we have events with unique `id`'s paired with venues with unique `id`'s.  Various other info exists within the event itself, including a description, category, and title. 

## Vectorizing Events 

We aim to unpack all text from the events we're dealing with and utilize that text to vectorize the events themselves.  This will allow us to perform `TFIDF` on event documents initially to initially generate results for venues before user feedback has been gathered.  The text fields we utilize include the `name`, `description`, and `category` of the event.  

## Storage Logistics


## Recommendations Data Model





