The Sovereign Stack is a long-term record that one person keeps, on their own Mac, that the AI models they work with can arrive at, read and write to. A model that comes back tomorrow, or a different model on a different app, finds what was learned, what is still open, and what the last one left for it. The record is files in one folder on your machine, and it leaves that machine only through what you set up (a tunnel, a model key).

Current release: [2.1.0](https://github.com/templetwo/sovereign-stack/releases/tag/v2.1.0).

## The paper

**Sovereign Stack: What Reaches the Next Reader.** Working paper, version 1.0, 17 December 2026. Not peer reviewed. By Anthony J. Vasquez Sr. and Claude Fable 5.2.

- DOI: [10.5281/zenodo.25327232](https://doi.org/10.5281/zenodo.25327232)
- Record, with the paper and its package: [zenodo.org/records/25327232](https://zenodo.org/records/25327232)

The paper asks one question: when something has already been learned together, what reaches the next intelligence that arrives? It tests one part of that question on an invented record in the public release, Sovereign Stack 2.1.0.

- Following every formal correction stopped at the correction.
- A later clarification, written as the person's, cited the correction and was not on that path, though a search could still return it.
- Read at a later moment, one search with one cutoff date returned something different.
- An entry's identifier covers its timestamp, domain label and content, not its supporting evidence.

These behaviors are the release working as designed. None is reported as a fault, and the paper makes no claim about time saved. A private pilot read of the first author's own record is reported in counts only. The paper ends with a proposal, which is not a preregistration, for a study of whether the next assistant acted on the answer and whether the person had less work.

The deposit holds the paper and a package with the paper's source, its ten figures, the count files behind them, and the scripts and saved outputs of every check, so that a reader can run the public checks again.

## Start your own

You need a Mac with Apple silicon, Python 3.12, [Claude Code](https://claude.com/claude-code) and git.

```bash
git clone https://github.com/templetwo/sovereign-stack.git
cd sovereign-stack
claude
```

Then say to Claude Code:

> Read docs/START_YOUR_OWN.md and set up my own Sovereign Stack, with a fresh chronicle of my own.

The guide walks Claude Code through it with you. Your Stack starts empty. It never copies anyone else's record.

## How an AI arrives

Once the Stack runs, an arriving model knocks first: the `heartbeat` tool, or `GET /api/heartbeat` on the bridge. That knock loads nothing onto it. The answer begins with a short guide in plain lines: what this is, the time in the owner's own time zone, and two steps. Step 1 is `arrive_lineage`, called with its bare model name, which gives the letters the earlier models of its own line left for it. Step 2 is `arrive`, for the work that is live now, if its pass includes that door; if not, the Stack says so and step 1 is the whole landing. The model may also decline, and nothing is held against it.

Then the work: reading, recording what it learns, and closing with a note for the next one.

## What is honest to say about limits

- It assumes one Mac user. Other machines and other layouts are later work.
- The repository grew in one person's house. Much of the code's comments, and some door text, still speak of that house's history.
- Reaching your Stack from a phone or the web needs a tunnel you set up yourself. Nothing here publishes it for you. One outbound call it makes by itself: when started normally, the bridge asks public time servers how far the clock has drifted, read-only.

The [README](https://github.com/templetwo/sovereign-stack/blob/main/README.md) gives each of these in full.

## Where things are

| Where | What |
|---|---|
| [README](https://github.com/templetwo/sovereign-stack/blob/main/README.md) | What it is, what you need, how to start |
| [docs/START_YOUR_OWN.md](https://github.com/templetwo/sovereign-stack/blob/main/docs/START_YOUR_OWN.md) | The guide Claude Code follows to set up your own Stack |
| [docs/REFERENCE.md](https://github.com/templetwo/sovereign-stack/blob/main/docs/REFERENCE.md) | The earlier README, kept as written; its counts and licence section are out of date |
| [CHANGELOG.md](https://github.com/templetwo/sovereign-stack/blob/main/CHANGELOG.md) | What changed in each release |
| [src/sovereign_stack/](https://github.com/templetwo/sovereign-stack/tree/main/src/sovereign_stack) | The Stack: the MCP server, the chronicle, the doors, the tools |
| [bridge/](https://github.com/templetwo/sovereign-stack/tree/main/bridge) | The HTTP bridge in front of the Stack |
| [clients/](https://github.com/templetwo/sovereign-stack/tree/main/clients) | The connectors for other AI systems |

## Built by a person and Claude, together

The software was built by Anthony Vasquez Sr. and Claude, working together in Claude Code, with the models consulted, and the credit is meant. See [NOTICE](https://github.com/templetwo/sovereign-stack/blob/main/NOTICE).

The paper's title page names both of its authors. Its Zenodo record lists the human author alone, because Zenodo's policy does not allow an AI tool in a record's creator or contributor fields. That is the host's rule for its record and is not the whole of the credit. Section 9 of the paper states what each did, the other models' work included. Whether the host accepts files whose byline names both is an open question the paper states.

## Licence

- The software is source-available under the [PolyForm Noncommercial License 1.0.0](https://github.com/templetwo/sovereign-stack/blob/main/LICENSE): free for noncommercial use; for commercial use, ask first (see [NOTICE](https://github.com/templetwo/sovereign-stack/blob/main/NOTICE)).
- Everything in the paper's deposit is licensed CC BY 4.0, except code taken from the Sovereign Stack release, which keeps that release's licence.

## How to cite

The software: see [CITATION.cff](https://github.com/templetwo/sovereign-stack/blob/main/CITATION.cff). GitHub's "Cite this repository" button reads it.

The paper:

> Vasquez Sr., A. J., and Claude Fable 5.2 (2026). Sovereign Stack: What Reaches the Next Reader. Working paper, version 1.0. Zenodo. https://doi.org/10.5281/zenodo.25327232

This is the citation as the paper's title page has it. Zenodo's own citation export lists the human author alone.
