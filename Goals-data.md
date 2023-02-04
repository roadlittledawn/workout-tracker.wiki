# Goals schema

Two general data types. Goals that user configures and goal tracking "recipes" to specify how a user would want to visualize/analyze goal progress.

# `Goal` type

A user may target more than one goal at any given time. That's represented as an array of objects where the object is the target goal.

```json
[
  {
    "sportType": "Run",
    "displayName": "Hal Hidgen Half Marathon Training",
    "startDate": "2023-1-9",
    "endDate": "2023-4-16",
    "targetMetricName": "Total Miles Ran",
    "targetMetrickKey": "distance",
    "targetMetricNumber": null,
    "goalVariesByWeek": true,
    "goalsByWeek": [
      {"2023-1-9": 10},
      {"2023-1-16": 14}
    ]
  }
```