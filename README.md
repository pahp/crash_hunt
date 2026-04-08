# crash_hunt
A script to try to identify interesting crashes resulting from fuzzing with zzuf.

zzuf is a black-box mutation fuzzer that's a nice way to demonstrate fuzzing to students. However, one typically needs to make lots of mutants and test them to find interesting outcomes.

This script runs zzuf and tests the output immediately. Then, it tries to determine if the program ended properly, or quit in an "interesting" way.

# usage

```
$ ./crash_hunt.sh INPUT_FILE
```
**NOTE** You must edit `crash_hunt.sh` to specify the command you want to run after fuzzing `INPUT_FILE`.

# issues

This is a quick and dirty script in many ways. Here are a few issues:

 * It doesn't detect when the program is hung or is consuming a ton of memory (it should probably have a timeout)
 * Requiring you to edit the script to name the command is janky
 * The "interesting error" detection is based on return value, which is not always meaningful.
