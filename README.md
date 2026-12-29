# River Basin Dendrograms

If you draw every stream that flows into the Amazon, it stops looking like a map. It looks like a tree, or like the nerves in a body.

![The Amazon with its tributaries in different colours](docs/amazon-labelled.jpg)

This program draws pictures like that for almost any large river on Earth. The Amazon alone has **744,786** pieces of river in it.

## How it works

**1. The data.** Scientists used satellite height measurements to work out where water flows. The result is a free dataset, HydroRIVERS. Each piece of river only knows a few things: its own number, how much land drains into it, and **which piece it flows into next**.

**2. Find the basin.** "Flows into next" is all you need. I start at the mouth of the river and ask: who flows into this piece? And who flows into *those*? I keep going until nothing is left. In computer science this is walking through a **tree**.

**3. Draw it.** Three things are shown at once:

| What you see | What it means |
|---|---|
| Thickness | How much land drains through here |
| Colour | Which large tributary it belongs to |
| Brightness | How high above the sea it is |

Lines are split into many small pieces so they get thicker smoothly.

**4. Name the rivers.** The dataset has no names. Another one does, but its lines are much rougher and don't match. So I use a vote: walk along a river, take many points, and ask each of them which named river is closest. The name with the most votes wins, and if no name gets enough, the river stays unnamed. For the Amazon, this names 18 tributaries, all of them correctly.

## It's also science

In 1945 Robert Horton noticed that rivers follow a simple rule. Call the smallest streams "order 1". When two of the same order meet, the river becomes the next order. For each step up, there are fewer rivers, and always by about the same factor.

For the Amazon that factor is **4.22**, and the rule fits almost perfectly across all ten orders.

![Horton's rule for the Amazon](docs/horton.jpg)

## Try it yourself

```bash
git clone https://github.com/ralegionc/river-basin-dendrograms
cd river-basin-dendrograms
pip install -r requirements.txt
python render.py amazon
```

The first time, it downloads about 130 MB. Then you'll find the picture in the folder `out`. Here are some more ideas:

```bash
python render.py ganges --color basin --hues coral --tributaries 20
python render.py amazon --color basin --label-rivers
python render.py --all-basins sa --color basin --tributaries 40
python analyse.py amazon
```

The third one draws all of South America. You can also print a poster, for example with `--paper a2 --dpi 300`.

## What it can't do

- **Very small streams are missing.** The satellites don't see them.
- **It shows where water would flow by the shape of the land.** In deserts, some of those rivers are usually dry.
- **If you want to sell prints,** read the licence of the data first.

## Finding your way around the code

| File | What it does |
|---|---|
| `render.py` | The command you type |
| `hydrodendro/topology.py` | Walks through the tree of rivers |
| `hydrodendro/render.py` | Draws the lines |
| `hydrodendro/names.py` | The vote for the names |
| `hydrodendro/horton.py` | Horton's rule |

Start with `topology.py`.

## Want the details?

The [technical write-up](docs/TECHNICAL.md) has all options and colours and explains some odd bugs.
