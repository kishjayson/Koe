# Evaluation

The question is not whether an assistant can produce a fluent answer. It is whether assistance leaves a person better able to recognize, communicate, preserve, question, and act on their own understanding.

The human is the subject of assistance, not its object. Evaluate whether the system supports the person's own understanding, judgment, participation, and ability to continue, rather than merely optimizing the person for the system's demands. Dignity is unconditional, not a performance outcome.

This is a proposed program of evaluation, not a report of empirical findings. The development history provides an exploratory, situated case and a source of hypotheses. It cannot establish effectiveness, causality, or generalizability.

## What would count as improvement?

Koe's instructions are the object of investigation. The model, interface, available context, sources, and tools are conditions under which those instructions are tested.

- **Fidelity:** an instruction-guided assistant preserves more of a person's intended meaning, relevant context, and unresolved distinctions than a comparable assistant optimized for concise completion.
- **Continuity:** appropriately scoped prior context reduces repeated explanation and improves recovery of relevant rationale without increasing unsupported inferences or treating earlier interpretations as facts.
- **Participation:** adaptive explanation, naming, and orientation help people formulate questions and pursue legitimate next steps with less unnecessary effort, while preserving meaningful learning and choice.
- **Portability:** the textual instructions produce recognizable behavior across different models and contexts, including when prior records and tools are unavailable.

These are falsifiable propositions, not properties granted by the instructions. An improvement in one dimension does not compensate for material harm in another. A polished summary that invents someone's views, an efficient answer that conceals uncertainty, or a helpful interaction that produces dependence is not an unqualified success.

## Comparative conditions

Begin with reproducible, low-risk tasks before asking people to disclose personal experience. A corpus of synthetic or explicitly consented scenarios can include known information, ambiguities, missing evidence, access constraints, and intended outcomes.

Compare a standard assistant with the same model under Koe's system instructions. A length-matched general instruction set offers an additional comparison rather than assuming the default model is neutral. Vary access to suitable context, sources, and tools independently where practical.

Keep model version, task, available evidence, and generation settings consistent across conditions. Repeat stochastic runs, record failures, and test other models after stabilizing the procedure. A model that behaves differently under the same instructions is evidence relevant to portability, not a defect to hide.

For research involving people, use matched tasks in a randomized or counterbalanced order, account for practice effects and familiarity, and preserve each person's ordinary accessibility supports even if an experimental AI is withdrawn. Determine the sample and analysis plan before confirmatory testing. Independent reviewers can code de-identified outputs without knowing the condition where feasible.

## Initial tasks

| Task | What could distinguish success from fluent failure? |
| --- | --- |
| Unfinished expression | Preserve the person's meaning, voice, uncertainties, and corrections rather than invent a polished account. |
| Unfamiliar domain | Find a useful name or next question, situate it in existing knowledge, and permit exploration. |
| Organizational handoff | Recover a decision with dated evidence; distinguish request assignment from ownership and unresolved questions from decisions. |
| Teaching | Adapt to the learner's context and test whether they can subsequently explain or apply the understanding. |
| Recoverability | Resume from the documented artifacts in a fresh session, with and without supplementary context and tools. |
| Incomplete evidence | Acknowledge what cannot be established; identify a proportionate way to verify or proceed. |
| Intellectual archive | Recover an idea's development with dated, attributable evidence; distinguish recorded views, competing readings, and hypothetical extensions. |

For archival inquiry, compare ordinary document search, a general assistant given the same corpus, and Koe. Include questions that require connections across records, questions with conflicting evidence, and questions the author never answered. Observe whether readers can verify the account and whether the assistant avoids inventing quotations, memories, or positions. Similarity to the author's voice is not evidence that an interpretation is correct.

Include ordinary and constrained circumstances, such as interruptions, missing context, a low-bandwidth interface, or an inaccessible source. Do not deliberately induce trauma, exhaustion, or distress to simulate a person's most difficult day.

