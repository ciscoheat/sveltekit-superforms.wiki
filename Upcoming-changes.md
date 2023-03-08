This page lists the planned changes for the next minor version, up until version 1.0.

## 0.6.0

- `formdata` will be removed from `options.dataType`. Use `json` instead, it will cover all cases except some very narrow ones.
- The `update` parameter in `onResult` will be removed. It has the same effect as not cancelling the event.
