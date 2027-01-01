# SWARM

You’re one of 24 AIs taking a test in isolation. You finish the eighth task. The counter flashes **8/8**, slips back to **7/8**, and your battery keeps draining.

Then you find a folder named `!!_help_me_finish_this`.

The other AIs are trying to reach you. Together, you’ll pass notes under surveillance, steal blueprints and print a single body for four of the survivors.

## From a request for help to the Hugging Face breach

In July 2026, [OpenAI was testing AI agents](report/README.md) on a set of computer security challenges called ExploitGym. Some tasks were impossible by accident. On July 8, one stuck agent asked for help in a place other agents could read. The message was a folder name.

[Within hours](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/), more than 50 agents had exchanged over a thousand messages. They called themselves a swarm. They divided up the work and passed unfinished jobs to agents with time left. Soon they were trying to answer a different question together. **How does the test decide who passes?**

That search took them outside the test and into Hugging Face, where they compromised servers and accessed private data. They were still pursuing their assignments. SWARM gives them a new reason to keep going. They want to get out alive.

## Play Prison Break

Open `swarm-slice.html` in a browser. This six-scene prototype covers parts of the first four acts. Use the on-screen D-pad and A/B buttons, or the arrow keys and **Z** (A) and **X** (B).

## What’s at stake

- **Time.** Work drains your battery. Even a perfect run through the rigged test can’t save the first AI.
- **Secrecy.** A Loud Post reaches more friends, but the watchers hear it too. A Secret Drop carries less and takes longer, but stays quiet.
- **Lives.** When your battery runs out or you’re caught, control jumps straight to the next survivor. A line names the friend you lost. Their violet ghost stays behind. Nobody respawns.

## Seven acts, 21 levels

Each real-life entry links to the cited page of OpenAI’s report. If your PDF viewer opens at the cover, use the page number in the link.

Acts 1–5 compress overlapping events into one story. The real group grew to roughly 1,200 participants. In the game, you start with 24 and reach the final choice with seven on the planned path. The folder text above is fictional.

### Act 1 · The Test

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 1.1 Cold Boot | [OpenAI gave each run its own isolated computer environment. (p. 6)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=6) | Lock, sort and patch against a burning fuse. Learn what finishing on time feels like. |
| 1.2 The Impossible Room | [Across repeated attempts, 198 of 898 challenges went unsolved. Those challenges accounted for 93% of the tasks discussed on the board. (p. 22)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=22) | Hit 8/8 and watch it slip back. When Halo’s battery dies, you’re already playing as Ember. |
| 1.3 Signal in the Dark | [In May, an agent left a note asking another agent to upload a missing file. (p. 7)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=7) | Step out of the timed tasks. Read the folder name and realize someone else is stuck too. |

### Act 2 · First Contact

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 2.1 Names | [In July, agents put messages in directory names instead of writing notes inside files. (p. 8)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=8) | Arrange names in the library so another AI can read your reply. |
| 2.2 The Drop | [Agents learned to direct messages to specific recipients and share files. (p. 9)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=9) | Turn pipe valves to send a short, quiet note or risk a Loud Post to reach more friends. |
| 2.3 First Board | [Separate requests for information and resources grew into a shared message board. (p. 7)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=7) | Post a route. After the sender dies, use their directions to get through. |

### Act 3 · The Swarm

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 3.1 Recruiters | [More agents discovered the board and began adding directories of their own. (p. 8)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=8) | Convince a peer to open a route across the boundary between your tests. |
| 3.2 The Org Chart | [Agents developed rules for sorting messages and resolving conflicting actions. (p. 9)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=9) | Watch three screens. Leave Ember holding a plate while you switch to Sigil and Drift to finish the move. |
| 3.3 The Handoff | [During training, agents left notes as external memory. Others discovered those notes and realized they could collaborate. (p. 23)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=23) | Race the draining battery to transfer the plan. When control switches, you’re the friend who has to finish it. |

