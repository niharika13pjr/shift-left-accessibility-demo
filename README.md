# Shift-Left Accessibility Workflow Demo

This repository demonstrates a reference implementation of the workflow described in the paper:

## “Shifting Accessibility Left: Embedding Inclusive Design into Frontend Developer Workflows.”

The goal of this project is not to provide a full application, but to show how accessibility validation can be integrated into everyday development using reusable components and automated checks.

## What this repository shows

Accessible components enforce labeling and semantics

Storybook documents and validates components

Playwright simulates user workflows

axe-core runs automated accessibility checks

Continuous Integration blocks inaccessible code before merge

## Workflow

Developer builds feature using design system components

Storybook detects component accessibility issues early

Pull request triggers CI

Playwright + axe-core run accessibility tests

Failing checks must be fixed before merge

### Try it locally
```
npm install
npm run storybook
npm run test:a11y
```

### Intentional failure
The example form contains a known accessibility issue.
The CI test will fail until the issue is corrected.
This demonstrates how accessibility feedback is provided during development rather than after release.

### Repository purpose

This repository is a teaching and reproducibility artifact accompanying the paper. It illustrates a development workflow rather than a production system.