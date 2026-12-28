# Yong Hwa Hong: Hackathon Portfolio

I'm a medical student who builds AI tools for work where a confident mistake is costly. Most of the projects below share one idea: the AI shows its evidence, something else checks it, and a person decides.

For each main project I say what it does, what I did and where it falls short. Team projects are marked, and I don't claim sole authorship of them.

## At a glance

| Project | Event | Result | Team | Code |
|---|---|---|---|---|
| [FollowUp](#followup) | Algosoup FDE Hackathon, Dec 2026 | Top-3 prize | Solo | [Repository](https://github.com/yonghwa11701-hash/followup-agent) |
| [Knock-on](#knock-on) | Orchestra Hackathon, Dec 2026 | Finalist | 3 people | [Repository](https://github.com/yonghwa11701-hash/knockon) |
| [LungPair](#lungpair) | AgentVerse, Nov 2026 | Submitted | Team | [Repository](https://github.com/yonghwa11701-hash/lungpair-agentverse-2026) · [3D demo](https://yonghwa11701-hash.github.io/lungpair-3d-visual/) |
| [Raise](#raise) | Lovable Buildathon, Oct 2026 | Finalist | Team | Private |
| [Horus](#horus) | Accel AI Hackathon, Oct 2026 | Prototype | 5 people | Private |
| [XRlabs](#xrlabs) | Real-Time Vision Challenge, Oct 2026 | Finalist | Team | Not published · [Organisers' post](https://www.linkedin.com/feed/update/urn:li:ugcPost:7521928490896650241/) |

## FollowUp

**Problem:** a deal team sends a lot of outreach, and replies get lost because nobody remembers whose turn it is.

**What it does:** reads each email thread, works out where the conversation stands, shows the message that supports that, and drafts the next follow-up. A person approves or skips every draft, and the tool sends nothing itself.

**Result:** on the organisers' invented mailbox of 250 threads, it listed 160 actions due that day, 96 of them already overdue.

**What I did:** designed and built it alone. After the event I fixed a fault I had found in testing: the draft checker let £5.75m become $5.75m, and accepted a false claim that a covenant had been signed. It now flags both.

**Limits:** not tested on real email. The checker compares words, not meaning, so a person still has to read each draft.

## Knock-on

**Problem:** when a chemical plant has an incident, the obvious check (which lots failed a lab test) can miss much of what was affected.

**What it does:** one AI agent traces the incident through a graph of plant records, a second checks its evidence, and a person approves the result.

**Result:** in a planted contamination incident, the obvious check found 20 of the 116 affected lots. The agent found all 116 in each of its 10 completed repeat runs, without being given the answer.

**What I did:** led the interface, pitch and submission. My teammates led the agents, evaluation and hosting.

**Limits:** the company and its records are fictional, and the 10 repeat runs cover one incident. In another incident the agent also flagged lots outside the answer key; the repository explains this.

## LungPair

**Problem:** there are thousands of possible cancer drug pairs, and labs can only test a few. In the public NCI-ALMANAC lung data, 172 of 5,228 pairs (3.3%) counted as hits.

**What it does:** ranks which pairs to test next, says how strong the evidence is, and declines to rank pairs when there is too little data. A scientist signs off the final list.

**What I did:** built the AI agent pipeline, its evidence checks and the recorded-run replay, and worked on the documentation and pitch. Teammates built the ranking pipeline, simulator and 3D viewer.

**Limits:** a preclinical research tool based on cell-line data. It is not treatment advice.

I later built a solo version of the agent workflow, [auditable-health-agents](https://github.com/yonghwa11701-hash/auditable-health-agents), with citation checks, human approval and a full run log. It has a [live demo](https://auditable-health-agents-1083517438974.europe-west2.run.app).

## Raise

**What it does:** maps London investors and matches them to a founder's pitch, explaining the fit by sector, funding stage and cheque size.

**What I did:** helped build the prototype, and contributed to the product presentation, pitch materials and demo.

The team project is RaiseLondon, originally hosted by minthantkyaw28.

## Horus

**What it does:** uses consultation transcripts to suggest questions a patient could ask, and writes a plain-language summary. Each AI agent that writes is paired with one that checks its work.

**What I did:** contributed to the agent workflow and interface. I wrote synthetic consultations and clinical test cases, including unclear medication doses and unsupported medical advice, and helped set the acceptance criteria.

**Limits:** a hackathon prototype, not a clinically validated medical product.

## XRlabs

**Result:** finalist, one of seven chosen from 28 participants at the XRlabs Real-Time Vision Challenge, held at the London Institute for Healthcare Engineering on 24 October 2026. The organisers list the finalists in [their LinkedIn post](https://www.linkedin.com/feed/update/urn:li:ugcPost:7521928490896650241/).

**The task:** build a model that tells surgical instruments apart in live video. Finalists were tested on real surgical video and presented to the judges.

**What I did:** worked on the computer vision project with a team, and pitched it with a focus on its clinical relevance.

**Limits:** no challenge data, code, model weights or scores are published here.

[<img src="images/xrlabs-finalists-post.png" alt="LinkedIn post by Oxbridge AI Challenge and Oxbridge AI X about the Real-Time Vision Challenge, naming Yong Hwa Hong among the finalists" width="480">](https://www.linkedin.com/feed/update/urn:li:ugcPost:7521928490896650241/)

## Related solo projects

| Project | What it shows |
|---|---|
| [retinal-oct-finetune](https://github.com/yonghwa11701-hash/retinal-oct-finetune) | Classifying public retinal OCT scans, with the analysis plan fixed before training |
| [retinal-fundus-projects](https://github.com/yonghwa11701-hash/retinal-fundus-projects) | Diabetic retinopathy grading and vessel segmentation on public photographs |
| [bio-analytics-portfolio](https://github.com/yonghwa11701-hash/bio-analytics-portfolio) | Lab statistics, RNA-seq, sequence and microscopy analysis on published and synthetic data |

## Licence

The contents of this repository are released under the [MIT License](LICENSE). The team projects it links to have their own terms.
