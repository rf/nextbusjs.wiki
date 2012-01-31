# nextbusjs

# Introduction

nextbusjs is a reasonable interface to the NextBus API written in Javascript.  It works around a number of known issues with the service, allowing queries on routes and stops without the need for stopIds.  It can gather the route and stop information and cache it, then perform queries based on this cached data.  The cache can be ferried about, perhaps from a server to a client, in order to reduce loading time on the client interface.

# Features

## Route & Stop Predictions

Route and stop queries are run with the `routePredict` and `stopPredict` functions.  They look like this:

```javascript
function routePredict(route, direction, callback, units)
function stopPredict(stop, direction, callback, units)
```

These functions return an array of objects.  Each object in the array is a single route or a single stop.  It will have a `title` property and a `predictions` property.  The `predictions` property will be an array of numbers or an array of objects if `both` is specified for the units.

Routes can be queried by tag and stops can be queried by title.  Often times, a single stop is in the NextBus system as a couple of tags.  nextbusjs attempts to remedy this situation by allowing queries based on the full title of the stop instead of the tag.  If a full title is used, all of the tags with that title will be used in the query.  (For those with an understanding of the NextBus public API, stopIDs are not used at all, as the author has found them to be highly unreliable.)

In summary: route predictions can be queried by tag; stop predictions can be queried by tag or by full title. 

The data can be returned in minutes, seconds, or both, if desired:

```javascript
nextbus.routePredict('a', null, callback, 'both');
// return looks like:
[
  {
    "title": "Scott Hall",
    "predictions": [
      {
        "minutes": "0", 
        "seconds": "47" 
      },   
      {
        "minutes": "4", 
        "seconds": "287"
      },   
      {
        "minutes": "12",
        "seconds": "767"
      },   
      {
        "minutes": "20",
        "seconds": "1247"
      },   
      {
        "minutes": "28",
        "seconds": "1727"
      }
    ]  
  },
  {
    "title": "Student Activities Center",
    "predictions": [
      {
        "minutes": "3", 
        "seconds": "206"
      },   
      {
        "minutes": "4", 
        "seconds": "298"
      },   
      {
        "minutes": "8", 
        "seconds": "538"
      },   
      {
        "minutes": "16",
        "seconds": "1018"
      },   
      {
        "minutes": "24",
        "seconds": "1498"
      }
    ]  
  },
...
```

So, if 'both' is passed as the units (fourth parameter), each prediction in the `predictions` array will be an object with a property `minutes` and a property `seconds`.  Otherwise, each prediction in the `predictions` array will be a number.  If there are no predictions for a particular stop or route in a query, the `predictions` property will be null.

## Guessing active routes & stops

The guessActive function will attempt to guess which routes and stops are active.  The algorithm works like this:

1. Choose 4 random stops on each route.
2. Find the last 2 stops on each route.
3. Run all of the above stops for predictions.
4. If predictions are returned for any stop on a particular route, assume that route is running.
5. Assume that every stop on every running route is running.
6. Return the lists of assumed running stops.

This can be used to compile a list of _probably_ running stops and routes.  If you're displaying a user a list of stops and routes, you can use this to guess which are active.  The algorithm may be wrong, though it is unlikely; so, be sure to allow the user to toggle the display of assumed-inactive routes.