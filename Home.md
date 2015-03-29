# NDY
* <b>Version 0.01</b>

## Structure
### Front-end
* Nodongyo.js
* Player.js
```
status = {
    ERROR: -1
    INIT: 0
    PLAYING: 1
    STOP: 2
}
statusCode = 0

/* ACTIONS */
function play() {}
function stop() {}
function pause() {}
function resume() {}
function playNext() {}
function playPrev() {}

/* EVENTS */
function onAddSong() {}
```
* PlayList.js
* FeedList.js

* Ndy.js
* Player.js
* PlayList.js
* PlayListControl.js
* PlayerControl.js

```
ndy.ready() >> ndy.init() >> modules.ready() // widgets.ready()
ndy.playList.ready() >> get playlist from localDB
ndy.playListWidget.ready()
ndy.player.ready() >> check YouTube is Ready, set firstSong from playlist()
ndy.playerWidget.ready()
ndy.playFeed.ready() >> connect Socket.io >> socket 서버 다운되면 멈출 수 있음 (just proceed)
ndy.playFeedWidget.ready()

ndy.ready >>>
$(document).ready() {
  ndy.widgets.ready()
/*  
  ndy.playListWidget.ready()
  ndy.playerWidget.ready()
  ndy.playFeedWidget.ready()
*/
}
```