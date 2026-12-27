<h1 align="center">Unity Pro 6 Lts - Real-Time 3D Engine and Editor on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0969da?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Unity Pro 6 Lts - real-time 3D engine, scene editing, lighting and physics, cross-platform builds</i></p>

<p align="center"><img src="./assets/cover.png" alt="Unity Pro 6 Lts on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://nunesashley22.github.io/unity-pro-6-lts/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A simulation developer who has worked in Unity Pro 6 Lts for about four years, building interactive training scenes and physics-driven prototypes for desktop clients on Windows 10 and 11.

## Opening question
​
> Q: What does a normal day in Unity Pro 6 Lts actually look like for you?
​
It starts in the Scene view, mostly. I block out geometry, drop in lights, and test physics interactions right in the editor before touching any script. The Hierarchy and Inspector carry the day. If I can feel the scale of a room in Play mode early, the rest of the project goes smoother.

## On the workflow

> Q: How do you start a new project without fighting it later?

I pick the 3D core template and set the colour space to Linear immediately. Then I set up my folder structure and add the Pro packages I actually need, no more. Lighting looks correct from the first bake instead of after a painful conversion. Ten minutes up front saves hours.

> Q: What are you doing in the middle of a long working session?

Usually tuning lights and collision. I bake with the Progressive Lightmapper, watch the Lighting window, and adjust bounce and sample counts until the shadows settle. Between bakes I test rigid bodies in Play mode and tweak the PhysX settings in the Project Settings. Iteration is fast if the scene stays simple.

> Q: How do you finish a build and hand it over?

I run the Build Settings, pick Windows as the target, and do a clean release build rather than a development one. Before that I check the Console and the Profiler for anything leaking frames or memory. The final package goes out with a short readme. The build process itself is mostly uneventful, which is what you want.

## Hot takes

| Topic | Hot take |
|---|---|
| Linear colour space | Set it on day one, never look back |
| Baked lighting | Better than real-time for most training scenes |
| Asset Store | Useful, but hoard it and your project slows |
| Scriptable Objects | Worth learning early, pays off in every project |
| Play mode tests | Skip them and you will regret it later |

## Closing question

> Q: What would you tell someone starting with Unity Pro 6 Lts today?

Learn the Scene view and the Inspector properly before scripts. And turn on version control in the first hour, way earlier than feels necessary. When something breaks at week six, that habit is the only thing that gets you back to a working build.

## Notes

Unity is a trademark of Unity Technologies. Unity Pro 6 Lts is a product of Unity Technologies, and this page is an independent write-up, not an official vendor document. Product naming and availability follow the vendor's published information.

<!-- m:e4930f7e3d -->
