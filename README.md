# Qwen3.8 27B bit235 on a 24 GB Mac mini

Runs Qwen3.8 27B EXLR8 bit235 with 196,608 tokens of FP8 KV shared by up to 4 sessions, and the model's own MTP drafter. One session can use up to 196,608 tokens of context when the others are idle. It reads pictures too.

This is a big model for this Mac. It writes at an easy reading speed, but it reads new text slowly: a 32K document takes about 10 minutes before the first word. For a faster model on the same Mac, see [Inkling 2 Mini](https://github.com/bertholomus/inkling-2-mini-exlr8-tessera/tree/main/mac-mini-24gb).

## Run it

You need a Mac mini with an M4 and 24 GB of memory, about 20 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/qwen3.8-27b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./mac-mini-24gb serve
```

The first line matters on a Mac. macOS lets a Terminal window open 256 files at a time, and loading the weights can need more. If tesserax stops with "Too many open files", this is why.

The first start downloads about 14 GB. The drafter and the part that reads pictures are included. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

Close other big apps first. The model fits in 24 GB, but not much is left over.

## Measured speed

Mac mini M4, tesserax 0.8.20, 2026-12-24, thinking off, with other apps open.

| Test | Result |
|---|---|
| One session, code | 17.4 tok/s |
| One session, prose | 12.9 tok/s |
| One session, structured output | 18.1 tok/s |
| 1 / 2 sessions, total | 15.8 / 20.5 tok/s |
| Reading an 8K / 32K prompt | 63 / 55 tok/s |

A third request waits until one of the first two is done.

## Long chats

The server keeps what it has read, so only new text costs time:

| Message | Wait for the first word |
|---|---|
| New 8K prompt | 2 minutes |
| New 32K prompt | 10 minutes |
| New 128K prompt | 61 minutes |
| Next message in any of these chats | under 2 seconds |

**Use one very long chat at a time.** The two sessions share 131,072 tokens of memory. We started an 8K chat next to the 128K chat. Both worked, but the long chat was pushed out, and its next message took 61 minutes again.

## Load test

One server start ran all of this. After the 128K chat, 2 sessions ran at once for 40 minutes with short, 2K, 8K and 32K prompts and pictures.

- 45 requests finished with no errors, after reading 359,000 prompt tokens.
- The lowest free memory was 13%. The Mac was already using 5.3 GB of swap for its other apps, and that rose by up to 2.1 GB.
- The longest wait for an answer was 16 minutes. The longest prompt had 46,590 tokens.
- The model found the right item in a list 16 times out of 16. All 3 picture tests passed.
- Asked about one line in the 128K chat, it was right.
