[HOME](https://github.com/amc-ucdenver/website/wiki)

The data will be accessed by the server from OrgSync's API using [these](https://orgsync.com/api/docs/v2/events/show) specifications.

To give a rough idea, it will look something like this:

    [
      {
        "name": "Test",
        "description": "",
        "umbrella_category": null,
        "location": "There is no location entered for this event.",
        "org_id": 225,
        "is_approved": true,
        "occurrences": [
          {
            "ends_at": "2012-02-22T18:30:00Z",
            "is_all_day": false,
            "starts_at": "2012-02-22T17:30:00Z"
          }
        ],
        "is_public": true,
        "html_description": "",
        "id": 345266,
        "rsvps": 0,
        "category": {
          "name": "Community Service",
          "id": 45
        }
      }
    ]

