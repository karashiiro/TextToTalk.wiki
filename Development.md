# Text event logging
In debug builds, all text events that make it to the plugin's event processing pipeline (some events may be filtered out before reaching the pipeline, depending on your settings) are logged to a [LiteDB](https://www.litedb.org) database called `log.db`, in the plugin's configuration directory. This file can be opened with [LiteDB.Studio](https://github.com/mbdavid/LiteDB.Studio/releases) and queried with SQL.

Note that the database uses a write-ahead log, and does not update the main database until the database is checkpointed - either when the WAL reaches a large enough size or when the plugin unloads. For this reason, it's best to only connect to the database after unloading the plugin. LiteDB.Studio can connect to the database while the plugin is also using the database, but note that plugin reloads may break and require restarting the game.

The best LiteDB.Studio settings for avoiding issues are:
* `Connection mode`: Direct
* `Parameters`:
  * `Read only`: Checked

## Querying text events
Text events are stored in the `event` table, which can be explored with the query `SELECT Event FROM event;`. Each entry is a [`TextEvent`](https://github.com/karashiiro/TextToTalk/tree/main/src/TextToTalk/Events) instance, which contains all event parameters and information about the event type. If there aren't any events in the table yet, try typing some chat messages and then reloading the plugin (make sure you're using a debug build!).

For a more useful view, try the following query:
```sql
SELECT Timestamp,
       LAST(SPLIT(FIRST(SPLIT(Event._type, ', ')), '.')) AS Type,
       Event.Source AS Source,
       Event.ChatType AS ChatType,
       COALESCE(Event.Speaker, Event.SpeakerName) AS Speaker,
       Event.Text AS Text,
       Event
FROM event
ORDER BY Timestamp DESC;
```

![image](https://github.com/karashiiro/TextToTalk/assets/49822414/2e8484d8-756e-49f1-8404-d3edc76aad7d)

Other useful queries will be added to the [`scripts/db`](https://github.com/karashiiro/TextToTalk/tree/main/scripts/db) folder over time.