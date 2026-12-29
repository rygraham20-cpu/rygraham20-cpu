# Riley Graham

**Management Information Systems · University of Montana**

I'm interested in the decisions people make from business data. A question I keep coming back to is how a small change in a spreadsheet can change the story a report tells.

My interests include procurement and supply chain analytics, financial technology, AI, automation and software development. I also enjoy exploring computer hardware and the systems that connect it to everyday work.

## Flagship developer tools

Two Python libraries and command-line tools for checking the evidence behind a successful build. Both use the standard library at runtime. Version 0.1.0 of each passed 17 tests on Linux and Windows in CI.

### [ShardWitness](https://rygraham20-cpu.github.io/shardwitness/) · Test infrastructure

A repeated test can hide an omission. Plan balanced CI jobs from JUnit timings, then check each test against its assigned worker. On a deliberately uneven 20,000-case workload, estimated peak load fell from 45,000 to 15,000 seconds. Planning and reconciliation took a median 0.6175 s. Actual CI speed depends on your suite.

Download the [release wheel](https://github.com/rygraham20-cpu/shardwitness/releases/download/shardwitness-v0.1.0/shardwitness-0.1.0-py3-none-any.whl), then run `python -m pip install shardwitness-0.1.0-py3-none-any.whl` and run `shardwitness --help`.

[Source](https://github.com/rygraham20-cpu/shardwitness) · [Release](https://github.com/rygraham20-cpu/shardwitness/releases/tag/shardwitness-v0.1.0) · [Interactive demo and guide](https://rygraham20-cpu.github.io/shardwitness/) · [Starter issue](https://github.com/rygraham20-cpu/shardwitness/issues/1)

### [WheelGauge](https://rygraham20-cpu.github.io/wheelgauge/) · Release engineering

Check Python wheels before release. Compare installed modules, data, typing files and command targets across platforms without loading native code. On eight synthetic builds, raw filename comparison counted 140,001 absent file and build pairs in 0.2729 s. Normalization isolated the single missing resource in 0.4010 s.

Download the [release wheel](https://github.com/rygraham20-cpu/wheelgauge/releases/download/wheelgauge-v0.1.0/wheelgauge-0.1.0-py3-none-any.whl), then run `python -m pip install wheelgauge-0.1.0-py3-none-any.whl` and run `wheelgauge --help`.

[Source](https://github.com/rygraham20-cpu/wheelgauge) · [Release](https://github.com/rygraham20-cpu/wheelgauge/releases/tag/wheelgauge-v0.1.0) · [Interactive demo and guide](https://rygraham20-cpu.github.io/wheelgauge/) · [Starter issue](https://github.com/rygraham20-cpu/wheelgauge/issues/1)

## Business analytics projects

**[JoinBudget](https://github.com/rygraham20-cpu/joinbudget) · Python, CSV and business analytics**

A local tool for checking how a data merge affects spending totals. In its synthetic example, a duplicate supplier turns four orders worth $290 into six rows totaling $490. The tool reports repeated spending and unmatched orders separately.

[Try the interactive example](https://rygraham20-cpu.github.io/#demo) · [Read the installation guide](https://github.com/rygraham20-cpu/joinbudget#try-it-in-two-minutes)

**[Pack Compare](https://rygraham20-cpu.github.io/pack-compare/) · JavaScript and procurement**

When is a higher price per unit the cheaper choice? Compare two quotes after whole-pack rounding, order minimums and freight, then see how the result changes with demand. [Source and worked example](https://github.com/rygraham20-cpu/rygraham20-cpu.github.io/tree/main/pack-compare)

## What I'm exploring

- How can analysts catch duplicate supplier records before they inflate a spend report?
- Which parts of an AI-assisted workflow can we check with simple, repeatable tests?
- What makes a tool easy for a new contributor to understand and maintain?

The flagship tools were developed primarily with AI assistance, including implementation, tests and documentation. My aim is to make the examples, tests and limitations of each project easy to inspect.

---

[Portfolio](https://rygraham20-cpu.github.io/) · [JoinBudget releases](https://github.com/rygraham20-cpu/joinbudget/releases) · [Profile license](https://github.com/rygraham20-cpu/rygraham20-cpu/blob/main/LICENSE)
