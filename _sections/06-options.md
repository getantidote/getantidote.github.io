---
title: Options
layout: page
permalink: /options
---

These annotations cover most common setups. Let's take a look.

## Kind

The `kind` annotation can be used to determine how a bundle should be treated.

### kind:zsh

The default is `kind:zsh`, which will look for files that match these globs:

- `*.plugin.zsh`
- `*.zsh`
- `*.sh`
- `*.zsh-theme`

And `source` them.

Example:

```zsh
$ antidote bundle zsh-users/zsh-autosuggestions kind:zsh
fpath+=( "$HOME/.cache/antidote/github.com/zsh-users/zsh-autosuggestions" )
source "$HOME/.cache/antidote/github.com/zsh-users/zsh-autosuggestions/zsh-autosuggestions.plugin.zsh"
```

### kind:path

The `kind:path` mode will just put the plugin folder in your `$PATH`.

Example:

```console
$ antidote bundle romkatv/zsh-bench kind:path
export PATH="$HOME/.cache/antidote/github.com/romkatv/zsh-bench:$PATH"
```

### kind:fpath

The `kind:fpath` only puts the plugin folder on the fpath, doing nothing else. It can be
especially useful for completion scripts that aren't intended to be sourced directly, or
for prompts that support `promptinit`.

Example:

```console
$ antidote bundle zsh-users/zsh-completions kind:fpath path:src
fpath+=( "$HOME/.cache/antidote/github.com/zsh-users/zsh-completions/src" )
```

### kind:clone

The `kind:clone` only gets the plugin, doing nothing else. It can be useful for managing
a package that isn't directly used as a shell plugin.

Example:

```console
$ antidote bundle mbadolato/iTerm2-Color-Schemes kind:clone
```

### kind:defer

The `kind:defer` option defers loading of a plugin. This can be useful for plugins you
don't need available right away or are slow to load. [Use with caution](https://github.com/romkatv/zsh-bench#deferred-initialization).

Example:

```zsh
$ antidote bundle olets/zsh-abbr kind:defer
if ! (( $+functions[zsh-defer] )); then
  fpath+=( "$HOME/.cache/antidote/github.com/romkatv/zsh-defer" )
  source "$HOME/.cache/antidote/github.com/romkatv/zsh-defer/zsh-defer.plugin.zsh"
fi
fpath+=( "$HOME/.cache/antidote/github.com/olets/zsh-abbr" )
zsh-defer source "$HOME/.cache/antidote/github.com/olets/zsh-abbr/zsh-abbr.plugin.zsh"
```

### kind:autoload

The `kind:autoload` option autoloads all functions in the bundle directory instead
of sourcing a plugin file. This is useful for repos that contain a collection of functions.
Unlike `autoload:<path>`, `kind:autoload` changes the bundle's primary load behavior.

Example:

```console
$ antidote bundle sorin-ionescu/prezto path:modules/utility/functions kind:autoload
fpath+=( "$HOME/.cache/antidote/github.com/sorin-ionescu/prezto/modules/utility/functions" )
builtin autoload -Uz $fpath[-1]/*(N.:t)
```

## Branch

You can also specify a branch to download, if you don't want the default (`main`)
branch.

Example:

```console
$ antidote bundle zsh-users/zsh-autosuggestions branch:develop
fpath+=( "$HOME/.cache/antidote/github.com/zsh-users/zsh-autosuggestions" )
source "$HOME/.cache/antidote/github.com/zsh-users/zsh-autosuggestions/zsh-autosuggestions.plugin.zsh"
```

## Path

