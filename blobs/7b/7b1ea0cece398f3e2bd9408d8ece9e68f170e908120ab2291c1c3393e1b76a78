# How a run works

Talk to the conductor at a station with **G**. Pick a route, which way round to go, and a train. The train comes to
that platform; walk to the engine and press **G** to climb into the cab.

## Stopping

Every stop has a wide circle on the rails. The engine has to stand inside it.

| Circle | Meaning |
|---|---|
| White | on the way there |
| Red | you are in it: stay, passengers are boarding |
| Yellow | just outside it, or the stop is nearly over |
| Green | time to go |

The fare for the people who boarded is paid at the next stop.

## Pausing

With the train standing still, press **R**. The clocks stop for up to 20 minutes and you may leave the train. Every
stop gives a fresh allowance. There are no breaks while another conductor is on the line.

## Ending early

End the run whenever you like from the run sheet (**Q**). Between two stops you are paid for the part of the trip you
drove: the same part of everybody's fare, and of the bonus for a full round. The run sheet shows how much. If you drop
out of the game, it is paid the next time that character is in the game.

## Two on one train

With your train out, open the run sheet (**Q**, or `/conductor`). Under **Second conductor** are the conductors near you
who have no train. Press **Ask**. They answer with **Y** or **N**.

- You both see the dashboard and the map. Only the one in the driver's seat drives.
- To change places, stop the train. One gets up, the other goes to the cab and presses **G**.
- Together you earn more than one alone, in equal parts: with the usual setting each gets 75% of a lone
  conductor's pay. The run sheet shows your part.
- The fares of a trip go to those who were aboard for at least half of it. If one of you was elsewhere, the other gets it all, as if alone.
- A round counts for the rank of each who was there for every stop of it. Whoever drives pays the speeding fines.
- **Leave the train** on the run sheet takes only you off. The other keeps the train, also when you drop out of the game.

## Other trains on the line

Several conductors can drive on one line. Everybody goes the same way round: the first one out chooses it.

Some routes need the same long stretch of single track. Those are not let out together, and the station conductor tells
you who is out. The Armadillo Express runs alone. New Austin and the Cross-Country Loop take one train each, and not
both at once. `Config.Traffic.HeadOn` is how long such a stretch may be, in metres.

- The rails are divided into sections, and only one train may be in a section.
- Coming up to a taken one, your train brakes and waits by itself. The plate shows **Signal: Stop** and how far it is,
  the sign shows whose train is in front. Your clock stands still while you wait.
- The switches set themselves for everybody.
- On a break or away from the train when somebody else comes out? You have two minutes. After that your run ends, and
  is paid. The same goes for a train that stands for five minutes for no reason while others wait.

Staff can try this alone: with a train out, `/traintest` puts a pretend train in front of it.

## A train anywhere, for staff
`/spawntrain` puts a standard train on the nearest rail, up to 300 m away, and starts a free run with it. No station and no
rank needed. It works on every track the game knows, also on rails of a map this script has no routes for.

| Type | And it faces |
|---|---|
| `/spawntrain` | the way you look |
| `/spawntrain N` (S, E, W, NE, NW, SE, SW) | that way on the map |
| `/spawntrain L` (R, F, B) | to your left, right, ahead of you, behind you |
| `/spawntrain turn` | the other way round, on the spot. Stop it first |
| `/spawntrain off` | nowhere: it is taken away |

Typed again, the new train takes the old one's place. While a conductor is out on the same line no train can be spawned there.

A route over Spooni's Railroad runs through the east and New Austin, so its train counts on both lines. While it is out,
others on either line go the same way round where they share its rails.

## Speed limits

The plate beside the dial shows the limit. It turns amber for one coming up and red when you are over it. Cruise
control (**Up**) takes the speed you are doing. **Shift** and **Ctrl** then go to the next 5 mph mark (23 becomes 25 or 20). It slows down for
limits by itself.

Towns have a limit, and so do tight bends: 20, 25 or 30 mph. The plate shows a bend's limit long before you reach it,
and it ends a little after the bend. Bends near each other share one limit.

When a limit begins you have a few seconds to get down to it, and nobody is fined while the train is slowing down.
Staying too fast after that costs a fine.

## Water

The glass on the dashboard shows the tank. A water tower with a blue circle fills it for nothing. A station fills
what is missing for a small price. A dry engine crawls.

## Coal

