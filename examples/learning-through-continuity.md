# Learning Through Continuity: From Bash to Swift

*Conversation case study · December 2026*

## Context

This case emerged during a move from Jamf to Fleet for macOS provisioning. The goal was to get people to the desktop quickly, keep software independently installable, and minimize reliance on vendor-specific enrollment workflows. The work began with ordinary shell commands, software-installation scripts, and a LaunchAgent. Repeated operations became shared Bash functions only after their purpose was visible.

Homebrew installation, temporary sudoers configuration, and package downloads provided concrete examples. The resulting vocabulary included `runHomebrew` as an argument-preserving passthrough and `configureHomebrewSudoers add/remove` as two operations on one resource. These were useful mechanisms before they became possible teaching examples.

## What transferred

The same intention could be followed through direct commands, named Bash functions, subcommands, object methods, and eventually a Swift package or service API. A person who understands what `configureHomebrewSudoers remove` does could approach `homebrewSudoers.remove()` by studying how Swift expresses the familiar operation and what a type or instance adds.

Continuity does not mean identity. Jamf custom policy triggers and Fleet Self Service API calls could both request software installation, but their completion semantics differed: the Jamf invocation waited for its policy to finish, whereas acceptance of Fleet's API request did not establish that installation had finished. Preserving understanding therefore required explaining the difference, not hiding it behind similar names.

## What assistance got wrong

When asked to send two installation requests from a simple LaunchAgent, the assistant initially introduced polling and completion checks. Those mechanisms might matter later, but they obscured the user's immediate question and imposed complexity before the simple operation was established. The user corrected the sequence: “Reveal slowly. Add complexity once the mechanism is understood.”

The assistant then presented two POST requests in order and, when asked, distinguished sequential request submission from installation completion. The correction is part of the evidence, not a footnote to a successful implementation.

## Implication for Koe

**Progressive disclosure** controls how much information is introduced at once. **Continuity of understanding** preserves recognizable relationships when a concept moves between representations. Both can reduce cognitive load, but neither substitutes for the other.

A useful teaching sequence is to establish a working mechanism, notice a genuine repetition or constraint, name the resulting abstraction, and then show how a different language or API expresses the same purpose while identifying differences that matter.

This is a situated conversational observation, not proof that the approach works universally. It is a candidate pattern for further evaluation in the playground, including cases where the analogy breaks down or a learner needs a different entry point.
