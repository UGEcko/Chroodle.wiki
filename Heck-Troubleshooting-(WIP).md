## Heck Troubleshooting
Get an error from Heck in the verbose log in-game or your terminal when running ReMapper and you don't know what it means? Scroll through this page and see if you can spot a solution for your issue!

READ: Before reaching out to support, please scroll through these scenarios where you may encounter the issue and a potential solution will be provided.
<br> If the issue still persists, please feel free reach out for support in the Heck discord server, or Swifters discord server!

[Heck Server](https://discord.gg/rrZf3kapeh)
<br>
[Swifters Server](https://discord.gg/rDNuHgWbBT) (More niche for ReMapper users, but still open to Heck support)

<hr>

# Errors
Currently, errors are divided between occurances in ReMapper and the in-game log concerning the Heck Suite (Noodle Extensions, Chroma, etc..)

## ReMapper
<details>

<summary>"Expected double-quoted property in JSON"</summary>
<hr>

### Log snippet:

```
error: Uncaught (in promise) SyntaxError: Expected double-quoted property name in JSON at position X (line X column X)
```

### Explanation

A JSON file (commonly ``info.dat`` or a difficulty file) contains a property that isn't wrapped in double quotes. (Single quotes or no quotes aren't allowed.)
<br>
**Usually this may happen if you tamper with the ``.dat`` without being careful or lack the knowledge of JSON.**

**Correct:**
```json

  "_beatsPerMinute" : 69

```
**Incorrect:**
```json
  '_beatsPerMinute' : 69
```

### Solution

_While this can happen to any JSON file, the log gives us partial information to determining which file this is occuring in._

**If the log contains ``at loadInfo (...)``, the ``info.dat`` file is causing this error.** <br>
* At the end of the first line of the error, in parentheses is the location of where the error occured in the ``info.dat`` file. Ex: ``(line 7 column 3)``

**If the log contains ``at readDifficulty(...)``, a difficulty file is causing this error.** <br>
* While the log doesn't explicitly log the file where this is occuring in, it still provides the location of the error in the JSON (Ex: ``(line 7 column 3)``). <br> Look through each difficulty at the given line number and it should show up.

<br>

**Note: If you are using Visual Studio Code, it *should* highlight the affected file AND property.**

Lastly, replace any single quotes with double quotes: [``' -> "``].

<hr>

</details>

## Heck
