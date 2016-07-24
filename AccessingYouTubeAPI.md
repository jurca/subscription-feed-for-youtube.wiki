# YouTube Data API Access

Getting started: https://developers.google.com/api-client-library/javascript/start/start-js

Samples: https://developers.google.com/api-client-library/javascript/samples/samples

OAuth2 tokens, refresh tokens and token expiration: https://developers.google.com/accounts/docs/OAuth2

Getting and using a refresh token: https://developers.google.com/accounts/docs/OAuth2WebServer#offline

General client API (OAuth2 token manipulation): https://developers.google.com/api-client-library/javascript/reference/referencedocs

API quota info: https://console.developers.google.com/apis/api/youtube/quotas?project=arcane-transit-584

## Example video sources

Playlist: https://www.youtube.com/playlist?list=PLooJOgo-8bToEW-PRePfc0q2P8RqbTpev

User: https://www.youtube.com/user/DarkMatter2525

Channel: https://www.youtube.com/channel/UCC552Sd-3nyi_tk2BudLUzA

##  Getting Account Info

**Requires OAuth2 authorization:**

To get account ID, name and watch history playlist ID:

http://developers.google.com/apis-explorer/#p/youtube/v3/youtube.channels.list?part=id%252Csnippet%252CcontentDetails&mine=true&fields=items(id%252Csnippet%252Ftitle%252CcontentDetails%252FrelatedPlaylists%252FwatchHistory)&_h=4&

## Getting List of Subscriptions

http://developers.google.com/apis-explorer/#p/youtube/v3/youtube.subscriptions.list?part=snippet%252CcontentDetails&channelId=UC6bWFkixiTGdUHiveqcDohA&maxResults=50&fields=pageInfo%252CnextPageToken%252Citems(snippet(title%252CresourceId%252Cthumbnails)%252CcontentDetails%252FtotalItemCount)&_h=26&

## Getting "Uploads" Playlist ID

http://developers.google.com/apis-explorer/#p/youtube/v3/youtube.channels.list?part=contentDetails&id=channel%20ID%20goes%20here&fields=items%252FcontentDetails%252FrelatedPlaylists%252Fuploads&_h=9&

## Getting videos from a playlist:

http://developers.google.com/apis-explorer/#p/youtube/v3/youtube.playlistItems.list?part=snippet%252CcontentDetails&maxResults=50&playlistId=playlist%20ID%20goes%20here&fields=pageInfo%252CnextPageToken%252Citems%252Fsnippet(publishedAt%252Ctitle%252Cdescription%252Cthumbnails%252CresourceId%252FvideoId)&_h=7&

Note: accessing the "watch history" playlist requires OAuth2 authorization

## Getting video duration and view count

http://developers.google.com/apis-explorer/#p/youtube/v3/youtube.videos.list?part=contentDetails%252Cstatistics&id=ZV1C0sLI3XI&fields=items(contentDetails%252Fduration%252Cstatistics%252FviewCount)&_h=3&

Duration of the longest known video: `"P1DT36M50S"`

## Getting name and item count of a playlist

http://developers.google.com/apis-explorer/#p/youtube/v3/youtube.playlists.list?part=snippet%252CcontentDetails&id=UUuNJh-8I-_4Z7thIXYRqn6g&_h=1&
