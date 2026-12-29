---
layout: post
title: Explore the OCS VR Game
description: Sign in with your OCS account, learn what each way to play is for, and finish Act 1 of Story Mode
permalink: /godot/explore-the-game
categories: [Godot]
author: Aryan Malik
breadcrumb: true
toc: true
---

**Step 4 of 5.** At the end of this page, you've finished the first act of the game and seen how one lesson is built.

Run the game with the play sign, as in [step 3]({{ site.baseurl }}/godot/run-the-game).

## Sign in

1. On the home menu, click **Sign in with your OCS account**.
2. Type the same user ID and password as on this website, and click **Sign in**. **Choose how to play** opens.

Your progress is saved to your OCS account, so you can carry on from another computer.

You can also click **Play locally**. Then nothing leaves your computer, and your OCS account doesn't show what you finished.

## Choose how to play

A **lesson** is one job in the game, like plugging in a monitor. There are 30 of them.

![Choose how to play, with a Start button for Story Mode, IRL, Act 1 and three cards]({{ site.baseurl }}/images/projects/godot/choose-how-to-play.jpg)

| Card | What it's for |
| --- | --- |
| **Story Mode** | The lessons in order, one after another. **Start here** |
| **Free Play** | Pick any lesson you like, in any order. It also has three extra building challenges |
| **Open World** | No lesson at all. You get a desk and every part, and build what you want |

Story Mode has two chapters. **IRL** is about real things you can touch, like PCs and cables. **Cloud** goes inside the internet.

Each group of lessons has a guide on this website, with what you do and why it matters. The cards on the [OCS VR page]({{ site.baseurl }}/vrexperience/) lead to them.

**On a Quest** it's the same game with the same lessons, but you pick parts up with the controllers instead of the mouse. We haven't tested it on a real headset yet, so use your computer for now.

## Play IRL, Act 1

Click **Start** beside "New here? Start with Story Mode, IRL, Act 1." If you've played before, open **Story Mode**, then **IRL**.

Act 1 is **Set up a pre-built PC**, and it has four lessons:

| Lesson | What you do | The idea behind it |
| --- | --- | --- |
| Unbox the PC | Put the tower, monitor, keyboard and mouse on the desk | Which parts are input and which are output |
| Connect the monitor, keyboard and mouse | Plug in HDMI and USB | What each port carries |
| Plug in power and watch it boot | Connect power, wall plug last, and press the button | What a PC does between the button and the desktop |
| Connect to the network | Run an Ethernet cable to the router | How a PC reaches other computers |

- **To move a part,** press on it, drag it to its place and let go.
- **Stuck?** Press **H** or click **I'm stuck**. Hints are free.
- **To leave a lesson,** press **Esc**.

## See how a lesson is built

You just played `unbox.tscn`. Now look inside it.

1. Stop the game and go back to the editor.
2. Open `scenes/setup_pc/unbox.tscn`. The **Scene** panel lists everything on the desk: the tower, the monitor, and a spot for each one.
3. Open `data/modules.json` and search for `Desk/TowerSpot`. Under it is the `hint` you get when you put the wrong part on the tower's spot.
4. Change that hint and save the file. Run the scene again and drop the **keyboard** on the spot marked **Tower**. Your words come up.
5. To put it back, undo your change and save again.

Every lesson works this way: a scene for what you see, and a part of that file for the words, the hints and the points.

## Check yourself

1. You want to practice one lesson again without playing the ones before it. Which card do you choose?
2. Which two devices in Act 1 are input devices?
3. Where would you change the words in a hint: a `.tscn` file, a `.gd` file or `modules.json`?

<details>
<summary>Answers</summary>
<ol>
<li>Free Play.</li>
<li>The keyboard and the mouse. They send information into the computer.</li>
<li><code>modules.json</code>.</li>
</ol>
</details>

**Next:** [Hello World in Godot]({{ site.baseurl }}/godot/hello-world)
