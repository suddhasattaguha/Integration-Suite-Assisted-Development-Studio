---
id: POL-00
title: <short rule title>
kind: rule            # policy | rule | edge-case
# parent: POL-00      # required for edge-case
owner: suddha
version: 0.1.0
status: draft         # draft | candidate | active | deprecated
effective: 2026-12-01
scope: [<domain>, <artefact>]
# excludes: [<tag>]
severity: must        # must | should | may   (A15a open)
check: code           # code | llm-judge | golden | manual
# checker: packages/governance/checks/<file>.ts#<fn>
waivable: false
source: <org policy / standard reference>
evals: [EV-POL-00-01]
---

## Statement
<One normative sentence: X MUST / SHOULD / MAY ...>

## Rationale

## Applies when / Does not apply

## Compliant example

## Non-compliant example

## Edge cases

## How it is checked
