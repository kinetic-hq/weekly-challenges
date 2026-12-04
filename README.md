# weekly-challenges

The challenges the desktop app's `WEEKLY` tab shows. The app downloads `weekly.txt` from this repository's `main`
branch (`https://raw.githubusercontent.com/kinetic-hq/weekly-challenges/main/weekly.txt`) at most every 6 hours.

This repository is public so the app can read the file without a sign in. Keep only `weekly.txt` and this README here.

## Adding weeks

- Each week starts on a Monday (UTC) with a `week YYYY-MM-DD` line, then its challenges. The format is described at the
  top of `weekly.txt`.
- Challenge ids are never reused: a player's progress is kept by id.
- Titles are plain ASCII and name no real games, creatures, moves or items.
- The app's repository keeps the same file at `challenges/weekly.txt`, where `linux/test_challenges.c` checks it.
  Change it there first, let the test pass, then copy it here unchanged.
