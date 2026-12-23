# Troubleshooting use cases

Read this when a change does not behave as expected. Each item is a reusable pattern, not a record of one case.

1. **Check whether it is already fixed.** Before changing anything, read the current scripts or code and the existing notes on the issue. The problem may already be resolved.
2. **Read the change back.** After editing a script, read it back to confirm the change landed as intended. Refer to scripts by name.
3. **Check auto-enter options and which serialization includes a field.** When a field looks wrong after an update, check its auto-enter options. An auto-enter value is set when the row is created and is not reapplied when an existing row is updated. Separately, when debugging, check which JSON serialization includes the field. A missing key in one JSON shape does not by itself explain the failure; find the calculation or path that actually reads the field.
4. **Separate the cache layers.** When a replaced file still looks old, check each layer on its own. A CDN purge can succeed while the browser cache or the service worker still serves the previous copy.
5. **Check the base-code version before relying on a feature.** A feature that exists only in a newer base-code generation can fail silently on an older one. Confirm which generation the environment runs.
6. **When one environment works and another does not, find the real difference.** Do not paper over it with retries or sleeps, and do not assume the failure belongs to one environment until the other has been tested properly.
7. **Read a script's dependencies before changing it.** Before editing a script, check which other scripts and fields call it or depend on its result. A fix can have ripple effects that the first pass does not catch.
