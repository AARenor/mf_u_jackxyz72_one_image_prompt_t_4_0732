# One image prompt

[![make.fun · u-jackxyz72-one-image-prompt-that-always-works-5bffd438](https://make.fun/badge/u-jackxyz72-one-image-prompt-that-always-works-5bffd438.svg)](https://make.fun/bounty/u-jackxyz72-one-image-prompt-that-always-works-5bffd438)
[![rank](https://make.fun/badge/u-jackxyz72-one-image-prompt-that-always-works-5bffd438/AARenor/mf_u_jackxyz72_one_image_prompt_t_4_0732/rank.svg)](https://make.fun/bounty/u-jackxyz72-one-image-prompt-that-always-works-5bffd438/leaderboard)
[![reward](https://make.fun/badge/u-jackxyz72-one-image-prompt-that-always-works-5bffd438/AARenor/mf_u_jackxyz72_one_image_prompt_t_4_0732/reward.svg)](https://make.fun/bounty/u-jackxyz72-one-image-prompt-that-always-works-5bffd438)

## Run

From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`OUTPUT_DIR` is also accepted when `MAKEFUN_OUTPUT_DIR` is not set. If neither variable is set, the program uses `/output`.

The program creates the destination directory and writes `entry.txt`; with the command above, the result is `out/entry.txt`. It prints the character count to stderr.

The file contains UTF-8 bytes and has no final newline. The entry is 96 characters (96 bytes for this ASCII text), within the required 1–280 character range.
