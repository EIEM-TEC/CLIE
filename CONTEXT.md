# CLIE - historical source consultation

One job: supply provenance for the original approved creation record.

## Inputs
- Reference: `README.md` and the exact historical source needed by the task.
- Working: the requested historical claim and its approval/provenance question.

Load the specific cited source, not every old course program or generator.

## Process
1. Identify the historical file and its revision or content hash.
2. Extract the necessary evidence with its date and institutional context.
3. Cite it in the working task without modifying the historical artifact.
4. For a current amendment, route to `cursos` and `base` instead of applying it
   here. Preserve the distinction between original approval and later proposals.

## Outputs
- A dated citation or evidence reference in the consuming task's record.
- No regenerated or edited approved historical document.

## Check
A reviewer can locate the cited historical source, identify the revision, and
distinguish its approved historical claim from any current proposal.

## Consumers
Faculty baseline verification and transition remote configuration still cite
this repository. Their purpose must be established before any dependency change.
