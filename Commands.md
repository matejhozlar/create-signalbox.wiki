# Commands

All commands are under `/signalbox` and require **OP level 2** (server operator).

## `/signalbox test`

Sends a test notification to your configured webhook and reports success or failure in chat.

- Uses the global `[webhook]` URL and format settings
- Useful for verifying your webhook is set up correctly after installation or config changes

**Example output:**

```
Sending test webhook...
Test webhook sent successfully!
```

If the webhook URL is not configured, you'll see:

```
No webhook URL configured. Set one in the config first.
```
