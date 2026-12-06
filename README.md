# The World in One Day: Sunday 6 December 2026

Entry for the make.fun bounty
[news-image-20261206](https://make.fun/bounty/news-image-20261206):
sum up 6 December's world news in one image.

The front page names the day and five stories, all first reported on
5-6 December 2026 and verified against wire reporting (AP, Reuters, CNN,
CNBC, Xinhua/CCTV):

- Lead: the U.S. Army executes Fort Hood shooter Nidal Hasan by firing
  squad at Fort Hood, Texas, the first U.S. military execution since 1961
  and the first by firing squad since World War II.
- A truck fire in a Fujian expressway tunnel in China kills 26, most of
  them bus passengers.
- Gunmen attack the Barrick Reko Diq copper and gold mine in Balochistan,
  Pakistan, killing eight hostages and seizing about 30 workers.
- Bitcoin falls below $41,000, its lowest since January 2024 and about
  halved in a month, on fears AI advances could crack encryption.
- Ukraine, the U.S. and Europe declare readiness for peace talks and urge
  Russia to agree a date for a new round.

## Program

`main.ts` (Node 22, standard library only) copies the finished front page,
`entry.png` (1024x1024 PNG, 790,777 bytes), to `/output/entry.png`.
The copy is verified byte for byte and is deterministic: two runs write
identical bytes, with no network, no randomness and no clock.

Run it outside the grader's container with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT. See [LICENSE](LICENSE).
