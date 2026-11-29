---
title: IMPOSSIBLE
author: Atom Moss Studios
theme: midnight
transition: fade
transition_time: 0.24
animation: none
animation_stagger: 0.05
autoplay: true
hold: 2.6
---

@slide layout=title animation=type time=2.4 stagger=0.02

# IMPOSSIBLE

A terminal should not be able to do this.

No browser. No canvas. No video. No slide app.

One Markdown file, one Python process, one very stubborn renderer.

@notes
This show runs itself. Press v at any time to take the controls back.
@qnotes

---

@slide layout=section animation=draw time=1.8 stagger=0.08

## ACT I

# The impossible is a prop

Watch the frame. Every entrance you are about to see is a pure transform on
finished Rich text — no pre-rendered video, no pixel buffer, no cheating.

---

@slide animation=pop time=1.5 stagger=0.07

## What the terminal was told it could never do

@reveal items

- render real LaTeX as a live, cached image
- draw a pie chart out of Braille dots
- fly a PNG across the frame at sixty frames a second
- split the stage into two independent cameras
- type an entire slide while you watch it happen

---

@slide animation=draw time=2.0 stagger=0.09

## A frame is a canvas

@border style=double title="one rendered frame"

| 01 | 02 | 03 | 04 | 05 | 06 | 07 |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| ⇢  | ⇢  | ⇢  | ⇢  | ⇢  | ⇢  | ⇢  |
| ▒  | ▓  | █  | ▓  | ▒  | ░  | ·  |

@qborder

Every glyph knows its colour. Every cell knows its neighbour. That is enough
to build a stage.

---

@slide animation=type time=2.4 stagger=0.01

## This slide is being typed in front of you

```python
while stage.alive:
    frame = renderer.render(slide)
    frame = typewriter(frame, speed="character")
    terminal.paint(frame)
```

Not a status line. Not a one-line gimmick. Every heading, table cell and code
token arrives one character at a time, with a cursor that blinks between beats.

---

@slide animation=slide-right time=1.8 stagger=0.07

## Objects do not appear. They enter.

@reveal items

- a heading arrives from the left
- a chart rises from below the fold
- an image flies in from the right
- a formula blooms from the centre

unchanged objects stay exactly where they are — the stage never jumps.

---

@slide animation=rise time=1.9 stagger=0.06

## Charts rise from below the fold

@chart type=bar title="Render cost" caption="milliseconds per frame — lower is better"

| Effect       | Build | Paint |
|:-------------|------:|------:|
| typewriter   | 4     | 6     |
| slide-in     | 5     | 7     |
| draw         | 6     | 9     |
| spark        | 11    | 14    |

Eighth-block bars, cubic easing, and a per-row cascade. No image protocol
needed.

---

@slide animation=grow time=2.1 stagger=0.07

## A pie chart blooms from the centre

@chart type=pie title="Where the time goes" caption="a complete 100x30 frame"

| Stage        | Share |
|:-------------|------:|
| typesetting  | 42    |
| rasterising  | 28    |
| composition  | 18    |
| painting     | 12    |

Braille rings expand outward like a camera pushing in. The centre moves first;
the edges settle last.

---

@slide animation=draw time=2.2 stagger=0.05

## Mathematics, revealed stroke by stroke

@eq style=double title="The transform" number=1

$$
\hat{f}(\xi)=\int_{-\infty}^{\infty} f(t)\,e^{-2\pi i\xi t}\,dt
$$

With Tectonic and Kitty graphics this is a real LaTeX image. Here it is the
built-in Unicode typesetter — same frame, same animation, same gasp.

---

@slide animation=spark time=2.0 stagger=0.06

## A table, cell by cell

@table style=double lines=true title="Terminals are renderers" caption="every cell is addressable"

| Layer      | Glyphs | Colour | Motion |
|:-----------|:------:|:------:|:------:|
| text       | ✓      | ✓      | ✓      |
| borders    | ✓      | ✓      | ✓      |
| braille    | ✓      | ✓      | ✓      |
| Kitty PNG  | —      | ✓      | ✓      |

The spark order is deterministic. Replay the show and every cell pops in the
same sequence.

---

@slide animation=slide-right time=1.9 stagger=0.04

## Images fly in from the right

@image assets/demo.png width=42 caption="a real PNG, placed inside the text frame"

In a Kitty terminal the placement itself travels with the frame. Everywhere
else the proportional placeholder box moves instead. Same deck, same syntax.

---

@slide animation=pop time=1.7 stagger=0.06

## Columns that snap into place

@columns 2

### Left stage

- easing with a slight overshoot
- the frame settles like a spring
- headings travel with their blocks

### Right stage

- reveal builds work inside columns
- images can sit beside prose
- the layout is still pure Markdown

@qcolumns

---

@slide layout=title animation=fade time=1.8 hold=3.6

# INTERMISSION

Still plain text. Still one file.

Somebody is about to ask how this is possible.

---

@slide animation=drop time=1.7 stagger=0.05

## Two cameras, one terminal

Press `c` to split the stage. `tab` switches panes; `x` swaps them. Each pane
keeps its own scroll position and reveal step.

| Key     | Action                       |
|:--------|:-----------------------------|
| `c`     | open or close compare view   |
| `tab`   | focus the other pane         |
| `x`     | swap panes                   |
| `v`     | hand the show back to you    |

Start anywhere with `proscenium impossible.md --compare 5 9`.

---

@slide animation=spark time=2.3 stagger=0.08

## The stage itself is a signal

```text
▁▁▁▂▃▄▅▆▇███▇▆▅▄▃▂▁▁▁▂▃▄▅▆▇█████▇▆▅▄▃▂▁▁▁▂▃▄▅▆▇███████
▂▄▆█▓▒░  EVERY CELL IS A PIXEL  ░▒▓█▆▄▂▄▆█▓▒░  EVERY PIXEL IS TEXT  ░▒▓█▆▄▂
▁▁▁▂▃▄▅▆▇███▇▆▅▄▃▂▁▁▁▂▃▄▅▆▇█████▇▆▅▄▃▂▁▁▁▂▃▄▅▆▇███████
```

Twelve thousand cells, each one a character you can copy, search and diff.
That is the whole trick.

---

@slide layout=title animation=type time=2.6 hold=4.5

# YOUR TURN

```sh
pip install git+https://github.com/atommossstudios/proscenium.git
proscenium impossible.md
```

The show will run itself. Press `v` to take the controls. Press `?` for every
key. Press `s` for the notes you just watched.

@notes
If you only remember one command: `proscenium impossible.md`. Thank you.
@qnotes
