GoReact will call a webhook with the following information after a recording or upload.

```js
{
    // User who recorded / uploaded media
    user_id: "5432b03462ccc7ea7bcc2c41",
    // Context where media was recorded / uploaded
    context_id: "5432b0923ea55a487d96b076",
    // Collaboration session id
    goreact_id: "1232b03462ccc7ea7bcc2431",
    // Media url
    media_url: "http://media.goreact.com/7632b03462ccc7ea7bcc2c41.mp4",
    // Media thumbnail
    media_thumbnail_url: "http://media.goreact.com/7632b03462ccc7ea7bcc2c41.jpg",
    // Media file size (in bytes)
    media_size: 12312320,
    // Media duration (in ms)
    media_duration: 1231231,
    // Media title
    media_title: "My media",
}
```