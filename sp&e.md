The paper presents Flik, a console debugger for Python built on top of PDB, which adds a bounded history buffer, with two back-in-time commands (step_back, back_to) and the possibility to reassign a variable. The motivation is in the setting of RL training, which are admittedly long and hard to debug. The paper argues that developers should be able to go back, change a hyperparameter or value, and resume instead of retraining.
The paper reports on a user study with graduate students and three programs with a bug each, evaluated via a questionnaire. The paper concludes that Flik is useful (RQ1) and effective (RQ3). For RQ2 (are the back-in-time features relevant?) the paper reports no evidence.

Strengths:
- The problem is relevant, and back-in-time debugging is likely a promising direction
- There is a working prototype, and public artifact
- The authors recognize both the RQ2 null result and the missing control group

Weaknesses:

[📝](a) Nothing in Flik is specific to RL. It is a generic and rather minimal
time-travel extension of PDB, with no RL-specific abstractions and/or
visualizations.

[📝](b) The back-in-time mechanism is limited (no causal links), under-specified,
and several of the paper's claims about it are unsupported or wrong.

[📝](c)Although the motivation is long training of RL programs, the 10,000-frame
buffer is likely too small for these applications, and no scalability mechanisms
are provided. The paper reports no performance and/or scalability results.

[📝](d) The user study is rather weak, with loosely formulated research questions.
There is no baseline, no record of which commands participants used, the
tasks are solvable by reading the code, task order is fixed, and times are
self-reported.

[📝](e) Several conclusions appear incorrect as per the reported results:
the usability score is below average, perceived time does not decrease
across tasks, the RQ2 result is null, and the reported percentages do not
agree with each other.

[📝](f)Related work has factual errors and gaps, and the RL background has
technical errors, including a wrong Q-learning update rule.

Addressing all the above would essentially amount to a new paper, so I recommend rejection.
At a minimum, a resubmission would need actual RL-specific features and/or scalable time-travel mechanisms, backed by performance evaluation, and a better designed controlled study.

[📝](a) Given the title and framing of the paper, I was expecting genuinely RL-specific debugging support. Every command in Table 2 (step_back, back_to, variables, args, sticky, setvar) is language-level and domain-agnostic. Flik has no notion of episode, transition, reward, policy, or Q-table. Having these would allow episode/transition stepping, RL-event breakpoints, Q-table/policy/reward views across time, causal queries about the Q-table, etc.

[📝](b) Compared to other back-in-time debuggers, the mechanisms offered by Flick are minimal (step_back, back_to), and in particular do not cover causal link navigation.
Section 4.2 does not give enough detail to judge whether stepping back actually restores the program state. What is the snapshot semantics, precisely? (are f_locals and f_globals deep-copied?) What about external effects? What about the treatment of the program counter? How does back_to reach a line in a function that has already returned? The explanation via `exec` (l.421-425) is unclear.
The claim that execution resumes "from exactly the same state ... even in the face of I/O operations" (l.433-434) appears unsupported.
Also, the claim that concurrency "is not used in RL" (l.428) is incorrect.

[📝](c) Either justify the bounded buffer or adopt a scalable scheme such as snapshot+replay, or trace summarization. The introduction motivates Flik by training that takes "hours, days, or even weeks" (l.59-60) and by deep RL. The 10,000 frames are clearly not enough to cover these long running scenarios. There is quite some work on scalability for back-in-time debugging (see below).

[📝](d) A controlled study should at least include a baseline condition (PDB/IDE), counterbalanced task order, measured times, logged command usage, bugs that cannot be found by code reading alone (and are grounded in a fault taxonomy), SUS scoring, appropriate statistics, and qualitative analysis of the comments. The RQs should be more specific ("useful", "relevant", "effective" are all vague concepts to precisely evaluate).

