---
title: "Resume"
description: "Resume of Jingman (Michelle) Wang, software engineer."
hideMeta: true
---

<div class="resume-actions">
  <a class="primary" href="JingmanWang_resume.pdf" download>Download PDF</a>
  <a href="JingmanWang_resume.pdf" target="_blank" rel="noopener">Open PDF in a new tab</a>
  <a href="mailto:wangjmmichelle@gmail.com">Email</a>
  <a href="https://www.linkedin.com/in/jingmanwang367/" target="_blank" rel="noopener">LinkedIn</a>
  <a href="https://github.com/michellewww" target="_blank" rel="noopener">GitHub</a>
</div>

<div class="resume">
<h2>Education</h2>
<div class="entry">
  <div class="row"><span class="org">Johns Hopkins University</span><span class="right">Graduated May 2025</span></div>
  <div class="row"><span class="sub">Combined Master & Bachelor of Science in Computer Science</span><span class="right">GPA: <b>3.92/4.0</b></span></div>
  <div class="row"><span class="sub">Bachelor of Science in Cognitive Science</span></div>
</div>
<h2>Skills</h2>
<p><b>Languages:</b> Python, TypeScript, Java, SQL, C++, JavaScript</p>
<p><b>Backend:</b> Deno, Hono, Node.js, Spring Boot, FastAPI, Flask, GraphQL, REST APIs, WebSockets, JWT/OAuth2</p>
<p><b>Data:</b> PostgreSQL (Drizzle ORM, pgvector), DynamoDB, Redis, MySQL, MongoDB</p>
<p><b>Cloud & DevOps:</b> AWS (Lambda, Batch, S3, RDS, Bedrock, HealthOmics), Terraform, Docker, GitLab CI, Nextflow</p>
<p><b>AI & ML:</b> Model Context Protocol (MCP), LangChain, RAG, Sentence-BERT, XGBoost, LSTM, SHAP, Claude Code</p>
<h2>Experience</h2>
<div class="entry">
  <div class="row"><span class="org">Ruvos</span><span class="right">Tallahassee, FL</span></div>
  <div class="row"><span class="sub">Software Engineer</span><span class="right">July 2025 – Present</span></div>
  <div class="row"><span class="sub">Software Engineer Intern</span><span class="right">Jan 2025 – May 2025</span></div>
  <p class="proj"><b>BioDB</b>, production genomics sample-tracking platform used by <b>70+</b> staff at Florida's public health laboratories</p>
  <ul>
    <li>Build backend services (<b>Deno</b>, <b>Hono</b>, <b>PostgreSQL</b>, <b>Drizzle ORM</b>, <b>AWS Lambda</b>); shipped <b>25+</b> features and fixes.</li>
    <li>Designed bidirectional <b>data lineage</b> across samples, plate maps and sample sheets, plus server-enforced <b>soft deletion</b> with undo; released behind feature flags.</li>
    <li>Added code scanning, secret detection and dependency audits to <b>GitLab CI</b>, resolving all <b>critical and high</b> severity findings, and codified database backups and deletion protection in <b>Terraform</b>.</li>
    <li>Integrating <b>Nextflow</b> pipelines with AWS <b>HealthOmics</b> for scalable genomic analysis, deployed with <b>Docker</b>.</li>
  </ul>
  <p class="proj"><b>WHO disease simulation platform</b></p>
  <ul>
    <li>Built an <b>AI assistant</b> into the analytics page that answers questions and autonomously tunes parameters, runs new simulations and compares the results, with every figure <b>grounded</b> in simulation output to limit hallucination.</li>
    <li>Built Model Context Protocol (<b>MCP</b>) tools that map natural language to simulation parameters, cutting setup time by <b>80%</b>.</li>
    <li>Evaluated leading <b>AWS Bedrock</b> models on quality, cost and latency, and split the assistant into three stages with a model each: request classification, <b>MCP</b> tool calling and answer generation.</li>
    <li>Developed an <b>agent-based</b> disease modeling platform running Python Wells-Riley simulations on <b>AWS Batch</b> with <b>DynamoDB</b> state tracking and real-time <b>GraphQL</b> subscriptions.</li>
    <li>Cut time-series retrieval by <b>60%</b> by replacing multiple GraphQL/DynamoDB queries with one <b>S3</b> fetch via <b>Lambda</b>.</li>
    <li>Maintain <b>production reliability</b> for both platforms: monitor system health, triage and resolve live defects, upgrade dependencies and remediate newly disclosed security vulnerabilities within <b>half a day</b>.</li>
  </ul>
</div>
<div class="entry">
  <div class="row"><span class="org">K&M Advisors</span><span class="right">Bethesda, MD</span></div>
  <div class="row"><span class="sub">Software Developer Intern</span><span class="right">June 2025 – July 2025</span></div>
  <ul>
    <li>Deployed a <b>RAG chatbot</b> (<b>FastAPI</b>, <b>LangChain</b>, SHAP snapshots) that answers natural-language trend and driver questions over load forecasts and feature attributions.</li>
    <li>Engineered a time-series load forecasting pipeline (<b>XGBoost, LSTM, SVR, Prophet</b>) whose 2025 summer peak prediction was <b>7%</b> closer to actual values than a competing external forecast.</li>
    <li>Built a metrics-governed retraining workflow that promotes models only on validated <b>MAPE</b> and peak-error gains, fed by a <b>Streamlit</b> data-upload app, raising retrain cadence from yearly to <b>near-weekly</b>.</li>
  </ul>
</div>
<div class="entry">
  <div class="row"><span class="org">Hull Street Energy</span><span class="right">Bethesda, MD</span></div>
  <div class="row"><span class="sub">Software Developer Intern</span><span class="right">May 2024 – Aug 2024</span></div>
  <ul>
    <li>Accelerated multi-join portfolio and real-time market data queries over <b>200M+</b> rows by <b>70%</b> through <b>PostgreSQL</b> partitioning and composite/partial indexes.</li>
    <li>Built a <b>Redis</b> cache (hash + TTL + versioned keys) for hierarchical PostgreSQL drill-downs, cutting query volume by <b>30%</b>.</li>
  </ul>
</div>
<h2>Project</h2>
<div class="entry">
  <div class="row"><span class="org">DearYou Health: Student Counseling Match & Scheduling App</span><span class="right">Jan 2024 – May 2024</span></div>
  <ul>
    <li>Implemented an AI-driven matching pipeline using <b>Sentence-BERT</b> survey embeddings, <b>pgvector</b> similarity search, <b>Redis</b> caching and async job queues, cutting match latency by <b>84%</b>.</li>
  </ul>
</div>
</div>
