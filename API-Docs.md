#### GET /api/activities


```json
{
  "date": "24/12/2015",
  "zip_code": "27701"
}
```

Response: 200
```json
{
  "activities": [
    {
      "id": 1,
      "percentage_outside": 50,
      "inside": 1,
      "outside": 1
    }
  ]
}
```
#### POST /api/activities


```json
{
  "activities": [
    {
      "lat": "-44.3643153240284",
      "lng": "33.29152939726896",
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
      "aqi": 100,
      "category": "Moderate",
      "date_observed": "2015-12-24T16:12:51.611-05:00",
      "hour_observed": 13,
      "lat": 40.5,
      "local_time_zone": "Asia/Jakarta",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "MI",
      "created_at": "2015-12-24T16:13:14.329-05:00",
      "updated_at": "2015-12-24T16:13:14.329-05:00",
      "zip_code": null
    },
    {
      "id": 12,
      "aqi": 62,
      "category": "Moderate",
      "date_observed": "2015-12-24T16:12:22.959-05:00",
      "hour_observed": 18,
      "lat": 40.5,
      "local_time_zone": "Asia/Colombo",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "IA",
      "created_at": "2015-12-24T16:13:14.331-05:00",
      "updated_at": "2015-12-24T16:13:14.331-05:00",
      "zip_code": null
    },
    {
      "id": 13,
      "aqi": 61,
      "category": "Moderate",
      "date_observed": "2015-12-24T16:11:30.354-05:00",
      "hour_observed": 6,
      "lat": 40.5,
      "local_time_zone": "America/Tijuana",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "WY",
      "created_at": "2015-12-24T16:13:14.336-05:00",
      "updated_at": "2015-12-24T16:13:14.336-05:00",
      "zip_code": null
    },
    {
      "id": 14,
      "aqi": 45,
      "category": "Good",
      "date_observed": "2015-12-24T16:08:50.276-05:00",
      "hour_observed": 11,
      "lat": 40.5,
      "local_time_zone": "Europe/Paris",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "OR",
      "created_at": "2015-12-24T16:13:14.339-05:00",
      "updated_at": "2015-12-24T16:13:14.339-05:00",
      "zip_code": null
    },
    {
      "id": 15,
      "aqi": 131,
      "category": "Unhealthy for Sensitive Groups",
      "date_observed": "2015-12-24T16:13:13.308-05:00",
      "hour_observed": 4,
      "lat": 40.5,
      "local_time_zone": "Asia/Kuwait",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "NC",
      "created_at": "2015-12-24T16:13:14.342-05:00",
      "updated_at": "2015-12-24T16:13:14.342-05:00",
      "zip_code": null
    }
  ]
}
```
