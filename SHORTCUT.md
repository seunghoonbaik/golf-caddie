# Backup logger: "Golf Shot" iOS Shortcut

Use this if the Caddie page fails on the day (no signal on first load, Safari
problem, flat battery on a second device…). It writes the **same CSV columns**
as Caddie, so the pipeline treats both the same way.

What it can't do: show a map, or let you tap an exact target. Instead you pick
a target **type** (green / fairway / layup), and module 2 turns that into a
point using the OSM hole geometry.

Files it uses (iCloud Drive → Shortcuts → golf):

| File | Purpose |
|---|---|
| `golf/hole.txt` | current hole number (just a number) |
| `golf/shots.csv` | one line per event, no header row (module 1 handles that) |

---

## Build it (about 10 minutes, on the iPhone)

Open **Shortcuts** → **+** → name it **Golf Shot** (tap the name at the top).
Add these actions **in this order**. *Italic* = a setting inside the action.
`[Name]` = a variable: long-press in a text field → **Insert Variable**.

### Part 1: read the current hole
1. **Get File** → *Service:* Shortcuts folder → *File Path:* `golf/hole.txt` → *Error If Not Found:* **off**
2. **If** → *Input:* `File` → *Condition:* **does not have any value**
3.  **Text** → `1`
4.  **Save File** → *Ask Where to Save:* off → *Subpath:* `golf/hole.txt` → *Overwrite If File Exists:* **on**
5. **End If**
6. **Get File** → *File Path:* `golf/hole.txt` (same settings as step 1)
7. **Set Variable** → *Variable Name:* `Hole` → *Input:* `File`

### Part 2: the menu
8. **Choose from Menu** → *Prompt:* `Hole [Hole]` → options: **Shot**, **Ball here**, **Next hole**, **Set hole**

#### Under "Shot"
9. **List** → items, one per line: `DR 3W 5W 4H 5I 6I 7I 8I 9I PW GW SW LW PT`
10. **Choose from List** → *Prompt:* `Club`
11. **Set Variable** → `Club` = `Chosen Item`
12. **Choose from Menu** → *Prompt:* `Target` → options **Green**, **Fairway**, **Layup**, **None**
    - under each option add a **Text** action containing `green`, `fairway`, `layup` or `none`
13. *(after End Menu)* **Set Variable** → `Target` = `Menu Result`
14. **Get Current Location**
15. **Set Variable** → `Here` = `Current Location`
16. **Date** (*Current Date*) → **Format Date** → *Date Format:* **ISO 8601** → *Include Time:* **on**
17. **Text** → exactly (commas included):
    ```
    [Formatted Date],[Here › Latitude],[Here › Longitude],[Hole],[Club],shot,,,,,,target=[Target]
    ```
    (insert `Here`, tap it, then choose **Latitude** / **Longitude**)
18. **Append to Text File** → *File Path:* `golf/shots.csv` → *Make New Line:* **on**
19. **Show Notification** → `⛳️ [Club] logged on hole [Hole]`

#### Under "Ball here"
20. **Get Current Location** → **Set Variable** `Here`
21. **Date** → **Format Date** (ISO 8601, include time)
22. **Text** → `[Formatted Date],[Here › Latitude],[Here › Longitude],[Hole],,landed,,,,,,ball here`
23. **Append to Text File** → `golf/shots.csv`, *Make New Line:* on
24. **Show Notification** → `Ball position saved`

#### Under "Next hole"
25. **Calculate** → `[Hole]` **+** `1`
26. **Save File** → *Subpath:* `golf/hole.txt` → *Overwrite:* on
27. **Show Notification** → `Hole [Calculation Result]`

#### Under "Set hole"
28. **Ask for Input** → *Input Type:* Number → *Prompt:* `Hole number?`
29. **Save File** → *Subpath:* `golf/hole.txt` → *Overwrite:* on

---

## Make it one tap away (pick one)

- **Back Tap:** Settings → Accessibility → Touch → **Back Tap** → Double Tap → **Golf Shot**.
  Double-tap the back of the phone even when it's locked in your pocket hand.
- **Siri:** say "Hey Siri, **Golf Shot**".
- **Lock Screen button:** long-press the Lock Screen → Customize → Lock Screen →
  tap the torch/camera button → remove it → **+** → Shortcuts → **Golf Shot**.

The first run asks for Location and Files permission: choose **Always Allow**,
otherwise it will ask again on the 1st tee.

## Before the round
- Run **Set hole** → `1`.
- Delete last round's `golf/shots.csv` in the Files app (or rename it).
- After the round: Files → iCloud Drive → Shortcuts → golf → `shots.csv` →
  Share → AirDrop to the Mac.

## Notes
- Column order matches Caddie: `timestamp,lat,lon,hole,club,event_type,shot_id,accuracy_m,loop,osm_ref,par,note`.
  The Shortcut leaves `shot_id`, `accuracy_m`, `loop`, `osm_ref` and `par` empty;
  module 2 fills them in from the OSM data.
- iOS's ISO 8601 date includes the time zone, so module 1 can convert it to UTC.
