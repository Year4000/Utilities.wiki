# Utilities [![Build Status](https://travis-ci.org/Year4000/Utilities.svg)](https://travis-ci.org/Year4000/Utilities) [![JitPack](https://jitpack.io/v/net.year4000/utilities.svg)](https://jitpack.io/#net.year4000/utilities)

### Links
- [IRC](https://webchat.esper.net/?channels=year4000): #year4000 on irc.esper.net
- [Docs](https://year4000.github.io/Utilities): year4000.github.io/Utilities
- [Wiki](https://github.com/Year4000/Utilities/wiki): github.com/Year4000/Utilities/wiki

## About

Utilities exists for one reason only. This reason is to provide developers a set of tools.
This project is designed to be able to aid in the creation of any project not just Minecraft related.

## Core

At its core it contains a basic set of tools. But the core is split up into modules.
The modules are designed to break up parts that only some projects need and others don't.

- [Core](https://github.com/Year4000/Utilities/wiki/Core) - `A set of generic utility classes and functional interfaces`
  - [Reflection](https://github.com/Year4000/Utilities/wiki/Core.Reflection) - `A powerfull reflection framework`
  - [Value](https://github.com/Year4000/Utilities/wiki/Core.Value) - `A more powerfull Optional`
  - [HttpFetcher](https://github.com/Year4000/Utilities/wiki/Core.HttpFetcher) - `Fetch remote http connections`
- [Locale](https://github.com/Year4000/Utilities/wiki/Core.Locale) - `A system to load locales based on properties files`
- [Redis](https://github.com/Year4000/Utilities/wiki/Core.Redis) - `Set of utility classes to help with programing with redis`
- [Scheduler](https://github.com/Year4000/Utilities/wiki/Core.Scheduler) - `A very basic scheduler system`

## Sponge

Provides a basic set of tools for sponge. Parts of the system are designed to leverage sponge's design.
Each sub system uses a `interface` for the interaction and a `manager` for the brains.
This allows for other developers to extend the system with out recreating everything from scratch.

- [Protocol](https://github.com/Year4000/Utilities/wiki/Sponge.Protocol) - `A tool to handle packets of the minecraft server`
- [Holograms](https://github.com/Year4000/Utilities/wiki/Sponge.Holograms) - `A tool to handle the managment of holograms`


## Using

We use JitPack for the Maven repository hosting.

- **Repository**: [https://jitpack.io](https://jitpack.io/#net.year4000/utilities)
- **Core**: net.year4000.utilities:core:master-SNAPSHOT
- **Sponge**: net.year4000.utilities:sponge:master-SNAPSHOT
