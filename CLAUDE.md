## Running the app

`npm start` builds the CLI and opens it in the terminal. It needs an interactive terminal, and a GitHub token from `gh auth token` or `GITHUB_TOKEN`.

It runs against the real GitHub account, and `a`, `u` and `d` archive, unarchive and delete the selected repo straight away with no confirmation. When checking that the app works, only use the arrow keys, `f` (filter), `r` (reload) and `q` (quit).

To drive it from a script, wait for the `❯` cursor before sending keys. The action bar shows while repos are still loading, but key presses are ignored until they've loaded.
