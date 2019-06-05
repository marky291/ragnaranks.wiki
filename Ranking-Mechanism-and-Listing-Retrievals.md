# Overview
Our platform provides performance enhancing features that allow an increase of speed for listings presented on the front page and card profiles.

There is two mechanisms in place to ensure effective speed consistently.

## Database Retrieval
All listings and information are pulled from the database EXCEPT voting and clicking counters, points or ranks.
Listings with their relationships can be retrieved using `Listing::relations()`

## Redis Caching
All listing volatile information that is prone to rapid changes are pulled from a separate noSQL database, which in turn allows points to dynamically update with both clicks and votes incoming, points are generated and rankings are assigned. To use this data you can call `app('rankings')` which returns a `Illuminate\Support\Collection` which allows changes to the data in a fluid manner.

## Listing Collection
`withRanking()` provides an interface for logic to exist and be applied to a retrieved collection, allowing logic to apply on partitions of the model rather than whole on each update.

## Interaction Observers
Interactions on the platform are those that a user can manipulate a listing such as `vote`, `click`, `review`, we observer the `vote` and `click` interaction to allow incrementation of the `app('rankings')` `votes_count/clicks_count` values in the cache while also using MYSql as a hard interaction copy.
