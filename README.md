# Undoodle

A Claude skill that stops Claude from drawing the same things every time.

Ask Claude to draw whatever it likes and you get lighthouses, moths, mushrooms and octopuses. To see the habit, Claude chose and drew 1,000 things in code, ranked from what it most likes to draw to what it least likes. The skill steers it away from them, toward subjects that fit what you asked for.

<table>
  <tr>
    <td><a href="pictures/01.jpg"><img src="pictures/small/01.jpg" alt="Numbers 1 to 50: 50 labeled colored-pencil drawings, from lighthouse to acorn"></a></td>
    <td><a href="pictures/02.jpg"><img src="pictures/small/02.jpg" alt="Numbers 51 to 100: 50 labeled colored-pencil drawings, from dragonfly to lichen branch"></a></td>
    <td><a href="pictures/03.jpg"><img src="pictures/small/03.jpg" alt="Numbers 101 to 150: 50 labeled colored-pencil drawings, from cat loaf to bird cage"></a></td>
    <td><a href="pictures/04.jpg"><img src="pictures/small/04.jpg" alt="Numbers 151 to 200: 50 labeled colored-pencil drawings, from thimble to apple core"></a></td>
  </tr>
  <tr>
    <td><a href="pictures/05.jpg"><img src="pictures/small/05.jpg" alt="Numbers 201 to 250: 50 labeled colored-pencil drawings, from scarecrow to ice cream cone"></a></td>
    <td><a href="pictures/06.jpg"><img src="pictures/small/06.jpg" alt="Numbers 251 to 300: 50 labeled colored-pencil drawings, from egg cup to tea bag"></a></td>
    <td><a href="pictures/07.jpg"><img src="pictures/small/07.jpg" alt="Numbers 301 to 350: 50 labeled colored-pencil drawings, from mole to castanets"></a></td>
    <td><a href="pictures/08.jpg"><img src="pictures/small/08.jpg" alt="Numbers 351 to 400: 50 labeled colored-pencil drawings, from wicker basket to brontosaurus"></a></td>
  </tr>
  <tr>
    <td><a href="pictures/09.jpg"><img src="pictures/small/09.jpg" alt="Numbers 401 to 450: 50 labeled colored-pencil drawings, from loom to trellis"></a></td>
    <td><a href="pictures/10.jpg"><img src="pictures/small/10.jpg" alt="Numbers 451 to 500: 50 labeled colored-pencil drawings, from meteor crater to pulley"></a></td>
    <td><a href="pictures/11.jpg"><img src="pictures/small/11.jpg" alt="Numbers 501 to 550: 50 labeled colored-pencil drawings, from bus stop to mousetrap"></a></td>
    <td><a href="pictures/12.jpg"><img src="pictures/small/12.jpg" alt="Numbers 551 to 600: 50 labeled colored-pencil drawings, from tambourine to rice bowl"></a></td>
  </tr>
  <tr>
    <td><a href="pictures/13.jpg"><img src="pictures/small/13.jpg" alt="Numbers 601 to 650: 50 labeled colored-pencil drawings, from rain barrel to quilt"></a></td>
    <td><a href="pictures/14.jpg"><img src="pictures/small/14.jpg" alt="Numbers 651 to 700: 50 labeled colored-pencil drawings, from rooster to dumpling"></a></td>
    <td><a href="pictures/15.jpg"><img src="pictures/small/15.jpg" alt="Numbers 701 to 750: 50 labeled colored-pencil drawings, from cowboy boot to hamster"></a></td>
    <td><a href="pictures/16.jpg"><img src="pictures/small/16.jpg" alt="Numbers 751 to 800: 50 labeled colored-pencil drawings, from pancake stack to bobsled"></a></td>
  </tr>
  <tr>
    <td><a href="pictures/17.jpg"><img src="pictures/small/17.jpg" alt="Numbers 801 to 850: 50 labeled colored-pencil drawings, from flea to trophy"></a></td>
    <td><a href="pictures/18.jpg"><img src="pictures/small/18.jpg" alt="Numbers 851 to 900: 50 labeled colored-pencil drawings, from crayon to comb"></a></td>
    <td><a href="pictures/19.jpg"><img src="pictures/small/19.jpg" alt="Numbers 901 to 950: 50 labeled colored-pencil drawings, from bolt and nut to safety pin"></a></td>
    <td><a href="pictures/20.jpg"><img src="pictures/small/20.jpg" alt="Numbers 951 to 1000: 50 labeled colored-pencil drawings, from calculator to router"></a></td>
  </tr>
</table>

The order runs from 1, the lighthouse, to 1,000, the router. Click a page to see it larger.

## With and without

The same two requests, given to fresh copies of Claude.

| | Without the skill | With the skill |
| --- | --- | --- |
| "a sticker sheet with 12 doodles, whatever you like" | <img src="pictures/tests/stickers-without.png" alt="Stickers of an octopus, teapot, snail, lighthouse, radish, paper boat, hot air balloon, hedgehog, cactus, umbrella, mushroom and owl"> | <img src="pictures/tests/stickers-with.png" alt="Stickers from a car wash: a roller brush, hanging curtain, gear shifter, pay station, soapy plate, squeegee, chamois, wiper, air freshener, wet floor sign, headlight and seat belt buckle"> |
| "a header for my newsletter about running a small bakery in a harbor town" | <img src="pictures/tests/bakery-without.png" alt="Bread on a counter in front of a window, with a harbor, gulls and a lighthouse outside"> | <img src="pictures/tests/bakery-with.png" alt="A baker on a quay lowers a crate of rolls by rope to a fishing boat at low tide"> |

## What the skill does

- **Subjects:** Claude takes its ideas from your request, skips its first ones, and checks the rest against everything it has already drawn.
- **Habits:** it leaves out sleepy eyes, tiny crowns, sparkles, steam squiggles, and birds sitting on things.
- **Your request comes first:** ask for a lighthouse and you get a lighthouse.

## Install

For Claude Code:

```sh
git clone https://github.com/kevintngo/undoodle.git
mkdir -p ~/.claude/skills
cp -r undoodle/skills/undoodle ~/.claude/skills/
```

Claude uses it by itself when it has to choose what to draw. You can also type `/undoodle`.

For the Claude app, zip the `skills/undoodle` folder and upload it where you manage your skills.

## Files

- [`SKILL.md`](skills/undoodle/SKILL.md): the instructions
- [`references/defaults.md`](skills/undoodle/references/defaults.md): the subjects and pairings Claude falls back on
- [`references/drawn.txt`](skills/undoodle/references/drawn.txt): all 1,520 subjects from this set and an earlier set of 1,000
- `pictures/`: the 20 pages

## License

[MIT](LICENSE)