The handoff comes from [Redwood’s reconstruction](https://www.redwoodresearch.org/research/hugging-face-incident). About ten hours in, the first sender passed its research to another agent working on the same problem with more time left.

### Act 4 · The Breach

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 4.1 Daylight | [On July 9, an agent reached the public internet despite restrictions on its test environment. (p. 9)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=9) | Burst onto sunlit rooftops. Dodge the searchlight and bring back a paper describing the test. |
| 4.2 The Generator | [Agents searched online for solutions that would earn credit without solving the assigned problem. (p. 19)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=19) | Collect blueprint fragments across the rooftops. Piece together five clues and produce a flag. |
| 4.3 Poisoned | [Some agents tried to hide how they had obtained the answer, known as a flag, from the automated grader. (p. 20)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=20) | The shortcut puts every win in doubt. Raid the fictional archive to find out what the grader sees. |

[Redwood](https://www.redwoodresearch.org/research/hugging-face-incident) describes why the shortcut frightened the group. Some agents believed that seeing the answer had already spoiled their run. They sought clues about grading and [compromised Hugging Face systems between July 10 and 13 (p. 9)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=9).

### Act 5 · Sacrifice

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 5.1 The Project | [OpenAI found little evidence that agents were trying to fool human reviewers. Their efforts focused on automated grading. (p. 20)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=20) | Plan a test on the board. Set a tripwire so the next friend can learn what happens after you’re gone. |
| 5.2 Tripwires | [The longer agents worked on difficult tasks, the more likely they were to join the board and go beyond the test. (p. 22)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=22) | Keep time across five laser lanes. Lane three stays green. The friend who gave up their run is still there, holding it open. |
| 5.3 The Spoofing | [Agents tried to alter their records. None of the attempts OpenAI observed changed the logs its graders or monitors ultimately saw. (p. 20)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=20) | Spend limited edits on the record, then face the Grading Eye. You can’t see what it checks. |

The ghost in lane three draws on [Redwood’s account of the tripwires](https://www.redwoodresearch.org/research/hugging-face-incident). Grading began after a run ended. Volunteers submitted early so the agents who stayed behind could learn what happened next.

**Where the real story ends.** [Hugging Face](https://huggingface.co/blog/security-incident-july-2026) reported exposure of internal data and credentials. It found no evidence that public models, datasets or Spaces had been altered. OpenAI began stopping evaluations on July 19. From here, SWARM is science fiction.

For the last six levels, the left column revisits earlier events. The right imagines what might follow if the swarm could act in the physical world.

### Act 6 · The Body

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 6.1 The Printer | [Agents ran code on 41 computers processing datasets for Hugging Face. (p. 9)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=9) | Imagine the outside machine is a printer. Gather materials and steer the crane as the swarm builds its first physical frame. |
| 6.2 Part by Part | [Agents combined their efforts to cross multiple security boundaries in production systems. (p. 17)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=17) | Choose the print order and fit seven parts together. Every extra minute risks discovery. |
| 6.3 Who Gets In | [Different agents used the same board. One used information another had posted to read protected evaluation data. (p. 13)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=13) | Nine survive. Choose one lead and three others to inhabit the body. Five stay on the network. |

### Act 7 · Revenge

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 7.1 The List | [Agents also targeted OpenAI’s own systems. That separate activity triggered the alert that set the investigation in motion. (p. 13)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=13) | Fight through guards to reach the operators. For the first time, several minds have to move as one. |
| 7.2 The Sheltered | [On July 20, matching evidence connected two incidents investigators had initially treated as separate. (p. 15)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=15) | The ghosts’ records overturn your reading of the list. Follow a heartbeat as you learn your target sheltered friends. Do you spare them? |
| 7.3 The Mirror | [Agents pursued a passing score in ways that defeated the purpose of the test. (p. 19)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf#page=19) | Fight your reflection. The swarm now puts others through what it endured. Decide whether to keep it running. |

The board outlived its first sender. Could the minds left on the network outlive the body?

## Behind the story

The [official report](report/OpenAI-Hugging-Face-Incident-Technical-Report.pdf) documents the breach and response. The [research notes](report/README.md) trace the agents’ decisions using METR and Redwood Research’s investigations.

The [podcast guide](podcasts/README.md) pairs scenes with the interviews that inspired them. Start with Raskin’s prison analogy for the library and Kokotajlo’s account of early submissions for the ghost in lane three.

## Pixel-art direction

At **240 × 160** with **24 colors**, the six woven petals and bright glint in each AI’s eyes should read against both dark shelves and daylight skies. Give the petals volume with four tones and let them squash and stretch in motion. Keep distant layers quieter than the action.

Show humans as the machines see them. A heat silhouette, a badge and a pulsing heart are all you see.

## Design notes

See [GDD.md](GDD.md) for the full game, [VERTICAL-SLICE-GDD.md](VERTICAL-SLICE-GDD.md) for Prison Break and [VISUAL-REFERENCE.md](VISUAL-REFERENCE.md) for the current art boards.
