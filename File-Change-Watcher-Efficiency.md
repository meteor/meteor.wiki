# Overview: How Meteor watches your files for changes

When you run your Meteor app in local development mode, the `meteor` command-line tool watches your source code for changes.

There are two different strategies that `meteor` uses for change watching: efficient system-specific APIs like `inotify` (on Linux) and `kqueue` (on OSX), and a slower but more reliable "stat polling" method.  `inotify`/`kqueue` is less reliable because it does not work on every system, and sometimes `meteor` can't even tell if it doesn't work. Stat polling is slower in two ways: it only looks for changes once every "polling interval", and the actual check that it does consumes more CPU.

By default, `meteor` uses both `inotify`/`kqueue` and stat polling, with a polling interval of 5 seconds; if it detects that `inotify`/`kqueue` isn't working, it uses a polling interval of 0.5 seconds.

This means that on most systems, changes are detected very quickly by `inotify`/`kqueue`. On systems where `inotify`/`kqueue` doesn't work, the stat polling fallback still works, but it does use more CPU than if `inotify`/`kqueue` works; and if `meteor` was unable to automatically detect that `inotify`/`kqueue` didn't work, you may have to wait up to 5 seconds for stat polling to notice file changes.

The rest of this wiki page describes two ways in which you can improve the performance of Meteor file watching.

  * There are some circumstances where `inotify` doesn't work (causing `meteor` to fall back to the CPU-hungry 0.5 second poll), but a simple configuration change will make `inotify` work.
 * There are some circumstances where `inotify`/`kqueue` doesn't work but `meteor` is unable to detect this, so only the high-latency 5 second poll happens. While you can't make `inotify`/`kqueue` work in this case, you can at least tell `meteor` to use a faster poll to detect changes sooner.

# TBA