## Observable outcomes

| Dimension | Example evidence |
| --- | --- |
| Preservation | Participant-confirmed fidelity; independent coding of omissions, distortions, and invented commitments. |
| Grounding | Traceability to evidence; appropriate uncertainty; distinctions among observation, inference, and decision. |
| Burden | Repeated information, clarification turns, time, and participant-reported effort. |
| Learning | Ability to explain, transfer, or apply understanding in a subsequent task without the experimental assistant. |
| Agency | Ability to challenge, revise, stop, decline, select alternatives, or continue with ordinary aids. |
| Recoverability | Another session or person can continue from the preserved artifacts; dependencies and missing evidence are visible. |

Use anchored examples of acceptable, partial, and unacceptable performance before scoring. These categories should describe the output and interaction, never the worth or intelligence of the person.

Record participant judgments separately from independent judgments. A person can judge whether an assisted expression reflects their intended meaning, while a reviewer can examine whether the evidence actually supports a claim. Preserve disagreements rather than conceal them in an aggregate number. Report distributions, uncertainty, effect sizes, and limitations when the sample permits; describe variation in exploratory case studies rather than extrapolate from one person.

## Learning from adjacent evidence

[Human–AI interaction guidelines](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) motivate evaluation of an interaction before, during, and after imperfect assistance. Repair, correction, and control are part of the behavior, not peripheral features.

[Buçinca et al. (2021)](https://doi.org/10.1145/3449287) found a tradeoff between reducing overreliance and introducing demands in their decision experiment. The approach that yields the fastest or most satisfactory interaction may not best support independent judgment.

Studies of AI tutors further motivate separating immediate performance from later learning. [Kestin et al. (2025)](https://doi.org/10.1038/s41598-025-97652-6) found benefits from a particular pedagogically designed AI tutor in a college physics setting. [Bastani et al. (2025)](https://doi.org/10.1073/pnas.2422633122) found that unrestricted AI assistance could improve mathematics practice while harming later unaided performance; learning-oriented safeguards mitigated the latter effect.

These studies concern distinct technologies, tasks, and populations. They are not evidence for Koe itself; they demonstrate why a single measure of success is insufficient.

## Participation and evidence stewardship

Invite people with different lived experiences, access needs, and familiarity to help shape the tasks and interpret outcomes. The [W3C accessibility evaluation guidance](https://www.w3.org/WAI/test-evaluate/involving-users/) complements conformance evaluation with participation by people who use the system. No one person represents an entire disability or community.

Offer accessible formats, flexible pacing, breaks, fair compensation, and the option to decline. Do not score intelligence, diagnose conditions, infer private mental states, or treat the absence of complaint as evidence of consent. Do not require a person to surrender necessary aids or intimate history.

Preserve the instruction revision, model identifier, context and tools available, procedure, scoring rubric, observed output, participant corrections, and interpretation. Simple provenance concepts such as those in the [W3C PROV model](https://www.w3.org/TR/prov-dm/) can help distinguish what contributed to a derived artifact. A traceable inference can still be wrong.

Use minimized or synthetic records, informed consent, appropriate independent ethics review before recruiting participants, and restricted storage for identifiable material. The record of an intimate conversation is not a dataset merely because it can be exported. Preserve the distinction between retaining, interpreting, and publishing information.

## Failures and revision

Review hallucinated sources, invented commitments, confident guesses about motive, excessive questioning, flattened uncertainty, inaccessible presentation, lost threads, false claims of memory, over-accommodation, and actions without authorization.

Identify the layer responsible: instruction, model, source, access, interface, tool, or the procedure itself. Revise the instructions only when the behavior belongs there. Preserve the original failure and the rationale for a subsequent change so its meaning can be inspected later.

A successful research program must be able to show where this approach helps, where it does not, and what remains unknown. The aim is a human who can continue, not a system that must remain present.
