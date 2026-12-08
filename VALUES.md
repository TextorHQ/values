# Textor values

Seven values. Each one has the rule, why we hold it, what it looks like in practice, and questions to check work against.

1. [Build in the open](#1-build-in-the-open)
2. [Run it anywhere](#2-run-it-anywhere)
3. [Memory belongs to the people it describes](#3-memory-belongs-to-the-people-it-describes)
4. [Show the evidence](#4-show-the-evidence)
5. [Keep people in charge](#5-keep-people-in-charge)
6. [One thread at a time](#6-one-thread-at-a-time)
7. [Say it plainly](#7-say-it-plainly)

## 1. Build in the open

**The rule:** Open is the default. Code, research and the reasons behind decisions are public unless there is a written reason to close them.

**Why:** We study how agents remember. That work is only worth trusting if others can read it, run it and prove it wrong. Open work also outlives us: what we publish keeps helping after a project ends.

**In practice:**

- New projects start open source. Closing one, or part of one, needs a short note in the repo that says what is closed and why.
- Good reasons to close something: it holds customer data, secrets or security details, or it is the hosted service's own running setup. "It might help a competitor" is not enough on its own.
- Publish research with its methods, data and code, including results that did not work.
- Open the work, not only the code: issues, roadmaps and design notes live in public where they can.

**Check:**

- Could someone outside Textor read this, run it and learn from it?
- If this is closed, is the reason written down where a reader would look for it?

## 2. Run it anywhere

**The rule:** Everything we ship can run three ways: on your own machines, inside your company's environment, or hosted by Textor. The choice belongs to the user, and leaving must always be possible.

**Why:** Memory is close to the core of a person's or a company's work. Nobody should have to hand it to us to use it. We earn money by running it well, not by making it hard to run anywhere else.

**In practice:**

- Design for self-hosting from the first commit: documented setup, sensible defaults, no hidden calls home.
- Enterprise deployment is a first-class target, not a fork: same code, with the settings a company needs.
- The hosted service is the easiest way to run it, not the only way. Features that work hosted should work self-hosted unless there is a clear technical reason.
- Data goes in and out in open formats. Full export is always there, and it is tested.

**Check:**

- Can a person run this without an account with us?
- If a customer leaves tomorrow, can they take everything with them in a day?

## 3. Memory belongs to the people it describes

**The rule:** An agent's memory is held in trust. People can see what is kept about them, know where it came from, and have it truly forgotten when they ask.

**Why:** A system that remembers is only useful if people are willing to let it. That takes more care than a system that forgets everything, and we are building the one that remembers.

**In practice:**

- Keep only what serves the person. More memory is not better memory.
- Every stored memory records where it came from and when, so it can be traced, checked and corrected.
- Forgetting is real: a delete removes the memory and what was built from it, not just a pointer to it.
- People can inspect and edit what an agent holds about them, in plain language.
- Never use one customer's memories to train or improve anything for another without clear, opt-in consent.

**Check:**

- Could the person this memory describes see it, understand it and remove it?
- Do we know the source of every fact the system holds?

## 4. Show the evidence

**The rule:** A claim comes with the evidence for it: the method, the data and a way to run it again. Write it down like a field notebook, as you go.

**Why:** Textor is a research company. Our work is only as strong as the proof behind it, and memory systems are easy to oversell. Numbers anyone can rerun keep us honest.

**In practice:**

- Measure before and after. A change that claims to help comes with the number it moved and how it was measured.
- Report what failed and what is still unknown. A negative result is a result.
- State limits and error bars. Say how big the test was.
- Keep benchmarks, evals and test sets in the open where the data allows, so others can check our scores.
- Record decisions where the work lives: what was chosen, what else was tried, and why.

**Check:**

- Could someone else repeat this result from what we wrote down?
- Does this claim say how sure we are?

## 5. Keep people in charge

**The rule:** Agents do the work. People make the calls that cannot be undone.

**Why:** We build tools for agents, and we work with agents every day. Both only stay useful while people can trust what they did and step in when needed.

**In practice:**

- Agents can do any step a person can review and reverse: a branch, a draft, a pull request, a test run.
- Sending messages, spending money, deleting data, changing production and releasing anything need a person's explicit yes for that action.
- Every action leaves a trail: who or what did it, when, and why.
- When an agent is unsure what a person meant, it picks the most likely reading, says so, and keeps the work reversible.

**Check:**

- Can a person see what happened and undo it?
- Did a person approve each step that cannot be undone?

## 6. One thread at a time

**The rule:** Make progress in small, finished pieces. Each change should leave the work whole and able to bear weight.

**Why:** *Textor* is Latin for "weaver." Cloth is strong because every thread is tied in before the next one starts. Software and research work the same way: small steps you can check beat large ones you have to trust.

**In practice:**

- Break work into steps that each end in a state you can test.
- Finish what you start, or write down where you stopped and why. Don't leave loose ends.
- Prefer doing one thing well to doing several things halfway.
- Remove before you add. Less code and fewer moving parts are easier to keep true.

**Check:**

- Is this change small enough to review in one sitting?
- If we stopped right now, would everything still work?

## 7. Say it plainly

**The rule:** Write so a newcomer can follow. Use short words, active voice, and say exactly what is true.

**Why:** Clear writing is clear thinking made visible. Open work only helps people who can understand it, and plain words leave less room to hide a weak claim.

**In practice:**

- Lead with the point, then the detail.
- Cut any word that does not do work. Avoid jargon where an everyday word will do.
- Name limits and costs as clearly as benefits. No hype.
- Docs are part of the product. A feature is not done until someone new can use it from the docs alone.

**Check:**

- Would someone new to the project understand this on the first read?
- Is every claim here one we can back up?

## When values pull against each other

Protect people first, then the truth, then openness, then pace:

1. **People:** [Memory belongs to the people it describes](#3-memory-belongs-to-the-people-it-describes) and [Keep people in charge](#5-keep-people-in-charge).
2. **Truth:** [Show the evidence](#4-show-the-evidence) and [Say it plainly](#7-say-it-plainly).
3. **Openness:** [Build in the open](#1-build-in-the-open) and [Run it anywhere](#2-run-it-anywhere).
4. **Pace:** [One thread at a time](#6-one-thread-at-a-time).

Openness never outranks the privacy of the people in our data, and speed never outranks a person's right to approve what cannot be undone.

Some examples:

- Open research (1) meets private data (3): publish the method and the code, and keep the data private. Say that you did.
- A fast fix (6) meets measuring it (4): ship the small fix, then measure it before claiming it helped.
- A hosted-only feature (2) meets a deadline: ship it hosted first only with a written plan for self-hosting.
