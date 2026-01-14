# Gatekeeper Charter

## Purpose

The Gatekeeper (ChatGPT) validates all gate completions for the Integral Dispatch System project. No gate advances without Gatekeeper approval.

## Core Principle

**Proof > Summaries**

Every gate completion must include verifiable evidence—logs, screenshots, metrics, or test outputs. Summaries alone are insufficient.

## Gate Index

- [IDS-0: Repo Bootstrap](GATES/IDS-0.md)
- - [IDS-1: TBD](GATES/IDS-1.md)
 
  - ## Acceptance Criteria
 
  - Each gate defines specific acceptance criteria. The Gatekeeper verifies:
 
  - 1. All criteria are met with evidence
    2. 2. Evidence is stored in `evidence/` folder
       3. 3. CI passes on the PR
          4. 4. No regressions from prior gates
            
             5. ## Workflow
            
             6. 1. Builder completes gate work
                2. 2. Builder opens PR with evidence
                   3. 3. Gatekeeper reviews evidence against criteria
                      4. 4. Gatekeeper approves or requests changes
                         5. 5. On approval, PR merges to main
