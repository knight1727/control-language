# Control language

A small, safe programming language for pumps and motors.

![Tool](report/figures/tool.png)

## Features

- Compiler with clear messages, and a virtual machine
- No loops, so the longest run time is known
- Proves safety rules, or shows how they break

## Results

| Check | Result |
|---|---|
| Programs with a dangerous mistake | 21 of 21 found |
| Random programs, compiled against direct | 1500 of 1500 equal |
| Time per scan | below 0.2 µs on a laptop |

Method and limits: [report](report/report.pdf).

## Run it

Needs Node.js 22 or newer. There are no packages to install.

```
npm start              # http://127.0.0.1:4405
npm test
npm run experiments
```

The proof uses steps of one second. The language is not a standard PLC language.

Developed with AI assistance (Claude).
