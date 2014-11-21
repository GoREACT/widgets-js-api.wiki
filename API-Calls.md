    GET /v1/get-media/:id/myfile.mp4

Redirects to a playable media file. Endpoint expects: `api_key` and `signature` in order to resolve. Optionally, you can add `expires` to secure the request against replay attacks.


    GET /v1/get-thumbnail/:id/myfile.jpg

Redirects to a displayable image file. This file may be in `jpg` or `png` format. Endpoint expects: `api_key` and `signature` in order to resolve. Optionally, you can add `expires` to secure the request against replay attacks.


## Reports
    POST /v1/report

Retrieves data set based on the requested POST parameters.

#### Available URL Parameters

* api_key - Required
* signature - Required
* expires - Optional

#### Available POST Parameters

* report - String. Required. Available reports: `getUserVideoViews`, `getUserFeedbackGiven`, `getUserFeedbackRec`, `getUserVideoCount`
* users - Array. Required (unless using `groups` for the `getUserFeedbackGiven` report)
* groups - Array. Optional. **Only available to the `getUserFeedbackGiven` report**
* goreact_id - String. Optional. **Only available to the `getSessionFeedback` report**

#### Available Reports and Examples

URL Example: 
```
/v1/report?api_key=abc123&signature=QvuwabcFh0%2BBDL7aWO123hkD9OA=
```

##### Report: getUserVideoCount

POST Example: 
```
{
    "report": "getUserVideoCount",
    "users": [
        abc123,
        def456
    ]
}
```

Return Example:
```
[
  {
    "user_id": "abc123",
    "data": {
        "total": "20",
        "user_created": "19",
        "external": "1"
    }
  }
]
```

```
{
    "report": "getUserFeedbackGiven",
    "groups": [
        abc123,
        def456
    ]
}
```

```
{
    "report": "getSessionFeedback",
    "goreact_id": "adb123"
}
```

#### Example Return Data

```
[
  {
    "user_id": "abc123",
    "data": [
      {
        "total": "20",
        "user_created": "19",
        "external": "1"
      }
    ]
  },
  {
    "user_id": "def456",
    "data": [
      {
        "total": "16",
        "user_created": "16",
        "external": "0"
      }
    ]
  }
]
```

<< Insert Adding Media Doc here >>