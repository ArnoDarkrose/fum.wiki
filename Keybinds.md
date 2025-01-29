# Overview

keybinds are defined into `key` and `action`.

Example:

```json
{
  "keybinds": {
    "esc;q": "quit()"
  }
}
```

The example above tell fum to **if pressed** esc or q (You can define many key as you want) to run the `quit()` action.
See [#Actions](https://github.com/ArnoDarkrose/fum/wiki/Configuring#actions). to see the actions available.

Below is the list of available keys you can use

# Keys

- `backspace`
- `enter`
- `left` - left arrow key.
- `right` - right arrow key.
- `down` - down arrow key.
- `up` - up arrow key.
- `end`
- `page_up`
- `page_down`
- `tab`
- `back_tab` - shift + tab key.
- `delete`
- `insert`
- `caps` - Capslock.
- `esc`
- `f1` - `f12`
- `all available keyboard character` - (a - z, {[]{}\|;:'",<.>/? and space (" ").

# Defaults
- `q` - Quit
- 'Esc` - Quit
- `h` - previous
- `l` - next
- ` ` - play_pause
- `u` - upvote (like)
- `d` - downvote (dislike)
- `c` - clear_vote (clear all ratings)