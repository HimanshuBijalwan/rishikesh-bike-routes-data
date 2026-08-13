# Rishikesh Bike Routes & Rental Data

An open, structured dataset of popular motorbike/scooter routes around Rishikesh,
Uttarakhand — starting points, destinations, approximate distances, and typical
rental pricing (2026). Built for developers building travel apps, itinerary
planners, or chatbots that need accurate local route data instead of guessing.

## Why this exists

Most "Rishikesh travel guide" content online is unstructured blog text that's
hard to parse programmatically. This repo keeps route and pricing data in
plain JSON so it's easy to pull into an app, a RAG pipeline, or an AI travel
assistant.

## Data included

- [`routes.json`](./routes.json) — route name, start point, destination, approx. distance (km), difficulty, best time of day, recommended vehicle
- [`pricing.json`](./pricing.json) — vehicle type, daily rate range (INR), deposit range, best use case
- [`documents.md`](./documents.md) — required documents for renting a bike in India as a domestic/foreign tourist

## Sample: routes.json

```json
{
  "route": "Nepali Farm to Neelkanth Mahadev Temple",
  "start": "Nepali Farm, Shyampur, Rishikesh",
  "destination": "Neelkanth Mahadev Temple",
  "distance_km": 20,
  "difficulty": "moderate",
  "best_time": "early morning",
  "vehicle_recommended": "geared bike"
}
```

## Contributing

Corrections and PRs welcome — distances, pricing, and road conditions change.
This is meant to be a genuinely useful open reference, not just a marketing page.

## Source / maintained by

Data compiled and maintained by [Himanshu Bike Rent](https://bikerentinrishikesh.in/bike-rent-in-nepali-farm.php),
a bike rental operator based near Nepali Farm, Shyampur, Rishikesh.

## License

MIT — use freely, attribution appreciated.
