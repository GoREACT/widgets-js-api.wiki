    GET /v1/get-media/:id/myfile.mp4

Redirects to a playable media file. Endpoint expects: `api_key` and `signature` in order to resolve. Optionally, you can add `expires` to secure the request against replay attacks.


    GET /v1/get-thumbnail/:id/myfile.jpg

Redirects to a displayable image file. This file may be in `jpg` or `png` format. Endpoint expects: `api_key` and `signature` in order to resolve. Optionally, you can add `expires` to secure the request against replay attacks.

<< Insert Reporting Doc here >>


<< Insert Adding Media Doc here >>