You may specify a subfolder or a specific file if the repo you are bundling contains
multiple plugins. This is especially useful for frameworks like
[Oh-My-Zsh](https://github.com/ohmyzsh/ohmyzsh).

File Example:

```console
$ antidote bundle ohmyzsh/ohmyzsh path:lib/clipboard.zsh
source "$HOME/.cache/antidote/github.com/ohmyzsh/ohmyzsh/lib/clipboard.zsh"
```

Folder Example:

```console
$ antidote bundle ohmyzsh/ohmyzsh path:plugins/magic-enter
fpath+=( "$HOME/.cache/antidote/github.com/ohmyzsh/ohmyzsh/plugins/magic-enter" )
source "$HOME/.cache/antidote/github.com/ohmyzsh/ohmyzsh/plugins/magic-enter/magic-enter.plugin.zsh"
```

## Pin

Use `pin:<SHA>` to lock a bundle to a specific commit. Pinned bundles are skipped by
`antidote update`, which helps keep plugin versions reproducible.

The SHA can be full (40 characters, or 64 for a repo using SHA-256) or abbreviated to
at least 7. A full SHA is the stronger lock: anyone who can push to the repo can make a
commit with the same short prefix. `pin:` only takes commit SHAs; use `tag:` for tags
and `branch:` for branches.

Example:

```console
$ antidote bundle zsh-users/zsh-autosuggestions pin:85919cd1ffa7d2d5412f6d3fe437ebdbeeec4fc5
$ antidote bundle zsh-users/zsh-autosuggestions pin:85919cd
```

To write pins for you, see [antidote pin](commands#pin).

## Tag

Use `tag:` to check out a tag instead of the default branch.

- `tag:v1.2.3` stays on that tag. `antidote update` skips it.
- `tag:*` follows the newest release. `antidote update` moves it forward.
- `tag:^1` follows the newest 1.x release. `^1.2` also sets a minimum, and `^0.2`
  means 0.2.x.

Ranges only consider version-number tags (`v1.2.3`, `1.2`), compare them numerically,
and skip pre-releases like `v2.0.0-rc1`. Bundling fails if no tag matches. `tag:` can't
be combined with `pin:` or `branch:`.

Example:

```console
$ antidote bundle zsh-users/zsh-autosuggestions tag:v0.7.1  # stay on v0.7.1
$ antidote bundle zsh-users/zsh-autosuggestions tag:*       # follow the newest release
$ antidote bundle zsh-users/zsh-autosuggestions tag:^0.7    # follow 0.7.x releases
```

## Conditional

Use `conditional:<function_name>` to load a plugin only when a zero-argument zsh
function returns success.

Example:

```zsh
is_macos() {
  [[ $OSTYPE == darwin* ]]
}

antidote bundle ohmyzsh/ohmyzsh path:plugins/macos conditional:is_macos
```

## Pre / Post Hooks

Use `pre:<function_name>` and `post:<function_name>` to run setup/teardown style
functions before or after a bundle's load script.

One place this is helpful is for plugins that require keybindings. For example,
`zsh-users/zsh-history-substring-search` needs keybindings to be useful:

```zsh
# .zshrc
hss-bindkey() {
  zmodload zsh/terminfo
  for keymap in main emacs viins; do
    bindkey -M "$keymap" "$terminfo[kcuu1]" history-substring-search-up
    bindkey -M "$keymap" "$terminfo[kcud1]" history-substring-search-down
  done
}
```

```text
# .zsh_plugins.txt
zsh-users/zsh-history-substring-search post:hss-bindkey
```

You can still use `pre:` the same way when a plugin needs setup before it loads.

## Autoload Path

Use `autoload:<relative_path>` to autoload a functions directory in addition to the
bundle's normal `kind` behavior.
Unlike `kind:autoload`, this keeps the bundle's primary load behavior and
also adds an extra autoloaded functions path.

Example:

```console
$ antidote bundle owner/repo kind:zsh autoload:functions
```

## Directives

A line can also start with a directive. It isn't a bundle itself, and it affects the
lines that follow it.

### using:

`using:` lets you write plugins from a monorepo or a local directory as bare names.
Annotations on the directive carry over to those names, and anything a name sets for
itself wins. Only one `using:` is active at a time, so a new one replaces the last.

```text
# .zsh_plugins.txt
using:ohmyzsh/ohmyzsh path:plugins
git
magic-enter

using:$ZDOTDIR/plugins
myplugin
```

With a repo, `path:` becomes the prefix each bare name hangs off. With a local
directory, names are resolved under that directory.

### preset:

A repo is only cloned once, so `pin:`, `tag:`, and `branch:` have to agree everywhere
you use it. `preset:` sets annotations every later use of a bundle falls back on, so you
only write them once. Nothing gets cloned for the preset line itself.

```text
# .zsh_plugins.txt
preset:ohmyzsh/ohmyzsh pin:4f8a1c2b9e7d3a6f5c0b8e2d7a9f4c1b6e3d8a52

ohmyzsh/ohmyzsh path:lib
ohmyzsh/ohmyzsh path:plugins/git
```

Anything on the line itself wins over a preset, and so does anything from a `using:`.
On a `preset:` line, `path:` is a default path, while on a `using:` line it is a prefix
for bare names.

## Cloning and Updating

Bundles are cloned shallow so the first run is fast, then deepened by a background fetch
that nothing waits on. To hold a bundle at its shallow clone and skip that fetch:

```zsh
zstyle ':antidote:bundle:*' shallow yes        # every bundle
zstyle ':antidote:bundle:foo/bar' shallow yes  # just one
```

To keep bundles a number of days behind upstream, giving a bad push time to be noticed
before it reaches your shell, use `min-age`:

```zsh
zstyle ':antidote:bundle:*' min-age 7
zstyle ':antidote:bundle:foo/bar' min-age 30
zstyle ':antidote:bundle:foo/baz' min-age 0  # always take the latest commit
```

Cloning and updating stop at the newest commit that has been upstream at least that many
days. A plugin with no commit that old is still installed at its latest commit. Pinned
bundles ignore `min-age`. Commit dates are set by whoever makes the commit, so treat this
as a cushion, not a supply chain guarantee; use `pin:` when you need a fixed commit.

## Bundle Directory Naming

You can configure how antidote names its cloned bundle directories with `path-style`:

```zsh
zstyle ':antidote:bundle' path-style full     # github.com/owner/repo (default)
zstyle ':antidote:bundle' path-style short    # owner/repo
zstyle ':antidote:bundle' path-style escaped  # URL-escaped path style (antibody style)
```
