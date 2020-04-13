On the right menu, you will find relevant examples of the module usage.
Following, a small guide on how to get started.
## Getting started

### Installing and loading the module

In order to load this module, you do as you would for any awesome module, i.e.
you clone the repository under `~/.config/awesome` and issue the following code
in your `rc.lua`.

```lua
local amh = require("amh")
```

### Initial configuration

In order for amh to know about the hosts you wish to use, you have to list them
in the `amh.hosts` array. For e.g., if you have two remote hosts which are named
`levesque.local` and `parizeau.local`, then you'd write the following in your
`rc.lua` file:

```lua
local amh = require("amh")
amh.hosts = { "levesque.local", "parizeau.local" }
```

#### SSH

It is assumed that you have an SSH setup already going on. In other words, you
should have an SSH key pair on your localhost which is authorized on other
remote hosts you wish to use.

### Current API

| Member                  | Description                                                                                                                |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------|
| `amh.hosts`             | (type: *array of strings*) the list of hosts to use in the form `avahi-name.local`.                                        |
| `amh.spawn`             | (type: *function*) spawns a process on all remote hosts.                                                                   |
| `amh.synergy`           | (type: *function*) spawns a menu to select hosts on which to spawn `synergy`.                                              |
| `amh.synergy_icon`      | (type: *string*) the icon to display on the menu for synergy.                                                              |
| `amh.barrier`           | (type: *function*) spawns a menu to select hosts on which to spawn `barrier`.                                              |
| `amh.barrier_icon`      | (type: *string*) the icon to display on the menu for synergy.                                                              |
| `amh.mpv`               | (type: *function*) spawns a menu to select the host on which to spawn `mpv` with the content of the clipboard as argument. |
| `amh.mpv_icon`          | (type: *string*) the icon to display on the menu for mpv.                                                                  |
| `amh.i3lock_fancy`      | (type: *function*) spawns a menu to select the hosts on which to spawn `i3lock-fancy`.                                     |
| `amh.i3lock_fancy_icon` | (type: *string*) the icon to display on the menu for i3lock-fancy.                                                         |

#### `amh.hosts`

Configure this variable prior to using any other members of the library. This
communicates to `amh` which hosts to spawn commands on.

#### `amh.spawn`

```lua
spawn(cmd, cb, verbose)
```

Arguments:

- `cmd` (type: *string*): the command to spawn on the remote host.
- `cb` (type: *function*): the function to call after the command has terminated on each remote.
- `verbose`: `true` for verbose message upon success/failure, `false` otherwise.

#### `amh.synergy`

```lua
amh.synergy()
```

#### `amh.barrier`

```lua
amh.barrier()
```

#### `amh.mpv`

```lua
amh.mpv(url)
```

Arguments:

- `url`: (type: *string*) the URL to open with `mpv`.

#### `amh.i3lock_fancy`

```lua
amh.i3lock_fancy()
```

<!-- vim: set ts=4 sw=4 tw=80 et :-->

