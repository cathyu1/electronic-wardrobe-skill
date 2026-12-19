# Travel Packing Area

A separate travel area plans what to pack from the user's own wardrobe.
It has its own entry in the bottom navigation menu, alongside Today,
Wardrobe, Try-On, History, and Profile.

## Inputs

- Trip length in days, with one or more destinations, each with its own
  dates.
- A hard limit on the total number of items to bring, counting clothes,
  shoes, bags, and jewelry/accessories together.
- An occasion for each day (sightseeing, church, formal, sport, and so
  on).
- Laundry is assumed available during the trip, so items can be washed
  and worn again on a later day.

## Weather

- Consider each destination's weather for its dates. When the trip is
  far ahead and no forecast exists, estimate from historical data for
  that place and time of year: typical temperature range and how likely
  rain is, and dress for that estimate. Label it as a historical
  estimate, not a forecast, and let the user refresh it with a real
  forecast closer to departure.

## Planning rules

- Choose a small, high-reuse set of items from the wardrobe: the same
  item is deliberately recombined across different days (one pair of
  trousers with several tops, one outer layer for the whole trip, one
  pair of shoes throughout) so the total stays within the item limit.
- Produce a day-by-day outfit plan matching each day's destination,
  estimated weather, and occasion, including shoes, bag, and
  jewelry/accessory recommendations.
- Show how many times each packed item is used, and a packing checklist
  the user can tick off while packing.
- Let the user swap an item or replan; swapping updates the affected
  days and keeps the total within the limit.
- Each day's outfit can generate standing and sitting model-image
  previews like regular outfits.
- After the trip, record the days' outfits into wear history.
- Save trip plans so they can be reopened before departure. Trip plans
  do not affect daily outfit recommendations.
