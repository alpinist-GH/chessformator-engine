# Chessformator chess engine

A UCI chess engine by Vu-Hung Quan. The neural network and a small opening book are inside the program.

This repository distributes **binaries only**; see [Releases](../../releases). No source code is published here.

| Platform | Requirements |
|---|---|
| Windows x86-64 | CPU with AVX2; AVX-512 is used when present |
| Linux x86-64 | CPU with AVX2; AVX-512 is used when present; glibc 2.34 or later (tested on Ubuntu 24.04 only) |
| macOS, Apple silicon | macOS 11 or later (tested on macOS 27 only); not notarised |

## Use

Add the program to a chess GUI as a UCI engine. On macOS, after downloading, run
`xattr -d com.apple.quarantine chessformator-macos-arm64`.

Main options: `Threads` (default 1), `Hash` in MB (default 16), `SyzygyPath` (folders separated by `;` on Windows,
`:` elsewhere), `OwnBook` (default off), `MultiPV`, `UCI_Chess960`, `MoveOverhead` in ms.

`MoveOverhead` defaults to 0. For timed games, setting it to about 30 is recommended.

`bench 13` should report 478600 nodes on one thread.

## Origins

The network was trained on Leela Chess Zero training data, Stockfish self-play data and Lichess evaluations, with
static evaluations by the Stockfish 19 network as training targets. Techniques known from Stockfish and other engines
were studied and reimplemented in the search. Details and third-party licences:
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Licence

[MIT](LICENSE). Third-party components keep their own licences.
