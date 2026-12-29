---
layout: post
title: Open the OCS VR Game
description: Copy the real OCS VR game to your computer with git clone and open it in Godot
permalink: /godot/open-the-game
categories: [Godot]
author: Aryan Malik
breadcrumb: true
toc: true
---

**Step 2 of 5.** At the end of this page, the real OCS VR game is open in your Godot editor.

A Godot project is just a folder with a file called `project.godot` in it. The game is one of those folders, and it's on GitHub at [Open-Coding-Society/vr-game](https://github.com/Open-Coding-Society/vr-game). Anyone can copy it.

## Before you start

- Godot 4.7.2 from [step 1]({{ site.baseurl }}/godot/setup).
- Git and a terminal. If you set up your computer for OCS, you have both.
- About 2 GB of free space, and a good connection for a download of about 330 MB.

## Clone the game

`git clone` copies a whole project from GitHub to your computer. Put it in your `opencs` folder, beside your other OCS projects.

**Mac or Linux.** Open a terminal and run these one at a time:

```bash
mkdir -p ~/opencs
cd ~/opencs
git clone https://github.com/Open-Coding-Society/vr-game.git
```

**Windows.** Godot is a Windows program, so the game goes in a Windows folder, not inside Ubuntu. Open your Ubuntu terminal and run these one at a time. Change `YOUR_NAME` to your Windows user name:

```bash
cd "/mnt/c/Users/YOUR_NAME"
mkdir -p opencs
cd opencs
git clone https://github.com/Open-Coding-Society/vr-game.git
```

Not sure of your user name? Run `ls /mnt/c/Users` to see the names on your computer.

You only need a copy for now. You don't have to make a repo or push anything.

## Import it into Godot

1. In the Project Manager, click **Import**.
2. Find your `opencs` folder, open `vr-game`, and choose `project.godot`. On Windows it's in `C:\Users\YOUR_NAME\opencs\vr-game`.
3. Leave **Edit Now** ticked and click **Import**.

**The first time is slow: about 5 to 15 minutes.** Godot is getting every 3D model ready for your computer. Leave it open until the bar is gone. After that, the game opens much faster.

## Look at the files

The **FileSystem** panel at the bottom left shows the project. `res://` means the `vr-game` folder.

| In `vr-game` | What it is |
| --- | --- |
| `project.godot` | The settings, and which scene starts first |
| `scenes` | The `.tscn` files, one for each screen or activity |
| `scripts` | The `.gd` files, which are the code |
| `models` | The 3D parts, like the case and the graphics card |
| `data` | The words, steps and points, in `.json` files |
| `addons` | The plugin for VR headsets |

A **scene** (`.tscn`) is a saved group of objects. A **script** (`.gd`) is the code that tells an object what to do. Most of what you see in the game is a scene with a script on it.

**Try it:** open `scenes`, then `setup_pc`, and double click `unbox.tscn`. Click the **3D** tab at the top to see it.

## If something is wrong

| What you see | What to do |
| --- | --- |
| `git: command not found` | Do the [OCS computer setup]({{ site.baseurl }}/tools/os) first |
| `destination path 'vr-game' already exists` | You already have a copy. Open that one |
| `git status` lists hundreds of new files in `models` | That's normal. Godot made them for your computer. Leave them alone |
| Godot can't find `project.godot` | Choose the file inside `vr-game`, not the `opencs` folder |
| The bar looks stuck | Wait. A few big models take most of the time |
| Godot says the project was made in another version | You have a different Godot. Get 4.7.2 from [step 1]({{ site.baseurl }}/godot/setup) |

**Next:** [Run the OCS VR Game]({{ site.baseurl }}/godot/run-the-game)
