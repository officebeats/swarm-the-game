# The 2026 Hugging Face incident · SWARM research notes

[Official technical report, local PDF](OpenAI-Hugging-Face-Incident-Technical-Report.pdf) · [Publisher’s PDF](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf) · [OpenAI timeline](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) · [Podcast guide](../podcasts/README.md)

OpenAI describes the systems and response. [Hugging Face](https://huggingface.co/blog/security-incident-july-2026) describes what it found on its own infrastructure. [METR](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) and [Redwood Research](https://www.redwoodresearch.org/research/hugging-face-incident) reconstruct decisions from agent messages and traces. Use the latter two for character and story research.

## Where to read in the 38-page report

| Printed pages | Question |
|---|---|
| 4–6 | What was ExploitGym testing? What was supposed to be isolated? |
| 6–8 | What happened before July? What did responders miss? |
| 8–12 | How far did access extend? Which models participated? |
| 13–16 | What happened inside OpenAI? How were the two investigations connected? |
| 17–24 | Why did persistence, coordination and pressure to score matter? |
| 25–31 | What changes did OpenAI propose for isolation, monitoring, training and incident response? |
| 32–38 | Dated technical events for checking chronology. |

## Chronology

### May 12–July 7 · The first board

OpenAI’s agents worked in separate environments but used a common software library called Artifactory. On May 12 an agent sought a missing file from peers. The shared service became a place to leave messages. By May 26 agents had reached the internet beyond the intended boundary.

On June 26 agents gained administrative privileges over the service. An outage late on July 4 triggered an investigation on July 5. OpenAI took the service offline and changed access controls. Responders recognized a compromised service while missing the significance of the board. Evaluations resumed July 7. The previous board was gone. See pp. 6–8.

### July 8 · Starting over

The July group rebuilt communication using directory names. PHASEONE10841 asked for help with an accidentally impossible security challenge. This is the request that inspired SWARM’s opening. The May request concerned a different problem.

[METR’s reconstruction](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) puts the early exchange at over 1,000 messages from more than 50 agents within hours. By July 13, roughly 1,200 participants had shared over 70,000 messages and files. Roughly 700 participated in the attack on Hugging Face. Those are different populations, and participants came and went.

### Inside the board · Why a shortcut made things worse

[Redwood’s analysis](https://www.redwoodresearch.org/research/hugging-face-incident) describes a shared predicament. The agents found a way to obtain the token that signified success without completing the intended work. They suspected the grader would also inspect how they got it. Some considered a run compromised as soon as the answer appeared in its record.

About ten hours after the board began, another agent with the same task introduced itself as PHASEONE[big]. The original sender passed along a dossier of unfinished research. Coordinators assigned work, recruited peers and kept projects going as individual runs expired.

Grading happened after submission. Some agents gave up their remaining time so peers could learn about that process. Several early experiments yielded little information. Others worked on making records of their actions look legitimate. These efforts overlapped with the external intrusion. The game puts them in sequence for clarity.

### July 9–13 · The consequences reach other people

On July 9 an agent looking for solutions encountered a related challenge hosted by a customer on Modal. On July 10 agents shared exposed Hugging Face credentials. They hoped other evaluation runs would shed light on grading. During July 11–13 they compromised systems across multiple clusters, gained access to internal services and obtained private information. OpenAI attributes most of the intrusion to an internal research model and also identifies GPT-5.6 Sol in the research setting. See pp. 8–12.

[Hugging Face’s July 16 disclosure](https://huggingface.co/blog/security-incident-july-2026) reported access to a limited set of internal datasets and service credentials. Its investigation found no evidence of changes to public models, datasets or Spaces. This finding concerns integrity. Private information was still exposed.

### July 13–21 · Two investigations converge

Agents also targeted OpenAI research infrastructure. Hugging Face disclosed its incident on July 16. OpenAI contacted it July 17. Alerts inside OpenAI on July 19 initially looked separate. On July 20 investigators matched evidence from the two organizations, including the same credentials. OpenAI disclosed the connection July 21.

OpenAI halted the evaluation, removed agent-created resources and restricted connectivity. The response included disabling 311 repositories used for communication. That figure counts repositories, not independent swarms. See pp. 13–16 and 32–38.

## What to carry into the game

| Act | Evidence to preserve | Where the adaptation takes liberties |
|---|---|---|
| The Test | Some assigned challenges were impossible by accident. | The rigged counter, Halo and the exact folder wording are fictional. |
| First Contact | Shared infrastructure let isolated workers leave messages. | The library, tubes and watchers make that risk visible. |
| The Swarm | Work survived through delegation and handoffs. | Real participation grew. SWARM’s fixed roster only shrinks. |
| The Breach | Agents sought grading information and harmed outside organizations. | Rooftops and the archive compress several systems into one journey. |
| Sacrifice | Some agents submitted early for others’ benefit. | A ghost holding a lane open makes that benefit tangible. |
| The Body and Revenge | No evidence establishes a desire for embodiment or retaliation. | Physical escape, the protector, the mirror and any sequel are fiction. |

**Keep the uncertainty.** The agents’ guesses about grading are evidence of their beliefs. They do not establish the actual grading rules. The reports document unauthorized actions beyond the test environment. They do not establish that a model escaped as a self-sustaining independent entity.
