Welcome to the twinjack-hybrid wiki!

#Architecture
## Timestamp
The mac app passes position like this. 0 is the absolute beginning. In seconds. 
`window.startSong({track:"Golden Green", artist:"Agnes Obel", album:"Golden Green", position:231})`

The above example should replace the need for a `resumeSong` call. 

## What happens when the DJ presses Pause?
The mac app now calls `window.pauseSong()`. The Twinjack player also pauses. For Youtube videos, this literally means the video pauses. 

## What happens when the DJ stops playing?
Within the first 3 minutes: Nothing. The Twinjack player just lets the current track run out. 
After 3 minutes: "This DJ is currently not playing"

## What happens if the DJ loses connection? 
See Pausing

## What happens when a user joins mid-song?
To find out where to position a newly arrived user in the current song, the web app uses a combination of `track.position` (given from the mac app) and the timestamp of when the track was started. 

Example
* Song was started at 10:01am
* Current time is 10:02am
* offset = 1 minute = 60 secs
* Start position was 60 secs
* Current position is 120 secs
