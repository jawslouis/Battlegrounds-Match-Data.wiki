There are some options that can only be modified from the plugin config file. From Hearthstone Deck Tracker, go to `Options -> Tracker -> Plugins -> Plugins Folder`. Open `BattlegroundsMatchData.config` using a text editor.

Your config file should look like below. Make sure all file paths use double slashes:
```
{  
  "TurnToStartTrackingAllBoards": 1,
  "CsvGameRecordLocation": "C:\\Users\\<user>\\AppData\\Roaming\\HearthstoneDeckTracker\\BGMatchDataGames.csv",
  "CsvBoardRecordLocation": "C:\\Users\\<user>\\AppData\\Roaming\\HearthstoneDeckTracker\\BGMatchDataBoards.csv",
  "SpreadsheetUploadEnabled": true,
  "SheetForMyEndingBoard": "MyResults",
  "SheetForAllBoards": "AllBoards",
  "SpreadsheetId": "1icAW5essMZ2Q5jj8Ve4VmLOOAcy0QY9M-vdt5mHf7rY",
  "CredentialLocation": "C:\\Users\\<user>\\AppData\\Roaming\\HearthstoneDeckTracker\\Plugins\\BattlegroundsMatchData\\MyCredential.json",
  "GraphqlUploadEnabled": true,
  "GraphqlUploadLocal": false
}
```
