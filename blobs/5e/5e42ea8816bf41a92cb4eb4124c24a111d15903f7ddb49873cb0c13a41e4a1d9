# Shows at set times

A show is a video or picture that starts on a screen at set times of the **real** day (your server's clock). When it ends the screen goes back to its own slides.

## Schedule one in the editor

1. Stand beside a screen that is already placed and open the editor (**G**, or **/screen**).
2. Open the **Shows** tab. It is only there for players allowed to schedule shows.
3. Choose **What plays** and give the show a name.
4. Choose **At set times every day** and type the times, for example `18:00, 21:30`; or **Every so many minutes**.
5. Optionally set how many minutes before the start nearby players are told.
6. Press **Add show**.

## By command

Stand beside the screen:

```
/screen show add basics/last_train daily 18:00 21:00 notice 5
/screen show add basics/last_train every 30
/screen show list
/screen show remove 4
```

`basics/last_train` is a picture or video as **/screen media** lists it. The number for `remove` is the one `show list` prints.

## Good to know

- Times are 24-hour and use the server's clock, not the in-game time of day.
- "Every 30 minutes" starts on the hour and the half hour; "every 20" at :00, :20 and :40.
- A player who walks up during a show joins it at the right point.
- If two shows on one screen overlap, the one already playing finishes first.
- Removing a show that is playing stops it at once.
- Restarting the script during a show picks it up where it should be.
