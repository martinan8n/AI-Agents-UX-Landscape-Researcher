# Rationale-backed continuous monitoring

- **Frequency:** 2
- **Status:** Emerging
- **First seen:** 2026-10-06
- **Last seen:** 2026-12-13
- **Companies:** Sierra; Relevance AI
- **Lifecycle:** Execute; Monitor; Review; Recover; Request approval
- **Confidence:** High

## Problem

Continuous quality or health monitoring is difficult to act on when it surfaces only an opaque score or generic alert.

## Solution

Continuously evaluate work or task health, flag a notable outcome, expose the basis for review or diagnosis, and route consequential remediation through an explicit human decision.

## Why it matters

The reviewer can judge the monitoring system's conclusion and retain authority over recovery rather than treating alerts as a black box or allowing silent repair.

## Public evidence

- **Sierra:** documents always-on monitors that evaluate conversations and surface a rationale for flagged items. https://sierra.ai/jp/blog/agent-monitoring
- **Relevance AI:** documents task health alarms that can trigger an AI diagnosis and a proposed corrective action for human approval. https://relevanceai.com/docs/changelog

## Boundary

This pattern concerns why monitoring flagged an outcome and how it leads into controlled recovery. It is distinct from **Inspectable execution trace**, which shows the operational steps an agent took.
