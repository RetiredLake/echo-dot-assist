# Spotify on the Echo

The Echo Dot 2 and the Echo Dot 3 can be Spotify Connect speakers: you pick the Echo in the Spotify app, or ask it to
play something. Everything else you say still goes to Home Assistant. This is not part of the project this repository
was forked from ([Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist)); it was written in
[marcel7162's fork](https://github.com/marcel7162/echo-dot-assist/pull/1). Please don't report trouble with it there.

You need Spotify **Premium**, and the Echo needs the internet for the servers listed [below](#what-it-talks-to).

## Set it up

1. Log in at [developer.spotify.com](https://developer.spotify.com) with your Premium account and make a **Soloist API
   key** in the dashboard.
2. Open the Echo's settings page, **Music & Bluetooth**, and switch on **Spotify Connect**.
3. On the same card choose **Set key…** and paste the key. It travels encrypted and stays on the Echo. The Echo then
   downloads Soloist, Spotify's own speaker software, from Spotify. Spotify does not allow anyone else to hand it out, so it
   is not in this repository or in its builds.
4. In the Spotify app, on the same network, tap the device icon and pick the Echo. That logs it in. Your password never
   reaches the Echo.
5. To search by voice ("Play Queen on Spotify"), also make an app in the dashboard (any name, redirect URI
   `http://127.0.0.1/`, **Web API** ticked) and give its Client ID and secret to **Search**, **Set app…**.

Then switch **Online updates** (System) off. An update from the original project would replace this version and take
Spotify with it.

## What you can say

| You say | It plays |
|---|---|
| "Play Spotify" | what you played last, here or on another device |
| "Play my liked songs on Spotify" | your liked songs |
| "Play Queen on Spotify", "Play the album Thriller on Spotify" | the best match |
| "Next song", "Pause" | only while Spotify plays on this Echo; otherwise Home Assistant answers |

German works too. A falling two-tone means it could not play; the Spotify card on the settings page says why. The Echo's
buttons, volume and "stop" work as for any other music, and the music gets quieter while you talk to the Echo.

## What it talks to

| Server | What for |
|---|---|
| `soloist-builds.spotifycdn.com` | downloading Soloist, the first time and every 30 days (a build stops working after 90) |
| `accounts.spotify.com`, `api.spotify.com` | searching by voice, with your own app |
| `*.spotify.com`, `*.spotifycdn.com`, `*.scdn.co`, `audio-ak-spotify-com.akamaized.net` | Soloist itself: login, control and the music |

Nothing of Amazon's is needed. The first two rows are in this repository's code. The third is Soloist's own traffic,
which is Spotify's closed software: the list may be incomplete.

On your own network the Echo takes the Spotify app's login on TCP 28921, and announces itself. Anybody on the network can
pick the Echo in their own Spotify app, as with any Spotify speaker. [SECURITY.md](SECURITY.md) has the rest.

## librespot instead

"Spotify client" also offers librespot, an open source player that is not Spotify's. It needs no key, but Spotify refuses
it the songs for some accounts: it logs in and stays silent.
