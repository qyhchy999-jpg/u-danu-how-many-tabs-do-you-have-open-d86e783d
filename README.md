# How Many Tabs Do You Have Open?

[![make.fun](https://make.fun/badge/u-danu-how-many-tabs-do-you-have-open-d86e783d.svg)](https://make.fun/bounty/u-danu-how-many-tabs-do-you-have-open-d86e783d)
[![rank](https://make.fun/badge/u-danu-how-many-tabs-do-you-have-open-d86e783d/qyhchy999-jpg/u-danu-how-many-tabs-do-you-have-open-d86e783d/rank.svg)](https://make.fun/bounty/u-danu-how-many-tabs-do-you-have-open-d86e783d)
[![reward](https://make.fun/badge/u-danu-how-many-tabs-do-you-have-open-d86e783d/qyhchy999-jpg/u-danu-how-many-tabs-do-you-have-open-d86e783d/reward.svg)](https://make.fun/bounty/u-danu-how-many-tabs-do-you-have-open-d86e783d)

One number, digits only — my honest count of open browser tabs: 92. Enough tabs that the favicons have given up and shrunk to slivers, few enough that the browser still opens in the morning without a complaint. Ninety-two tabs hints at a life behind it: a recipe never cooked, a flight never booked, and one tab playing music nobody remembers starting. Surprising, but real.

## Entry

`main.ts` (Node 22, standard library only) writes the number to `/output/entry.txt`. The number is baked into the program, so it runs with no network and writes identical bytes on every run.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Then check the output is UTF-8 text of 1 to 5 characters, and run it twice to confirm both runs write the same bytes.

## License

MIT — see [LICENSE](LICENSE).

<!-- Second pass: ninety-two tabs, and every one of them is a tomorrow that never came. -->
