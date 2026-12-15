---
title: "Make Service Objectives Mean Something"
date: 2026-12-08
description: "A practical way to connect service-level objectives to user experience and operational decisions."
author: "Two Nines Five"
---

Availability numbers are easy to publish and surprisingly easy to misunderstand. A
service can report 99.95% uptime while customers struggle with slow requests, broken
workflows, or errors concentrated in the feature they rely on most.

Service-level objectives (SLOs) are useful when they describe an experience that
matters to users and help a team decide what to do next. Otherwise, they are just
another dashboard.

## Start with a user journey

Choose a meaningful action, such as completing a checkout or loading a project
dashboard. Define what counts as a successful experience: a valid response, within a
reasonable latency limit, for requests that represent real user activity.

That definition becomes the basis for a service-level indicator (SLI). Keep the
measurement narrow enough to explain, and broad enough to represent the journey
consistently.

## Pick a window and a target

Measure the SLI over a rolling window and choose a target that reflects user needs,
not a convenient round number. A 30-day window is a common starting point, but the
right window depends on how quickly the team needs feedback and how much traffic the
service receives.

The gap between the target and observed performance is the error budget. It is not a
reward for failure; it is a way to make reliability tradeoffs explicit. When the
budget is healthy, teams can take measured risks. When it is depleted, reliability
work should take priority.

## Make the objective actionable

Review the objective alongside release and incident decisions. If it never changes
what the team does, revisit the measurement or the policy around it.

Good SLOs help teams answer practical questions: Are users getting the experience we
promised? Is a release increasing risk? Should we invest in reliability before adding
more change? Those answers matter more than the precision of any single percentage.
