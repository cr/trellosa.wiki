State is represented as JSON:

```json
{
    "bugzilla": {
        "bugs": { "<BUG_ID>": {"BUG_DATA"}, "..." },
        "milestones": ["..."],
        "versions": ["..."],
        "meta": {
            "snapshot_time": 1529496897
        }
    },
    "firefox_trello": {
        "board": { "<BOARD_DATA>" },
        "cards": { "<CARD_ID>": {"CARD_DATA"}, "..." },
        "custom_fields": { "<FIELD_ID>": {"FIELD_DATA"}, "..." },
        "labels": { "<LABEL_ID>": {"LABEL_DATA"}, "..." },
        "lists": { "<LIST_ID>": {"LIST_DATA"}, "..." },
        "meta": {
            "board_id": "<BOARD_ID>",
            "snapshot_time": 1529496897
        }
    }
}
```