[📝](e) Several conclusions are not supported by the paper's own data:
- Usability: the mean SUS (56.9) is below the standard 68 minimum, which contradicts "a useful valuation towards the tool" (l.658) and "FLIK is usable" (l.721).
- Time: l.652-653 and l.693-695 claim that perceived time decreases across tasks (from 4-5 to 2-3). But from Figure 7, the mean perceived time is rather flat.
- Usefulness: RQ1 reports 59% (16/27) of participants finding the tool useful, while the discussion states "participants found the tool useful in over 88% of the cases" (l.702).
- Success rates: the 55% for Task 3 (l.690) does not match "6 participants did not detect the bug". The paper doesn't describe how "effectively solved" was determined.
- RQ2: the paper states that it cannot assert the usefulness of Flik's features (l.684-685), yet the discussion claims these features "are used in detecting the bugs by most participants", and the conclusion states "We validate a back-in-time debugger is indeed useful" (l.792).

[✅](f) Fix RL background, e.g.:
- Snippet 1 omits "- Q(s,a)" from the update, while the Q-learning formula is stated correctly at line 550
- The text says (l.552-553) "gamma*max Q(s',a') is the maximum reward that can be obtained from s'": it is the discounted estimate of the optimal value, not a reward.
- Saying RL agents are "commonly built" on Q-learning is outdated for deep RL, where policy-gradient and actor-critic methods dominate.

and related work, e.g.:

[✅]- GDB is called a "breakpoint-based source-code compiler" (l.166). GDB is a debugger, not a compiler. Since v7.0 (which dates far back: 2009) GDB has record and backward navigation ("reverse debugging").

[✅]- Flow-centric back-in-time debugging [22] is described as "exploring different execution paths" (l.179-181). It is in fact about object flow, i.e. navigating where objects and values came from. Flick lacks precisely such causal navigation.

[✅]- Reference [20], cited for DeloreanJS, is unrelated (a paper on layer activation in context-oriented programming): it should be PeerJ CS 2023.

[✅]- The delta with respect to DeloreanJS, beyond the port to Python, is not discussed.

Missing, back-in-time / reverse debugging:

[✅]- Sabin, "Implementing a reversible debugger for Python", MSc thesis, TU Wien, 2011. A snapshot-plus-replay reversible Python debugger; the most directly related prior work.

[✅]- Pothier, Tanter, "Summarized trace indexing and querying for scalable back-in-time debugging", ECOOP 2011. Bounded execution blocks plus partial deterministic replay; addresses the kind of memory limitation discussed in Section 4.2.

[✅]- rr (O'Callahan et al., USENIX ATC 2017), Expositor (Khoo, Foster, Hicks, ICSE 2013), Tardis (Barr, Marron, OOPSLA 2014), and the survey by J. Engblom, "A review of reverse debugging" (S4D 2012).

[📝]- Causal / "why" navigation: the Whyline (Ko, Myers, ICSE 2008). The paper already cites TOD [29], Lienhard et al. [23], and QueryPoint [26], but does not use their causal-navigation capabilities as a point of comparison.

Details:

[📝]- several typos - apply spellchecker and double check names (eg. Smalltalk, not SmallTalk)

[✅]- "accesible" (l.44) should be "inaccessible" (misspelled + incorrect)

[✅]- Table 1:
- content could be more visual (eg. "it allows..." as a tick, "doesn't allow" as a cross)
- should show Flick for comparison
- contradicts text about PDB an PuDB modifying variables

[📝]- Table 2 says the first six commands are Flik-specific, but `args` is a PDB command.

[📝]- Fig. 3 does not clarify how heap objects are captured.

[📝]- Figures 6 and 7 order the x-axis categories differently (6b, 6d, 7b, 7c), making the figures misleading

[📝]- need comparative table for 3.3

## STATUS

From the initial 27 comments
- [📝] not yet addressed - <span id="memo-count">0</span>
- [✅] solved - <span id="solved-count">0</span>
- [❌] not solved - <span id="unsolved-count">0</span>

---
 <script>
  // \u{1F4DD} is the Unicode code point for 📝 (avoids counting the emoji in this script)
  const text = document.body.innerText;
  const matches = text.match(/\u{1F4DD}/gu) || [];
  const solves = text.match(/✅/gu) || [];
  const nots = text.match(/❌/gu) || [];
  // Subtract 1 if you also used the 📝 emoji in the counter line above
  document.getElementById('memo-count').textContent = Math.max(0, matches.length - 1);
  document.getElementById('solved-count').textContent = Math.max(0, solves.length - 1);
  document.getElementById('unsolved-count').textContent = Math.max(0, nots.length - 1);
</script>