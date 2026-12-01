---
title: Commands
layout: page
permalink: /commands
---

Let’s look what other commands antidote has available for us!

## Home

You can see where antidote is keeping the plugins with the `home` command:

```console
$ antidote home
$HOME/.cache/antidote
```

Of course, you can remove the entire thing with:

```zsh
rm -rf $(antidote home)
```

if you decide to start fresh or to use something else.

If you clear out your plugins, don't forget to also run:

```zsh
rm ~/.zsh_plugins.zsh
```

## Install

You can quickly add a plugin to your plugins file with `antidote install`:

```console
$ antidote install zsh-users/zsh-autosuggestions
Bundle 'zsh-users/zsh-autosuggestions' added to '$HOME/.zsh_plugins.txt'.
```

If you have an alternate location for your plugins file, you can provide that too:

```console
$ antidote install zsh-users/zsh-history-substring-search ${ZDOTDIR:-$HOME}/myplugins.conf
Bundle 'zsh-users/zsh-history-substring-search' added to '$HOME/.zsh/myplugins.conf'.
```

Annotations have flags too: `-k/--kind`, `-p/--path`, `-a/--autoload`,
`-c/--conditional`, `-b/--branch`, `-t/--tag`, `--pin`, `--pre`, and `--post`.

```console
$ antidote install -t '^0.7' zsh-users/zsh-autosuggestions
```

Don't forget to reload zsh afterwards to load the plugin you just added!

## List

You can list the plugins you have cloned to your antidote home folder:

```console
$ antidote list
$HOME/.cache/antidote/github.com/zsh-users/zsh-autosuggestions           https://github.com/zsh-users/zsh-autosuggestions
$HOME/.cache/antidote/github.com/zsh-users/zsh-history-substring-search  https://github.com/zsh-users/zsh-history-substring-search
# ...
```

## Load

You can use `antidote load` in your `.zshrc` to clone and source everything in your
plugins file, which by default is `${ZDOTDIR:-$HOME}/.zsh_plugins.txt`:

```zsh
# .zshrc
# make a static plugins file and source it to load all your plugins
antidote load
```

It also takes a parameter if you prefer to use a custom plugins file:

```zsh
# .zshrc
antidote load ${ZDOTDIR:-$HOME}/myplugins.conf
```

## Path

You can see the path being used for a cloned bundle.

```console
$ antidote path ohmyzsh/ohmyzsh
$HOME/.cache/antidote/github.com/ohmyzsh/ohmyzsh
```

This is particularly useful for projects like oh-my-zsh that rely on storing its path in
the `$ZSH` environment variable:

```zsh
$ ZSH=$(antidote path ohmyzsh/ohmyzsh)
```

## Pin

`antidote pin` writes `pin:` annotations for you. Each bundle is pinned at the commit it
has checked out, missing bundles are cloned first, and the result is printed:

```console
$ antidote pin | diff -u ~/.zsh_plugins.txt -
```

Use `-i` to rewrite your plugins file in place. A timestamped `.bak` is kept beside it.

```zsh
antidote pin -i                     # pin every bundle at its current commit
antidote pin -i --as-of 2026-07-01  # roll every bundle back to a known-good day
antidote pin -i --remove            # remove all pins
```

- A bundle that already has a pin keeps it, unless you pass `--force`.
- A `tag:` line becomes a `pin:` of the commit its tag names.
- `--as-of` takes any date git understands (eg: `2026-07-01`, `"3 weeks ago"`).
- Pinned bundles are skipped by `antidote update`, so `antidote pin` also fetches their
  full history, unless the `shallow` zstyle holds them shallow.

## Purge

You can remove a bundle completely by purging it:

```console
$ antidote purge ohmyzsh/ohmyzsh
Removing ohmyzsh/ohmyzsh...
```

You can also remove all antidote bundles and the static cache file to start fresh:

```console
$ rm -rf $(antidote home)
$ rm ${ZDOTDIR:-$HOME}/.zsh_plugins.zsh
```

## Snapshot

Snapshot commands are covered in detail in the
[Snapshots](snapshots) section.

## Update

Antidote can update itself, and all bundles in a single pass.

Just run:

```console
$ antidote update
Updating bundles...
antidote: checking for updates: mattmc3/antidote
antidote: checking for updates: zsh-users/zsh-autosuggestions
antidote: checking for updates: zsh-users/zsh-completions
antidote: checking for updates: zsh-users/zsh-history-substring-search
...
Waiting for bundle updates to complete...

Bundle mattmc3/antidote update check complete.
antidote: updated: mattmc3/antidote 22c72eb -> a8271f8
a8271f8 Merge pull request #260 from mattmc3/v2.0.10
22c72eb Update changelog

Bundle updates complete.
...
```
