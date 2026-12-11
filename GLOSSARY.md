# Glossary

**Autonomy contract**:
The roadmap's `## Autonomy` section, which governs an unsupervised run: the four fixed rules and the answer chosen for each.

**Coordinator**:
Runs `deliver`: plans, briefs, merges and tracks status; never writes production code. In an unsupervised run there are two levels: the roadmap coordinator and spec-coordinators.

**Mode**:
How a roadmap is built, stored in its `Mode:` line: supervised or unsupervised.

**Roadmap coordinator**:
The main session in an unsupervised run: hands each slice to a spec-coordinator, checks the files after each hand-back, and gives the summaries at the end.

**Slice**:
One capability of a milestone, delivered by one spec.

**Slice-only mode**:
`deliver` limited to one slice of a roadmap, run by a spec-coordinator without the user.

**Spec-coordinator**:
An agent that runs one slice in slice-only mode (tasks, review, final checkpoint and the slice's statuses), then hands back a short summary.

**Supervised run**:
The user approves each slice's final checkpoint before the next slice starts; each slice's spec is written with the user when the slice starts.

**Unsupervised run**:
Every slice's spec is written up front; slices are built one after another without the user, under the roadmap's Autonomy rules; approvals wait until the user is back; each slice runs in its own spec-coordinator.
