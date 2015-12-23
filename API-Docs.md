#### GET /api/activities


```json
{
  "date": "23/12/2015"
}
```

Response: 200
```json
{
  "activities": [
    {
      "id": 1,
      "percentage_outside": 70.0,
      "inside": 6,
      "outside": 14
    }
  ]
}
```
#### POST /api/activities


```json
{
  "activities": [
    {
      "lat": "0.5591809484172359",
      "lng": "36.705929738719334",
      "location": "outside"
    }
  ]
}
```

Response: 200
```json
{
  "activities": [
    "success!"
  ]
}
```
#### GET /api/air_quality_observations


```json
{
  "lat": "41.5",
  "lng": "48.5"
}
```

Response: 200
```json
{
  "air_quality_observations": [
    {
      "id": 11,
      "aqi": 73,
      "category": "Moderate",
      "date_observed": "2015-12-23T16:06:34.465Z",
      "hour_observed": 5,
      "lat": 40.5,
      "local_time_zone": "Asia/Jerusalem",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "DE",
      "created_at": "2015-12-23T16:11:24.676Z",
      "updated_at": "2015-12-23T16:11:24.676Z",
      "zip_code": null
    },
    {
      "id": 12,
      "aqi": 10,
      "category": "Good",
      "date_observed": "2015-12-23T16:10:25.946Z",
      "hour_observed": 4,
      "lat": 40.5,
      "local_time_zone": "Asia/Tokyo",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "AZ",
      "created_at": "2015-12-23T16:11:24.679Z",
      "updated_at": "2015-12-23T16:11:24.679Z",
      "zip_code": null
    },
    {
      "id": 13,
      "aqi": 79,
      "category": "Moderate",
      "date_observed": "2015-12-23T16:10:59.522Z",
      "hour_observed": 5,
      "lat": 40.5,
      "local_time_zone": "Asia/Baghdad",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "OK",
      "created_at": "2015-12-23T16:11:24.681Z",
      "updated_at": "2015-12-23T16:11:24.681Z",
      "zip_code": null
    },
    {
      "id": 14,
      "aqi": 59,
      "category": "Moderate",
      "date_observed": "2015-12-23T16:09:41.351Z",
      "hour_observed": 24,
      "lat": 40.5,
      "local_time_zone": "Pacific/Auckland",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "NV",
      "created_at": "2015-12-23T16:11:24.683Z",
      "updated_at": "2015-12-23T16:11:24.683Z",
      "zip_code": null
    },
    {
      "id": 15,
      "aqi": 77,
      "category": "Moderate",
      "date_observed": "2015-12-23T16:07:17.840Z",
      "hour_observed": 7,
      "lat": 40.5,
      "local_time_zone": "Asia/Tehran",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "SC",
      "created_at": "2015-12-23T16:11:24.686Z",
      "updated_at": "2015-12-23T16:11:24.686Z",
      "zip_code": null
    }
  ]
}
```
