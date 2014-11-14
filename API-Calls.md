    GET /v1/get-media/:id/myfile.mp4

Redirects to a playable media file. Endpoint expects: `api_key` and `signature` in order to resolve. Optionally, you can add `expires` to secure the request against replay attacks.


    GET /v1/get-thumbnail/:id/myfile.jpg

Redirects to a displayable image file. This file may be in `jpg` or `png` format. Endpoint expects: `api_key` and `signature` in order to resolve. Optionally, you can add `expires` to secure the request against replay attacks.


## Reports
    POST /v1/report

Retrieves data set based the requested report and user IDs.

#### Required URL Parameters

* api_key
* signature

#### Optional URL Parameters

* expires

#### Available POST Parameters

* report - String. Available reports: `getUserVideoViews`, `getUserFeedbackGiven`, `getUserFeedbackRec`, `getUserVideoCount`
* users - Array of user IDs
* groups - Array of group IDs. **Only available to the `getUserFeedbackGiven` report**

#### Examples

URL: 
```
/v1/report?api_key=abc123&signature=QvuwabcFh0%2BBDL7aWO123hkD9OA=
```

POST JSON Data: 
```
{
    "report": "getUserVideoCount",
    "users": [
        abc123,
        def456
    ]
}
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

<< Insert Adding Media Doc here >>