#### GET /api/activities


```json
{
  "date": "23/12/2015",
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
      "lat": "78.59590470120625",
      "lng": "-37.91254262593742",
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
      "aqi": 127,
      "category": "Unhealthy for Sensitive Groups",
      "date_observed": "2015-12-23T21:07:34.417Z",
      "hour_observed": 18,
      "lat": 40.5,
      "local_time_zone": "America/Regina",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "NE",
      "created_at": "2015-12-23T21:11:02.420Z",
      "updated_at": "2015-12-23T21:11:02.420Z",
      "zip_code": null
    },
    {
      "id": 12,
      "aqi": 82,
      "category": "Moderate",
      "date_observed": "2015-12-23T21:06:09.601Z",
      "hour_observed": 10,
      "lat": 40.5,
      "local_time_zone": "Europe/Copenhagen",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "ME",
      "created_at": "2015-12-23T21:11:02.425Z",
      "updated_at": "2015-12-23T21:11:02.425Z",
      "zip_code": null
    },
    {
      "id": 13,
      "aqi": 15,
      "category": "Good",
      "date_observed": "2015-12-23T21:07:10.320Z",
      "hour_observed": 2,
      "lat": 40.5,
      "local_time_zone": "Europe/Warsaw",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "SD",
      "created_at": "2015-12-23T21:11:02.428Z",
      "updated_at": "2015-12-23T21:11:02.428Z",
      "zip_code": null
    },
    {
      "id": 14,
      "aqi": 37,
      "category": "Good",
      "date_observed": "2015-12-23T21:10:51.025Z",
      "hour_observed": 25,
      "lat": 40.5,
      "local_time_zone": "Asia/Kolkata",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "AL",
      "created_at": "2015-12-23T21:11:02.430Z",
      "updated_at": "2015-12-23T21:11:02.430Z",
      "zip_code": null
    },
    {
      "id": 15,
      "aqi": 136,
      "category": "Unhealthy for Sensitive Groups",
      "date_observed": "2015-12-23T21:10:50.093Z",
      "hour_observed": 8,
      "lat": 40.5,
      "local_time_zone": "Pacific/Midway",
      "lng": 47.5,
      "parameter_name": "03",
      "reporting_area": "R'lyeh",
      "state_code": "TX",
      "created_at": "2015-12-23T21:11:02.433Z",
      "updated_at": "2015-12-23T21:11:02.433Z",
      "zip_code": null
    }
  ]
}
```
