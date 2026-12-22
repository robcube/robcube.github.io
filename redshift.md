---
layout: page
title: "Redshift and the Data Platform Behind Agentic AI"
permalink: /redshift/
---

Agentic AI does not just ask questions. It creates work, and that work needs a record an enterprise can query, govern, and explain. This series follows that idea through the data platform: Redshift as the governed analytical layer, S3 and Iceberg as open storage, and workload placement as the decision that ties it together.

### The series

**Part 1: Redshift Quietly Found the Middle Ground**
Most enterprises live between total abstraction and total engineering burden. Redshift lands in a useful middle ground: SQL-first, governed, performant, and familiar enough to operate without building a second infrastructure organization inside analytics.
[Read Part 1](/redshift/2026/10/12/redshift-quietly-found-the-middle-ground.html)

**Part 2: Agentic AI Needs a Work Record**
Agents investigate, retry, summarize, and trigger follow-up actions. Every step needs a record: goal, data accessed, actions taken, policies applied, owner, outcome, cost. Orchestration creates it, events carry it, the lake stores it, Redshift makes it analyzable.
[Read Part 2](/redshift/2026/10/14/agentic-ai-needs-a-work-record.html)

**Part 3: Cheaper Models Make the Data Platform Matter More**
When intelligence gets cheaper, usage explodes, and every interaction needs context. The model of the month will keep changing. The data foundation is what absorbs the churn.
[Read Part 3](/redshift/2026/10/16/cheaper-models-make-the-data-platform-matter-more.html)

**Part 4: Exploration Is Not the Same as Production**
S3 as durable storage, Iceberg as the open table format, Glue as the transformation layer, Athena for exploration, Redshift RG as the governed performance layer. Not every query belongs in the same place.
[Read Part 4](/redshift/2026/10/19/exploration-is-not-the-same-as-production.html)

### Follow-up

**November Redshift Launches: The Work Record Gets Easier to Keep**
Four launches read together against the work record: SUPER strings to 16 million bytes (Nov 6), automated cross-region snapshot copy (Oct 30), cross-region queries for data lake tables, and multi-statement transactions, automatic conflict resolution, and time travel for Iceberg tables (Nov 16).
[Read the follow-up](/redshift/2026/11/14/redshift-november-launches.html)

### The talk behind it

The Data Platform Behind Agentic AI, first built for the Seattle Spark+AI Meetup, with a live demo: an AgentCore agent reviews Spark pipeline telemetry, writes its work record to Apache Iceberg, and Spark SQL answers what it did, where guardrails fired, and what it cost. Talk history at [sessionize.com/robkoch](https://sessionize.com/robkoch).

<section style="background:#e1ece8;padding:25px;margin-top:40px;border-left:4px solid #087a7c">
<img src="/assets/rob-koch-banner.jpg" alt="Rob Koch keynoting at KubeCon Europe 2025 in London and receiving the 2026 Now Go Build Award from Dr. Werner Vogels at AWS re:Invent" style="width:100%;border-radius:8px;margin-bottom:15px">
<h2 style="font-size:24px;margin-top:0">Book Rob to speak</h2>
<p>Rob Koch is available to speak on AI-assisted work, data platforms, and accessibility in tech for conferences, corporate events, and professional summits. He is an AWS Data Hero, 2026 Now Go Build Award winner, and co-chair of the CNCF Deaf and Hard of Hearing Working Group.</p>
<p>For speaking inquiries, <a href="https://www.linkedin.com/in/robkoch">connect with Rob on LinkedIn</a>.</p>
<p><a href="/assets/speaker-kit.pdf" style="display:inline-block;background:#087a7c;color:#fff;padding:10px 18px;border-radius:6px;text-decoration:none;font-weight:bold">Download speaker kit (PDF)</a></p>
</section>
