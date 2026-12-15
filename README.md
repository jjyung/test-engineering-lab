# Test Engineering Lab

This is my personal lab for learning test engineering by taking a single set of requirements from manual test design through AI-assisted review and into reproducible automated tests.

## Learning path

The planned case study is an original shopping cart scenario about discounts and free shipping. All three stages will use the same specification and requirement IDs so readers can trace each rule to the manual test cases, the GenAI review, and the eventual automated results.

1. **CTFL — Foundation Level.** Build a manual baseline using equivalence partitioning, boundary value analysis, decision table testing, and state transition testing.
2. **CT-GenAI — Testing with Generative AI.** My first specialist goal is to compare AI-generated test cases against the manual baseline using the same specification. The experiment log will capture scenarios the model adds, cases it misses, rules it assumes without support, and the human review decisions.
3. **CTAL-TAE — Test Automation Engineering.** The long-term engineering goal is to turn confirmed cases into reproducible automated tests, with test data, execution instructions, and results that link back to the original requirements.

## Current status

Start with the [CTFL study guide](ctfl/materials/README.md) for a reading plan and syllabus index, or use the [CT-GenAI materials](ct-genai/materials/README.md) for the official syllabus and sample exam. [AGENTS.md](AGENTS.md) documents the working conventions. The case study specification, example test cases, and experiment results are still planned. There is no test suite or test command to run yet.

## Roadmap

1. Publish the shopping cart specification and the manual test baseline, with unresolved requirements tracked as open questions.
2. Run and document the first GenAI experiment, then publish the comparison and human review findings.
3. Implement a reproducible Playwright suite for confirmed cases, add repeatable test data setup, and document how to run the suite locally.
4. Run the suite in continuous integration (CI) and publish test reports that readers can trace back to the cases and requirements.

## ISTQB references

The official pages below provide the syllabi and public sample exams under **Download Materials**.

- [CTFL — Certified Tester Foundation Level](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/)
- [CT-GenAI — Testing with Generative AI](https://istqb.org/certifications/gen-ai/)
- [CTAL-TAE — Test Automation Engineering](https://istqb.org/certifications/certified-tester-advanced-level-test-automation-engineering-ctal-tae-v2-0/)

This is an independent learning project. These references do not imply ISTQB endorsement or any certification held by the author.
