# Mahjong Tournament Manager

Version 1.7.2

[Japanese version](README.ja.md)

An app for managing results in four-player mahjong. It handles everything in one place: registering players, creating matchups, entering scores for each game (hanchan), displaying the standings, and exporting results as CSV.

The app itself is a single HTML file (`mahjong-tournament-manager.html`). No server or installation is needed — just open the file in a browser. It also works offline.

## Features

- Member registration (including import from a text file)
- Automatic creation of matchups (table assignments)
- Choose how matchups are created: pressing 'Create Matchups' opens a dialog where you can pick Balanced (avoid rematches and spread opponents evenly), Round-robin (everyone plays everyone at least once), or Random. Your choice is remembered as the default for next time, and the created matchups show which method was used.
- Import matchups from a file: load matchups made in Excel or Google Sheets from a CSV file (see "Import matchups from a file" below). You can also export a blank matchup format (template) file.
- Score entry per game and table, with automatic rank calculation
- Standings (with totals and ranks), plus a matchups and schedule display
- CSV export of results
- Print table cards: print a card for each participant showing their table and start time for every game, on A4 paper (portrait). Choose 1, 2 or 4 cards per sheet.
- Print the day's schedule: print the full day's schedule large on one A4 portrait sheet, for posting at the venue.
- Japanese / English display switching (member names you enter are shown as-is)
- Dark mode / light mode switching
- If you try to leave a screen (Time Settings, Table Settings, or Score Entry) with unsaved changes, a dialog offers three choices: "Save & Move", "Discard & Move", and "Cancel" (choosing "Discard & Move" discards the unsaved changes).
- Venue fee settlement: enter the venue fee and the total amount from the parlor's bill (the difference is the food & drink total). The venue fee is split by the number of games each player actually played (games with scores entered), rounded down to a unit you choose with a slider, and each player can add their own food & drink amount on top.

## How to use

### 1. Open the file

Open `mahjong-tournament-manager.html` in your browser. No internet connection is required.

### 2. Register members

On the Members screen, enter the participants' names.

- Type a name and press Enter or Tab to move to the next name field. Pressing Enter in the last field adds a new field.
- Names are saved automatically as you type. No save action is needed, and your input remains even if you move to another screen.
- If you change members after matchups have been created, the existing matchups and results may no longer match. In that case, a confirmation message is shown when you leave the Members screen (please recreate the matchups).
- You can also load participants from a text file (one person per line). Loading via the "Import Participants from Text File" button adds to the current list, while dragging and dropping a file onto the Members screen registers the participants as new, replacing all current participants. Shift_JIS files are also supported.
- At least 4 members must be registered to play.

### 3. Set the time schedule

On the Time Settings screen, set the event date, the start time, how the day ends (by number of games or by end time), the minutes per game, and the interval. If you include a lunch break, also set its target start time and duration. Use 'Print Schedule' below the timeline to print it as a poster.

- You can choose whether the day ends "by number of games" or "by end time". The other value (end time / number of games) is calculated automatically and shown.
- An interval (a short gap) can be inserted between games. Where the lunch break falls, the lunch break serves as the interval (they are not added together).
- The lunch break starts at the game boundary closest to the target start time, and lasts for the set duration. The decided start time is filled into the target time field.
- You can also change the lunch break position by dragging the lunch break tile in the schedule panel on the right (it can only be placed between games).
- Game durations are a guideline for running the event. Small shifts in the actual schedule on the day are fine.

### 4. Set the table rules

On the Table Settings screen, set the starting points, the return points, the uma (small and large), and the "Handling of 100 Points". See "Scoring" below for details.

### 5. Create the matchups

On the main screen (the standings), press "Create Matchups" to create a match schedule for each game. A dialog opens where you choose the creation method (Balanced, Round-robin, or Random), and your choice is remembered as the default for next time.

How matchups are decided depends on the method. Balanced and Round-robin are deterministic: the same members and the same number of games always produce the same schedule. Random produces a different result each time.

With Balanced, the schedule is adjusted to avoid the following biases:

