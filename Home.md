#Architecture
## Timestamp
The mac app passes position like this. `0` is the absolute beginning. The number represents the position in seconds.
 
```swift
window.startSong({track:"Golden Green", artist:"Agnes Obel", album:"Golden Green", position:231})
```

The above example should replace the need for a `resumeSong` call. 

## DJ presses Pause, a track runs out, Spotify closes, or the connection is lost
The mac app now calls `window.pauseSong()`. The Twinjack player also pauses. For Youtube videos, this literally means the video pauses. 
After three minutes: "This DJ is currently not playing"

Background: The 3 minutes buffer time is there to give the DJ some slack time to find a new track. 

## DJ loses connection
See Pausing

## User joins mid-song
To find out where to position a newly arrived user in the current song, the web app uses a combination of `track.position` (given from the mac app) and the timestamp of when the track was started. 

Example
* Song was started at 10:01am
* Current time is 10:02am
* offset = 1 minute = 60 secs
* Start position was 60 secs
* Current position is 120 secs
