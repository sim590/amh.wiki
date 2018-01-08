[i3lock-fancy][] is a wrapper script around [i3lock][] which creates a
screenshot and uses it as background (with blur effect). The new
`amh.i3lock_fancy` command lets the user lock all his hosts at once in any
permutation he likes.

First, one would clearly use something along the following lines to lock the
screen on the local host:

```lua
awful.key({ modkey,	"Shift" }, "Delete", function ()
    awful.spawn("i3lock-fancy")
end)
```

## Lock all hosts

Then, one could use the following to lock all hosts he uses simultaneously at
once:

```lua
awful.key({ modkey,	"Control", "Shift"   }, "Delete", function ()
    amh.spawn("bash -c \'pgrep -u $USER -x i3lock || " .. "i3lock-fancy" .. "\'", nil, false)
    awful.spawn.easy_async("i3lock-fancy", function (stdout, stderr, exitreason, exitcode)
        amh.spawn("pkill -u $USER -x i3lock", nil, false)
    end)
end)
```

This makes sure not to spawn `i3lock-fancy` if it is already running on each
hosts. Additionnaly, once the password has been entered and i3lock finishes on
the localhost, then all other hosts' i3lock process will be gently killed so
that you only have to enter the password once.

## Lock specific remote hosts

<p align="center"><img src="img/i3lock.gif"/></p>

Lastly, one could configure a last mapping for only locking a combination of
remote hosts. To do so, the following uses `amh.i3lock_fancy` which spawns an
interactive menu letting the user iterate over the possible combinations of
hosts to lock (see the above figure).

```lua
awful.key({ modkey,	"Control" }, "Delete", function () amh.i3lock_fancy() end)
```

[i3lock-fancy]: https://github.com/meskarune/i3lock-fancy
[i3lock]: https://i3wm.org/i3lock/