- The same players playing each other repeatedly, as far as possible
- Sitting out being concentrated on particular players (players with the fewest sit-outs sit out first)
- Sitting at the same table three times in a row (a sit-out in between breaks the streak; this is relaxed only when it cannot be avoided, such as when there is only one table)

With Round-robin, the schedule is built so that every pair of players shares a table at least once (when the number of players and games is not enough, opponents you have not played yet are prioritized as far as possible).

Recreating the matchups erases any results already entered.

After creating the matchups, use 'Print Table Cards' and choose how many cards go on each sheet. Cut the sheet apart and hand one card to each participant.

#### Import matchups from a file

You can also load matchups you designed yourself from a file.

- Use the "Import Matchups from File" button on the main screen (or the same button in the matchup method dialog) and choose a CSV file in the file picker. You can also drag and drop the file anywhere on the screen (a guide is shown while dragging).
- On import, the members are initialized from the member list in the file, and the matchups are replaced with the file contents. For settings, only the items written as data rows in the file are applied; items that are commented out or missing keep the current settings. The matchup method is shown as "From file".
- Before importing, a confirmation is shown stating that the members and settings will be initialized from the file, listing exactly what will be initialized (the members, the setting items written in the file, and the matchups). Cancelling applies nothing. If scores have already been entered, the confirmation also notes that replacing the members affects the standings (importing deletes the entered results).
- If the file has problems, the errors (with line numbers) are shown and nothing is imported. This includes a missing member list or missing matchups (both are required), duplicate or empty names in the member list, a matchup name that is not in the file's member list, the same player appearing twice in one round, a table that does not have exactly 4 players, and malformed lines. Matchup names are checked against the file's member list, not the currently registered members.
- If the matchups are merely "missing" rather than contradictory, they are treated as warnings instead of errors: fewer rounds than the configured number of rounds, a missing round in the middle, a different number of tables per round or table numbers that are not consecutive from 1, or a member who never appears. In these cases the import confirmation lists the warnings, and confirming imports the file (cancelling applies nothing). Missing rounds are treated as empty rounds in which everyone sits out. If a file has both warnings and errors, it is not imported because of the errors.

#### Export the matchup format (template)

To have someone else design the matchups, use the "Export Matchup Format" button to save a template CSV file.

- In Chrome-based browsers a save dialog opens so you can choose the folder and file name. Other browsers use a normal download. The default file name is "matchup-format.csv" in the English UI ("組み合わせフォーマット.csv" in the Japanese UI).
- The template is divided into three sections with divider lines and numbered headings — "1. Registered Members", "2. Date, Time and Other Settings", and "3. Matchups" — and contains filling instructions (as comment lines), a "Member,name" data row for every registered member, setting rows with the current settings, and example table rows (as comment lines). The examples are comments, so importing the template as-is does not create any matchups. The template comments also state that the member list and the matchups are required, and that setting rows are optional per item.
- Comment lines are wrapped in double quotes so that Excel keeps each one in a single cell; you can edit and save the file as it is. With the English UI, the comments and the setting item names are in English.
- When you receive the finished file, import it as described above.

#### Matchup file format

```csv
# Comment lines (lines starting with # are ignored on import)
メンバー,山田
メンバー,佐藤
メンバー,鈴木
メンバー,高橋
メンバー,田中
メンバー,伊藤
メンバー,渡辺
メンバー,山本
開催日,2026-12-20
開始時刻,9:00
回戦数,5
1回戦の時間,50
インターバル,10
昼食,45
昼食位置,2
1,1,山田,佐藤,鈴木,高橋
1,2,田中,伊藤,渡辺,山本
2,1,山田,田中,鈴木,山本
```

- Write the member list as "メンバー,name" rows (one person per line; the English UI exports "Member,name" rows, and both are accepted). The member list and the matchups are both required; a file missing either one cannot be imported.
- Put the setting rows in "item,value" form. Keep the item names exactly as shown. The template exported from the English UI uses the English names (Date / Start Time / Rounds / Minutes per Round / Interval / Lunch / Lunch Position), and the Japanese names shown above are also accepted, so files can be exchanged between the Japanese and English UIs. For no lunch break, set the lunch minutes to 0. If the lunch position is empty, it is decided automatically. Setting rows are optional per item: items that are commented out or missing keep the app's current settings.
- Put one table row per line: "round,table,name,name,name,name". Names must match the member list in the file exactly.
- Members in the file's list who do not appear in a round are automatically treated as sitting out that round. You do not need to write sit-outs.
- Both commas and tabs work as separators, and both UTF-8 and Shift-JIS files are accepted (a Shift-JIS CSV saved from Excel imports without garbled characters).

