# The event designer: your own crimes

The designer is where you make the crimes witnesses can see: a bank vault
broken into, a door picked, a horse taken, shots in town. Each one is an
**event**. Events live in the database, so a change works at once. No restart.

## Open it

- Type `/witnessdesigner`, or
- open `/poggy`, pick **Police & Witnesses**, and press **Open designer**.

You need the ACE `poggy_police.designer`, or to be a framework admin:

```
add_ace group.admin poggy_police.designer allow
```

## The screen

- **Left**: your events. A green dot means it is on; click the dot to switch it
  off or on. **Built-in** events came with the script. **Newer default** means
  an update brought a newer version of a built-in event (yours is kept until
  you press **Reset to default**).
- **Middle**: the open event, in five cards. At the bottom, **In plain words**
  says what the event does as one sentence. Read it: it catches mistakes.
- **Right**: the alert exactly as the law will see it, in your server's theme.

## The five cards

1. **When**: what sets it off.
   - **Another script reports it**: your other scripts call one line. Press
     **Copy call** on the right to get it. You can limit it to some resources.
   - **An event of another script**: listen to something another script
     already does, without changing it. **From a preset** lists the ones known
     to mean a crime for the scripts on your server. An event **raised by a
     player's game** is marked **Can be faked**: a cheater can send it. The
     server still checks where the player stands.
   - **A place**: a circle or a drawn area. Press **Pick here** (or **Pick
     corners here**), walk to the spot in the world and press **E**. For an
     area, press **E** at each corner and **Enter** when done. **Backspace**
     cancels. You can say what the suspect must be doing there (weapon drawn,
     masked...) and for how long.
   - **Something done in the game**: shooting, fighting, lassoing, looting and
     more. The game notices these itself.
   - **A command or a tip-off**: a player types a command to report it.
2. **If**: when it counts: hours, towns, jobs that never count (for example
   **All law jobs**), how many lawmen must be on duty, and how long to wait
   before it can happen again.
3. **Witness**: who sees it. **People nearby** (a chance, a distance, how many),
   **Always someone**, or **Nobody: straight to the law**. What changes the
   chance (night, a mask, in town...), how the witness tells the law (runs,
   walks to the telegraph, or shouts), and how the suspect can stop them
   (killing, scaring, a bribe).
4. **Then**: who is told and what they read. Click a detail such as `{coat}`
   to put it in the message. A part in `[brackets]` disappears when the witness
   did not see that detail, so `[in a {coat} ]` never reads "in a  ".
   The law sees an **area**, not the exact spot; each extra witness makes it
   smaller.
5. **After**: a bounty or fine to suggest to the lawman, and your law code.
   Nothing is charged until a person does it.

## Try it

- **Sample description**: move **Accuracy** to see what a witness who saw
  little would say. **Again** rolls a new witness.
- **Test fire**: runs the event where you stand. Only you get the alert
  (tick **Also send to on-duty law as a TEST** to include them), NPC law never
  rides, and it is kept as a test in **Last times it happened**. If you have
  unsaved changes, the button saves first.

## Keys

| Key | Does |
|---|---|
| Ctrl+S | Save |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Up / Down | The next or previous event (when you are not typing) |
| Esc | Close a dialog, or the designer (it asks first if something is not saved) |

## Sharing events

**Export** gives text for one event or all of them; press Ctrl+C to copy it.
Another server pastes it into **Import**. An event with the same id is
replaced.

## Good to know

- The **id** is what scripts use to report the event. It is fixed after the
  first save. To rename one, **Duplicate** it and switch the old one off.
- A built-in event cannot be deleted, only switched off.
- If someone else saves the event you have open, the designer tells you and
  offers to load their version.
