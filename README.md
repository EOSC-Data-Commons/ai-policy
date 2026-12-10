# EOSC-data-commons generative AI / LLM policy

EOSC Data Commons (hereafter "EDC") supports the establishment of EOSC as a trusted European Research Commons.[1]
One of the major goals of the project is to provide an AI-based analytics metadata warehouse and discovery service. However, AI usage in development is not homogeneous across all the participants, therefore some clarification is needed to ensure smooth collaboration and assure the quality of the project and the codebase maintained in the project.

This AI / LLM policy guides the usage of AI / LLM tools and models within EDC development tasks. For the purpose of this policy, AI/LLM tools include code completion assistants, chat assistants and autonomous coding agents.

The goals of the policy are the following (with priorities from high to low):
- Ensure the quality of the infrastructure that runs the EDC platform, including its robustness and maintainability.
- Ensure the quality of the codebases produced in the project, including review efficiency and codebase accuracy.
- Accelerate the development pace.

This AI policy applies to *all* repositories in the EOSC-data-commons GitHub organisation unless explicitly overridden in their CONTRIBUTING.md file. It covers all kinds of contributions, including code, documentation, tests and configuration.

## Overview

By submitting a pull request, you certify that:

- You are the author of the contribution or have the legal right to submit it.
- You either hold the copyright to the changes or have explicit legal authorisation to contribute them under this project's license.
- You understand the code.
- You accept full responsibility for AI-assisted coding.

## Dimensions

Following the open-source-ai-contribution-policies[2] dimensions:

- AI/LLM contributions are ALLOWED (either in code generation or code review).
- Disclosure of AI/LLM usage is encouraged but NOT required.
- Code MUST comply with the repository license (see section "Legal").
- The human in the loop MUST understand the functionality and design of the change, especially how the changes interact with the greater system, and be able to explain the change to a reviewer.
- AI coding agents are allowed with human supervision and responsibility for their output.

**All contributions are subject to code reviews**. Reviews can be automated with a final human sign-off. Whenever a human reviews the code, we expect you to engage with reviewers and that you don't impose unfair load on them with low-quality code or code that you don't fully understand and can't explain to a reviewer.

As a general rule: **do not ask a reviewer to put more effort into reviewing/understanding your change than the effort it took you to create the change.**

To avoid burdening reviewers:
- pull requests MUST have a single, clear scope.
- pull requests SHOULD NOT have more than 2,000 lines of code change.
- pull requests SHOULD NOT have more than 10 files of changes.

Mechanical changes (e.g. renames or formatting) may exceed these limits where splitting them up would not help the review.

Those are not hard limits but any contribution may be rejected if not within them.

You MAY disclose AI/LLM usage for a contribution in your pull request, in the commit messages, or both. If you do, include:
- The model and version used
- A description of how the tools were used, including the prompts where practical

When disclosing at the commit level, use a git trailer so that the disclosure is machine-readable: use `Assisted-by: <tool> (<model and version>)` when you wrote the change with AI assistance, and `Generated-by: <agent> (<model and version>)` when a coding agent produced the change autonomously under your supervision.

AI-generated plans from coding agents MAY be included in the pull request.

Contributions that do not follow this policy may be rejected or reverted.

## Confidentiality and security

Do not paste credentials, secrets, personal data or confidential project information into third-party AI/LLM services: prompts sent to external services may be stored and processed outside the EU and should be treated as public information. For security-sensitive or confidential work, prefer tools covered by suitable data-processing agreements or self-hosted models.

Treat AI-suggested dependencies as untrusted: verify that the package exists, is maintained and is the one you actually intend to use before adding it. Similar considerations are discussed in the Rust LLM usage policy[3].

## Legal

AI-generated contributions are subject to the repository license like any other contribution. There is ongoing legal uncertainty regarding the copyright status of LLM-generated works and their provenance.
Because of this, AI-generated code can be contributed only when the contributor can provide reasonable assurance that the generated code does not infringe third-party copyrights.

## References and further reading
[1] https://www.eosc-data-commons.eu/about
[2] https://github.com/melissawm/open-source-ai-contribution-policies
[3] https://forge.rust-lang.org/policies/llm-usage.html
[4] https://github.com/pypa/pip/blob/main/AI_POLICY.md
[5] https://docs.scipy.org/doc/scipy/dev/conduct/ai_policy.html
[6] https://blog.scientific-python.org/scientific-python/community-considerations-around-ai/
