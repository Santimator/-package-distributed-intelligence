# Package-Distributed Intelligence

**What if installing software also installed the knowledge to use it?**

I want to be able to talk to my Linux server. It has no screen, no keyboard and, ideally, no reason to send my voice or my files to someone else's computer.

Imagine I install Nginx. Alongside the web server, my distribution offers a small, optional package that teaches a local model how to work with the version I just installed. When Nginx changes, the people who know it best can update that knowledge and publish the tests that show it still works.

Now imagine the same thing for every program on the machine.

## What I'd like to be able to say

> “Why has the server been so slow since I imported those photos?”

While I'm still talking, the assistant checks disk activity and the jobs running on the server.

> “The thumbnail job is doing most of the disk reads. The backup is still running too.”
>
> “OK, pause it… actually, leave both running. Just tell me when the backup finishes.”

Both jobs keep running. A little later, my phone tells me the backup has finished.

That tiny conversation is my test for the idea. The assistant has to work out what it can safely do halfway through a sentence, recognise when “it” is ambiguous, change course and keep track of a job after I stop talking.

## What would ship with a package?

A maintainer could start with three things they may already have — a manual, a way to inspect the program and a set of tests. For harder tasks they could also publish a **LoRA adapter**, a small set of changes to a shared model's weights that can be loaded on demand.

```mermaid
flowchart TD
    D["Linux distribution"] --> B["Shared local model"]
    P["Application release"] --> S["Installed software"]
    P --> K["Optional companion package"]
    K --> T["Tools, documentation and tests"]
    K --> A["Compatible adapter, if useful"]
    T --> R["Local assistant"]
    A --> R
    B --> R
    R --> G["Permission check"]
    G --> S
```

The part I'm most curious about is whether two teams could teach the same small model independently. If one teaches it Nginx and another teaches it systemd, can it figure out why a website is down even though the service is running?

**This is an open design proposal. There is no software to install yet.**

- [Read the technical proposal](PROPOSAL.md) for the audio and system architecture, package format and safety boundaries.
- [Try the first experiment](EXPERIMENT.md) to find out whether the adapters earn their place.
- [Share a prototype, related project or counterexample](https://github.com/Santimator/-package-distributed-intelligence/issues). A link to your own implementation is welcome.

## Why I'm sharing this

I don't have the time, nor probably the skills or resources, to bring this idea to life. But I believe it's feasible and could be incredibly useful to many of my fellow humans.

So I'm putting it out there in the hope that someone will pick it up, improve it and make it happen.

If that's you, please do. I'd love to use it someday.

— [Santimator](https://github.com/Santimator)
