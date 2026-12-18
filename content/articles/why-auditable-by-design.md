---
title: "Why I write about auditable-by-design systems"
slug: "why-auditable-by-design"
date: 2027-01-04
draft: true
description: "Most audit trails are added after the fact. In regulated software, that's the wrong order."
tags: ["audit trails", "domain modeling"]
# revisions:
#   - version: "1.1"
#     date: "2027-01-10"
#     change: "Clarified the ALCOA+ example"
#     reason: "Reader feedback: the original example mixed two principles"
---

<!-- DRAFT: starter text for you to rewrite in your own voice. It stays hidden until you change draft to false. -->

Most systems get an audit trail the same way: someone asks "who changed this?", nobody can answer, and a table called `audit_log` appears a sprint later.

In regulated software that order is backwards. When a quality record, a signature or a test result has to be trusted years later, the history of a change isn't a debugging aid. It's part of what the record *is*.

This blog is about building systems that way from the start:

- treating regulatory requirements like "attributable" and "contemporaneous" as domain invariants, not checklist items;
- modeling the domain so that who, when and why are first-class facts;
- and being honest about what each approach costs.

Every article here ends with a revision history, the way a controlled document does. If I change something after publishing, you'll see what changed and why.
