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

