## Error loading empty blocklist

An empty block list leads to the Safari reporting a parsing error due to an "empty extension". This may make sense in case of bundling the block list with the application directly, but does not make much sense in case of Blocki. It would just be an extension that does nothing.

IIRC, this still worked fine in macOS 12.5.1, but I do not have a system to validate.

Still need to validate whether the block list is reloaded or whether the old rules are still active.

## Missing error in completion handler

Reloading rules in Safari does not work correctly, if the rule list is malformed, e.g., the `blockerList.json` file contains a syntax error. More specifically, the error message is not set in the completion handler of `SFContentBlockerManager.reloadContentBlocker(withIdentifier:completionHandler:)`.

### Affects versions

macOS 12.5.1 to macOS <13.6.4 (validated that it is fixed in 13.6.4; did not try out versions in between)

### Details

Inspecting the system log with the Console application or the following command:

```sh
log show --predicate 'process == "Safari" AND subsystem == "com.apple.Safari"' --last 10m
```

reveals the following error:

```
Error loading content blocker io.github.blochberger.Blocki.Extension: Error Domain=WKErrorDomain Code=6 "(null)"
```

The error code `6` is [`WKErrorContentRuleListStoreCompileFailed`](https://developer.apple.com/documentation/webkit/wkerrorcode/wkerrorcontentruleliststorecompilefailed). However, the error received in the completion handler of [`SFContentBlockerManager.reloadContentBlocker(withIdentifier:completionHandler:)`](https://developer.apple.com/documentation/safariservices/sfcontentblockermanager/1620151-reloadcontentblocker) is `nil`, due to a bug in recent versions of macOS (reported to Apple as FB11484001).