### 6. Enter scores

On the Score Entry screen, select a game and a table, then enter the raw scores of the four players.

- Raw scores can be entered as "25300" or "25.3"; both are treated as 25300. Entry is by keyboard only.
- Enter a raw score and press Enter or Tab to move the cursor to the next player's field.
- Seat winds are fixed from the top as East, South, West, North. To change a player's seat wind, drag their name onto the row of the seat wind you want and drop it there. Any raw score and rank already entered move with that player.
- Once three scores are entered, the fourth is filled in automatically as "Starting Points × 4 − the total of the other three". An automatically filled value can still be edited by hand.
- In the case of a tie, the player closer to East ranks higher. Ranks are calculated automatically and can also be changed by hand afterwards.
- If the four scores do not add up to starting points × 4, a notice appears at the bottom of the screen (a confirmation also appears when saving).

How the Score Entry screen first appears depends on how you opened it:

- Opened by clicking a row in the matchups list: that table is selected, and any saved data for it is shown.
- Opened from the "Score Entry" button at the top, or the "Go to Score Entry" button on the main screen: it opens in its initial state (the first game, the first table, and empty score fields).

Note that if you save from the screen opened in its initial state via a button, it will overwrite any saved data for that table. To edit a table that already has scores, open it from its row in the matchups list.

### 7. Check the standings and export as CSV

The standings on the main screen show each member's final score, rank, and raw score for every game.

- Cell colours indicate the table (in the same game, the same colour means the same table). Sit-outs are shown in grey and marked "Rest".
- Click a cell in the standings to jump to the member details for that game and table.
- Click the "Total" or "Rank" header to sort by rank (1st on top); click again to return to the original registration order.
- Press "Export Results as CSV" to save the results as a CSV file.

### 8. Settle the venue fee

On the Venue Fee screen, enter the two amounts from the mahjong parlor's bill: the venue fee and the total amount. The difference between them is shown as the food & drink total. Choose the rounding unit with the slider (0-500, in steps of 10), and press the settle button.

The venue fee is split by the number of games each player actually played (games with scores entered), and rounded down to the chosen unit (unit 0 means exact yen).

Each row in the result list has a food & drink input field. A player's payment is their venue-fee share plus the food & drink amount you enter for them, and the totals update as you type. Leave the field empty for a player who had no food or drink (counted as 0 yen).

The totals area shows the collected sum and any shortfall against the total amount. It also shows how much of the food & drink total has not been entered yet, so you can tell whether a shortfall is due to rounding or to food & drink amounts still missing. Inputs and results are not saved.

## Scoring

The final score is calculated with the following formula:

```text
Final score = (raw score − return points) / 1000 + uma + (oka, 1st place only)
```

- The uma is: 1st place +large, 2nd +small, 3rd −small, 4th −large. For example, for uma 5-10, enter small = 5 and large = 10.
- The oka is added to 1st place automatically.
- Tobi (going bust) and yakitori are not handled (scores are based on raw scores).

"Handling of 100 Points" sets how the fraction, in units of 100 points, from (raw score − return points) / 1000 is treated. You can choose from three methods, shown with the labels used in the app:

| Method | How the fraction is handled |
| --- | --- |
| 5 down / 6 up | Discard a fraction of 5 or less, and round up at 6 or more (by absolute value) |
| Down if plus, up if minus | Discard the fraction if plus, round it up if minus — rounding toward zero either way |
| Keep raw scores as-is | Keep the fraction to one decimal place, unchanged |

With a rounding method (5 down / 6 up, or down if plus / up if minus), 2nd to 4th place are rounded first, and 1st place absorbs the resulting difference. Because of this, the four players' final scores always add up to 0 under every scoring method.

