Jelmer's Emacs configuration
============================

This is my personal Emacs configuration. Feel free to use it if you
want but I made it for myself so it's not my problem if you experience
issues using it.

To install it, simply clone this repository to `~/.config/emacs`, make
sure the `~/.emacs` file and `~/.emacs.d` directory don't exist.

Instructions
------------

These are some basic instructions for my specific configuration. If
you do not know how to use Emacs, please learn how to do so first.

### Keybinds

The default keybindings for Emacs apply. My customizations are:

| Keybinding | Function | Purpose |
|:-----------|:---------|:--------|
| C-x e | replace-string | Find & Replace (Note: prefer using M-% for query replacement) |
| C-x C-b | ibuffer | Buffer list menu |
| C-x c | compile | Run shell command in emacs |
| C-, | select-line | My custom function that selects the current line |
| M-g l | consult-line | Search but you see all lines the query appears in, useful for seeing TODOs and finding things |
| C-x / | comment-or-uncomment-region | Easy way to comment the selection, like you can in VS Code |
| C-x d | diff-current-buffer-with-file | Quickly view difference between the buffer and the file. Useful to see if you changed something if it is unsaved and you dont know if you need to save or not. **Note**: This overwrites the dired command. But because I do `C-x C-f` for that anyway it doesn't matter to me. |
| C-c p | consult-flymake | Get a list of LSP errors and warnings. |

### LSP Trusted content

If you want to use the `consult-flymake` and other LSP features, you
need to trust the directories you have your projects in to get it to
work well. This is to avoid arbitrary code execution.

In my configuration, add the trusted paths to `trust.el`. The below
example shows how for the `~/dev/` directory (if that's where you keep
your projects).

```elisp
(setq trusted-content
      (append trusted-content
              '("~/dev/")))
```

### Vertico errors on installation

For some reason, I often get vertico errors when using `find-file`,
after starting from this clean configuration. To fix this, use
`package-reinstall` to reinstall `vertico` and then reinstall
`marginalia`. Then restart Emacs.  Hopefully this sorts it out,
otherwise repeat until it works ;)
