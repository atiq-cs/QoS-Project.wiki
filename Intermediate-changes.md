`Controllers\WLServiceController.cs` has two revisions.

First version,
```csharp
public class WLServiceController : Controller
{
    // GET: WLService
    /*public ActionResult Index()
    {
        return View();
    }*/
    public ActionResult Index(string video_id)
    {
        if (String.IsNullOrEmpty(video_id))
            video_id = "M7lc1UVf-VE";
        ViewBag.vid = video_id;
        return View();
    }
}
```

second,

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SAOSMain_2015_11.Controllers
{
    public class WLServiceController : Controller
    {
        // GET: WLService
        public ActionResult Index()
        {
            return View();
        }

        public ActionResult Html5()
        {
            return View();
        }

        public ActionResult Flash()
        {
            return View();
        }
    }
}
```


An intermediate change between 2a10ccf27 and latest for `Scripts\yt_qos\main.js`,

```js
/*
 * Youtube QoS
 *
 */

// 2. This code loads the IFrame Player API code asynchronously.
var tag = document.createElement('script');
var start_frozen_time, end_frozen_time;
var start_play_time, end_play_time;
var total_frozen_time = 0, total_play_time = 0;
var info_tag = document.getElementById('yt_event_info');
var frozen_tag = document.getElementById('yt_frozen_info');
var play_tag = document.getElementById('yt_play_info');

tag.src = "https://www.youtube.com/iframe_api";
var firstScriptTag = document.getElementsByTagName('script')[0];
firstScriptTag.parentNode.insertBefore(tag, firstScriptTag);

// 3. This function creates an <iframe> (and YouTube player)
//    after the API code downloads.
var player;
function onYouTubeIframeAPIReady() {
    player = new YT.Player('player', {
        height: '390',
        width: '640',
        videoId: play_tag.innerHTML,
        events: {
            'onReady': onPlayerReady,
            'onStateChange': onPlayerStateChange,
            'onError': onPlayerError
        }
    });
}
// These two functions won't be required if use Data function only
// For todays date;
Date.prototype.today = function () {
    return ((this.getDate() < 10) ? "0" : "") + this.getDate() + "/" + (((this.getMonth() + 1) < 10) ? "0" : "") + (this.getMonth() + 1) + "/" + this.getFullYear();
}

// For the time now
Date.prototype.timeNow = function () {
    return ((this.getHours() < 10) ? "0" : "") + this.getHours() + ":" + ((this.getMinutes() < 10) ? "0" : "") + this.getMinutes() + ":" + ((this.getSeconds() < 10) ? "0" : "") + this.getSeconds();
}

// 4. The API will call this function when the video player is ready.
function onPlayerReady(event) {
    info_tag.innerHTML = "player is ready";
    play_tag.innerHTML = "Play Info";
    // print date and time
    start_frozen_time = +new Date();
    // event.target.playVideo();
    playVideo();
}

// 5. The API calls this function when the player's state changes.
//    The function indicates that when playing a video (state=1),
//    the player should play for six seconds and then stop.
var done = false;
var is_new_play = true;
var last_state = null;

function onPlayerStateChange(event) {
    // catching all events: https://developers.google.com/youtube/iframe_api_reference#Events
    switch (event.data) {
        case YT.PlayerState.PLAYING:
            info_tag.innerHTML = 'event: playing video';
            // get elapsed time since first buffering event
            if (last_state == null || last_state === YT.PlayerState.BUFFERING) {
                // this is a freezing duration
                end_frozen_time = +new Date();
                var diff = end_frozen_time - start_frozen_time;
                total_frozen_time += diff;
                var str = "Video Frozen Time: " + diff + "ms / " + total_frozen_time + " ms";
                frozen_tag.innerHTML = str;
            }
            if (is_new_play) {
                start_play_time = +new Date();
                is_new_play = false;
            }
            /* only first time do set timeout event to stopVideo */
            if (!done) {
                setTimeout(stopVideo, 60000);
                done = true;
            }
            break;
        case YT.PlayerState.PAUSED:
            info_tag.innerHTML = 'event: paused video';
            /* take total play time */
            if (!is_new_play) {
                end_play_time = +new Date();
                var diff = end_play_time - start_play_time;
                total_play_time += diff;
                var str = "Video Play Time: " + diff + "ms / " + total_play_time + " ms";
                play_tag.innerHTML = str;
                is_new_play = true;
            }
            break;
        case YT.PlayerState.BUFFERING:
            if (last_state !== null && last_state !== YT.PlayerState.BUFFERING) {
                start_frozen_time = +new Date();
            }
            /* take total play time */
            if (!is_new_play) {
                end_play_time = +new Date();
                var diff = end_play_time - start_play_time;
                total_play_time += diff;
                var str = "Video Play Time: " + diff + "ms / " + total_play_time + " ms";
                play_tag.innerHTML = str;
                is_new_play = true;
            }
            info_tag.innerHTML = 'event: buffering video';
            break;
        case YT.PlayerState.CUED:
            info_tag.innerHTML = 'event: cued video';
            break;
        case YT.PlayerState.ENDED:
            info_tag.innerHTML = 'event: streaming finished';
            /* take total play time */
            if (!is_new_play) {
                end_play_time = +new Date();
                var diff = end_play_time - start_play_time;
                total_play_time += diff;
                var str = "Video Play Time: " + diff + "ms / " + total_play_time + " ms";
                play_tag.innerHTML = str;
                is_new_play = true;
            }
            break;
        default:
            // do nothing
    }
    last_state = event.data;
}
function playVideo() {
    info_tag.innerHTML = 'event: play video';
    player.playVideo();
}
function pauseVideo() {
    info_tag.innerHTML = 'event: pause video';
    player.pauseVideo();
}
function stopVideo() {
    info_tag.innerHTML = 'event: stop video';
    /* take total play time */
    if (!is_new_play) {
        end_play_time = +new Date();
        var diff = end_play_time - start_play_time;
        total_play_time += diff;
        var str = "Video Play Time: " + diff + "ms / " + total_play_time + " ms";
        play_tag.innerHTML = str;
        is_new_play = true;
    }
    end_play_time = +new Date();
    player.stopVideo();
}

function onPlayerError(event) {
    // catching all events: https://developers.google.com/youtube/iframe_api_reference#Events
    switch (event.data) {
        default:
            info_tag.innerHTML = 'An error occured';
    }
}
```