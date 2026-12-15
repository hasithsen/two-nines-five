---
title: "Build Alerts That Help People Act"
date: 2026-12-01
description: "Reduce alert fatigue by making every page actionable, timely, and connected to user impact."
author: "Two Nines Five"
---

An alert interrupts someone. That interruption should lead to a useful action, not a
search through dashboards to discover whether anything is wrong.

Teams often begin with a metric threshold because it is easy to configure. But a
threshold alone does not say whether customers are affected, how urgently someone
must respond, or what to do about it.

## Page on symptoms, investigate causes

Alert on observable symptoms such as elevated request failures or a sustained increase
in latency. These signals connect more directly to user experience than a particular
host's CPU usage or a single dependency's noisy metric.

Cause-oriented signals still have value in dashboards and diagnostics. They help
explain an incident after the team knows there is one. They are usually poor paging
signals on their own because they can be noisy without indicating customer harm.

## Give each page a clear next step

A useful page answers three questions: what is happening, who is affected, and what
should the responder check first? Link to a runbook or a focused dashboard. Include
the service and environment in the message, and make the owning team clear.

If a responder cannot take a meaningful action, consider routing the signal to a
ticket or dashboard instead of waking someone up.

## Review alerts after real incidents

After an incident, ask whether the alert arrived at the right time and helped the
response. Remove duplicates, tune thresholds using observed behavior, and document
gaps that delayed diagnosis.

The goal is not to eliminate every alert. It is to preserve trust in the ones that
remain. When every page is tied to impact and an action, responders can focus on
restoring service instead of sorting through noise.