Only if this server uses it (`Config.Coal`). The firebox beside the dashboard shows the fire and how much coal the train
has. One coal lasts about two minutes of driving; nothing burns while the train stands.

To load more, bring coal and climb onto the coal car behind the engine. **R** opens a small window: choose how many and
shovel them in. On an engine without a coal car it is done at the cab. Both conductors of a train can load, also while the
other one drives.

A train comes out with a little coal in it. When it runs low you are told. With the fire out the engine crawls, but it is
never stranded. Coal of yours that is left at the end of a run goes back into your bags.

## Cargo

Pick **Cargo** below the train in the station conductor's window. The freight train takes goods to another station, and
no passengers. Choose where to: the window shows how far it is and what each piece pays.

1. The goods stand on the flat car from the start. Drive to the station on the sign. The switches set themselves, and you
   drive past the stations in between.
2. Stop inside the circle. Walk to the side of the first flat car and press **E** to pick up a piece. The goods stand along its
   sides; everything else on the train is only along for the ride.
3. Carry it to the drop-off, marked with a circle on the ground, and press **E** to put it down. Each piece is paid at once. With
   your hands full you can only walk.
4. With the last one delivered, the next goods are on the car. Climb in and drive on, or end the run.

There are 8 minutes to unload, 5 with another train on the line. What is still on the train then is not paid, and the next
delivery begins. Two conductors on one train can both carry and share the pay.

### Keep it level

While you carry something, a meter shows how it leans. Tap **Q** when it leans to the right and **E** when it leans to the
left: the key to press lights up. Sharp turns and steps make it sway more, standing still steadies it, and heavy goods are
harder than light ones. At the drop-off it settles by itself.

- **Excellent** pays a tenth more, **Perfect** a quarter more. A whole load of perfect pieces pays another tenth on top.
- Let it tip all the way and you drop it. Pick it up again with **E**; it pays a quarter less.
- Dropped a second time, it is broken and pays nothing. You never lose money you already have.

### Long hauls

Pick **Long haul** instead of Cargo. The goods go straight through to a station at least three stations away, on one line from
here to there, and each piece pays more. You choose the first one. After each delivery the next is drawn at random.

On the map a freight train is blue.

### Robberies

Only on a server that switched them on. A freight train that stands still away from the stations can be robbed.

- **Robbers:** stand at a flat car and press **E** to search it. That takes 20 to 45 seconds. Stay where you are: walking
  off, getting hurt or the train moving ends it. After 10 seconds the law knows where the train is.
- **The strongbox** is on one of the three cars. The key opens it at once. Without the key it takes a minute, and half the
  money is ruined.
- **Conductors:** you are told which car it is on when you set out, and it is on your run sheet. You hold the key. With a
  robber beside you, hold **G** to hand it over. Or stall, or lie about the car. Your pay and your goods are safe, and
  your time stands still.
- There has to be enough law on duty. After a robbery the same conductor's train has nothing for robbers for two hours, and
  the same robber has to lie low as long.

Staff: stand on a better place for a station's drop-off and type `/cargoplace`. `/cargoplace reset` puts it back.

## The map

At the station conductor, the map beside the window shows the route you picked. The arrows are the way the train goes.
Where a route runs both ways over the same rails, the arrows stand on both sides. Pick another first stop to see it the
other way round.

The small map above the dashboard follows your train. The red arrow at its edge points to the next stop. **J** opens
the whole route in the middle of the screen, and you keep driving while it is open. **J** closes it.

Both show the other conductors' trains with their names, the automatic trains, the water towers and the signals. A
green signal: that section is clear. A red one: another train is in it. The green stretch of line is yours.

## Cameras

On a train, press **C** to look at it from outside. Each press shows the next camera: from the side, from far off, by
the wheels, from the front, from behind, from the engine, from above, from high above, beside the rails, and all of
them in turn. Hold **C** to go back to normal.

You drive on as before while one is on: speed, brake, cruise control, switches, whistle and bell keep their keys, and
**W** and **S** also make it faster and slower. Everything on the screen is hidden, the junction posts and the stop circles too. A free camera of another script hides them as well. The mouse wheel, or **Page Up** and
**Page Down**, changes the distance. A left click goes to the other side of the train. The camera beside the rails stands
still while the train comes past, then jumps ahead. Passengers can use all of them too.

## The dashboard

Press **K** in the cab and drag it anywhere. There you also choose the small or the wide dashboard, its size, and
whether the keys and the small map are shown. It is remembered for next time. It is hidden in the cinematic camera.