## Data storage

Everything you enter is saved automatically in your browser on this device (localStorage). Data is not shared with other browsers or other devices.

Because clearing your browser's site data also erases this data, export a CSV at key points to keep a backup. CSV is the only export format.

Pressing "Delete All Data" on the main screen deletes all members, settings, matchups, and results. This cannot be undone.

## Notes

- This app is for four-player mahjong only.
- Re-saving the member list can leave it inconsistent with existing matchups and results. If that happens, recreate the matchups.
- Saving the time settings can change the number of games, which erases existing matchups and results.

## Version history

### v1.7.2

- The confirmation shown when importing a matchup file now uses the app's own dialog instead of the browser's standard dialog. What will be initialized, the list of warnings, and the note shown when scores have already been entered are displayed as before; even when the content is long, it scrolls inside the dialog so everything can be read, and the Import button stays reachable. Choosing Import applies the file; choosing Cancel (or clicking outside the dialog / pressing Esc) applies nothing.

### v1.7.1

- Matchup file imports now treat merely "missing" matchups as warnings instead of errors. If there are fewer rounds than configured, a missing round in the middle, a different number of tables per round or table numbers that are not consecutive from 1, or a member who never appears, the import confirmation lists the warnings and confirming imports the file. Missing rounds are treated as empty rounds (everyone sits out) and work as-is in the matchups display, printing, and score entry. Contradictions (a name not in the member list, the same player twice in one round, a table that does not have exactly 4 players, problems in the member list itself, malformed lines, or a missing member list / missing matchups) remain errors as before, and a file with both warnings and errors is not imported.

### v1.7.0

- The member list in matchup files is now written as real data rows ("Member,name" in the English UI, "メンバー,名前" in the Japanese UI, one person per line) instead of comments. On import, the members are initialized from the file's member list. The member list and the matchups are now both required: a file missing either one shows errors and is not imported. The template comments state this as well.
- Setting rows are now optional per item. Only items written as data rows are applied; items that are commented out or missing keep the app's current settings.
- The import confirmation now explicitly states that the members and settings will be initialized from the file, and lists exactly what will be initialized (the members, the setting items written in the file, and the matchups). If scores have already been entered, it also notes that replacing the members affects the standings. Cancelling applies nothing.
- Matchups are now validated against the file's member list rather than the currently registered members, and the member list itself is validated too (duplicate or empty names, and so on).

### v1.6.2

- The matchup format (template) CSV is now divided into three sections with divider lines and numbered headings — "1. Registered Members", "2. Date, Time and Other Settings", and "3. Matchups" — with a blank line between sections. Each section also has a short explanation of what to write there. When exporting with the English UI, the headings and explanations are in English as well. The import format (setting rows and table rows) is unchanged.

### v1.6.1

- Comment lines in the matchup format (template) CSV are now wrapped in double quotes, so when the file is opened in Excel each comment stays in a single cell instead of being split at commas. Files edited and saved as they are can still be imported.
- When exporting with the English UI, the default file name, the comments, and the setting item names are in English. Import accepts both the Japanese and English item names, so a file exported from the Japanese UI can be imported in the English UI and vice versa.

### v1.6.0

- You can now import matchups (table assignments) from a CSV file, either with the file picker or by dragging and dropping the file anywhere on the screen. The setting rows (date, start time, number of rounds, minutes per round, interval, lunch minutes, lunch position) also update the time settings.
- You can now export a matchup format (template) CSV file containing the current settings, filling instructions, the registered member list, and examples. In Chrome-based browsers, a save dialog lets you choose the folder and file name.
- Imported files are validated first; if there are problems such as unregistered names, a player appearing twice in one round, or a table that does not have 4 players, the errors are shown and nothing is imported.

## About development

This app was created to manage mahjong results with friends. The requirements and specifications were decided by the developer, while a generative AI (Muse) was used for the code implementation and debugging.

There may be shortcomings in the code structure or security. Suggestions for improvement and pull requests are welcome.

## License

MIT License — see the [LICENSE](LICENSE) file.

© 2026 NakashimaPanda
