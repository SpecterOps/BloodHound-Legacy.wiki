# This wiki is deprecated and will be removed on May 29th. For the most up-to-date documentation, see the [BloodHound ReadTheDocs.](https://bloodhound.readthedocs.io/en/latest/index.html)

# Submitting New Attack Primitives

Have an idea for a new attack to add to the BloodHound project? Great! We're always looking for new edges or object properties we can add to make BloodHound even more complete for finding possible attack paths in Active Directory. The below guidelines are what we use to assess whether a new attack can be added to the project. Does your idea meet some or all of these guidelines? If so, hit us up in the BloodHound Slack and let us know!

## Guideline 1: (Mis)configurations, not exploits

Everything BloodHound tracks is based on how the administrators of the domain have configured permissions and privileges in AD and on endpoints, and how users behave (what systems they log onto). Why? Because these kinds of (mis)configurations:

1. Are ubiquitous across all Active Directory installations
2. Are extremely difficult for AD administrators to clean up
3. Require no exploits to abuse

Exploitable bugs come and go. Misconfigurations are forever. The attack primitive you submit should not rely on exploiting a missing patch, but on abusing privileges, permissions, or otherwise how the underlying operating system functions. It is also *exceedingly* rare for Microsoft to alter how administrators can configure their systems, and Microsoft only steps in in the most egregious cases (think MS14-025). We want to include attack primitives that will have a very long lifespan, not ephemeral attacks that can be fixed with a patch.

## Guideline 2: Discovery should be easy

Until recently, every single bit of information BloodHound tracks could be enumerated by any domain authenticated user - no admin rights needed anywhere. Microsoft changed that with Windows 10 1607, locking down permissions on the remote SAM server and requiring, by default, admin rights to collect local group memberships.

Your attack primitive will necessarily include a data collection element: you need to know who has what permission, or how a certain software is configured, in order to know there is an abusable configuration/user behavior/etc in the first place. That information will ideally be enumerable by any domain authenticated user, and not require admin rights on a remote system, elevated rights in AD, or any other special permissions beyond what a standard Domain User has.

Gathering that data should also be relatively simple, programmatically. If there is a simple method in .Net 4.0+ for enumerating that information, you're golden. If we have to include a 10MB DLL in SharpHound to get the data, we'll ask you to find another way to get the data.

## Guideline 3: A Proven POC

Many attacks sound great in theory. Then you start to go through the process of actually executing the attack, and start running into road blocks. Any new attack primitive we add to BloodHound *must* have a corresponding public abuse capability to accompany it. Imagine if BloodHound presented you with a theoretical attack path instead of a practical, reliable attack path. Unreliable attack primitives make for unreliable attack paths. Unreliable attack paths make for an unreliable tool. We don't want to produce an unreliable tool.

Your abuse POC should be tested on several modern, currently-supported versions of Windows. If your attack only works from a Windows 2016 system, and only against a Windows 10 system, do better. Make your attack work from any current version of Windows against any current version of Windows.

Your abuse POC will ideally never require GUI interaction. There are already exceptions to this in the BloodHound project, in the form of the GpLink edge, which currently requires you to use the GPMC to abuse. This isn't a hard requirement, but we *strongly* prefer attacks that can be carried out solely from the command line. This is because most attacks are going to take place from the context of a C2 agent. Want to almost guarantee your attack primitive will be accepted? Show us a video of your attack from discovery to abuse using a C2 agent only, and never touching the Windows GUI console.

## Submitting your idea

Ready to share your idea? Either create an issue here on the repo, or DM wald0 and/or CptJesus in the BloodHound Slack to get the conversation started.