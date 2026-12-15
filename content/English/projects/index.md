---
title: "Experience"
description: "Work, research, projects, teaching and awards."
hideMeta: true
---

<script>
// Clicking a card's header expands or collapses its details
document.addEventListener("DOMContentLoaded", function() {
  document.querySelectorAll('.experience-card').forEach(function(card) {
    var head = card.querySelector('.xp-head');
    var details = card.querySelector('details');
    if (!head || !details) { return; }
    head.addEventListener('click', function() {
      details.open = !details.open;
    });
  });
});
</script>

<div class="section-nav">
  <a href="#work">Work</a>
  <a href="#projects">Research & Projects</a>
  <a href="#teaching">Teaching</a>
  <a href="#awards">Awards</a>
</div>
<p class="card-hint">Headline results are on each card. Click a card for the details.</p>

## <span id="work">Work Experience</span>

<div class="timeline">
<div class="experience-card" id="ruvos">
  <div class="xp-head">
    <h3>Ruvos</h3>
    <span class="xp-date">Jul 2025 - Present</span>
  </div>
  <p class="xp-role"><b>Software Engineer</b> · previously Software Engineer Intern (Jan - May 2025) · Tallahassee, FL · <a href="https://www.ruvos.com/" target="_blank" rel="noopener">ruvos.com</a></p>
  <div class="xp-metrics">
    <div class="xp-metric"><b>80%</b><span>faster simulation setup, with MCP tools I built for an AI assistant</span></div>
    <div class="xp-metric"><b>60%</b><span>faster time-series retrieval on a WHO disease simulation platform</span></div>
    <div class="xp-metric"><b>70+</b><span>lab staff use the production genomics platform I ship features for</span></div>
  </div>
  <p class="skills">
    <span>TypeScript</span>
    <span>Python</span>
    <span>Deno</span>
    <span>Hono</span>
    <span>React</span>
    <span>PostgreSQL</span>
    <span>GraphQL</span>
    <span>AWS</span>
    <span>Terraform</span>
    <span>Docker</span>
    <span>MCP</span>
    <span>AWS Bedrock</span>
  </p>
  <details>
    <summary>Details</summary>
    <p><strong>BioDB:</strong> production genomics laboratory and sequencing platform used by 70+ staff at Florida's public health laboratories.</p>
    <ul>
      <li>Engineered and shipped 25+ features and fixes for the platform (Deno, Hono, React Router 7, TypeScript, PostgreSQL, Drizzle ORM, AWS Lambda), with hundreds of samples tracked and uploads arriving continuously.</li>
      <li>Built bidirectional data lineage linking samples, plate maps and sample sheets so lab staff can trace any sample through every sequencing stage; rolled it out behind an Unleash feature flag and retired the flag after release.</li>
      <li>Implemented single and bulk soft deletion with undo across samples, plate maps and sample sheets, with server-side rejection of writes to records already deleted.</li>
      <li>Added SAST code scanning, secret detection, dependency audits and lockfile verification to GitLab CI, resolving all critical and high severity findings before production releases.</li>
      <li>Integrating Nextflow bioinformatics pipelines with AWS HealthOmics for scalable genomic analysis, and codified database backups, deletion protection and containerized deployments in Terraform, Docker and GitLab CI.</li>
      <li>Eliminated off-by-one-day date shifts for users outside UTC by standardizing how calendar dates and date-times are parsed, backed by cross-time-zone regression tests.</li>
    </ul>
    <p><strong>WHO disease simulation platform:</strong> agent-based disease modeling platform built in partnership with Johns Hopkins.</p>
    <ul>
      <li>Designed and implemented Model Context Protocol (MCP) tools that translate natural-language requests into simulation parameters for an AI assistant, cutting simulation setup time by 80%.</li>
      <li>Built an AI assistant into the analytics page that answers questions and autonomously tunes parameters, runs new simulations and compares the results, with every figure grounded in simulation output to limit hallucination.</li>
      <li>Evaluated leading AWS Bedrock models on quality, cost and latency, and split the assistant into three stages with a model each: request classification, MCP tool calling and answer generation.</li>
      <li>Built the backend of an agent-based Wells-Riley disease modeling platform, orchestrating Python simulations on AWS Batch with DynamoDB state tracking and real-time GraphQL subscriptions for side-by-side intervention versus control analysis.</li>
      <li>Reduced time-series retrieval time by 60% by consolidating multiple GraphQL/DynamoDB queries into a single S3 object fetch routed through AWS Lambda to React/TypeScript clients.</li>
      <li>Automated ingestion of 4 public health datasets with Python crawlers and geospatial matching (91% mapping accuracy, 40% less manual handling), and built the WHO Intervention Manager processing 10M+ US Census household records.</li>
      <li>Expanded automated tests with Pytest and Selenium, raising test coverage by 30% and reducing production bugs by 20%.</li>
    </ul>
    <p><strong>Production support:</strong> maintain reliability for both live platforms: monitor system health, triage and resolve live defects, upgrade dependencies and remediate newly disclosed security vulnerabilities within half a day.</p>
  </details>
</div>
<div class="experience-card" id="km-advisors">
  <div class="xp-head">
    <h3>K&M Advisors</h3>
    <span class="xp-date">Jun 2025 - Jul 2025</span>
  </div>
  <p class="xp-role"><b>Software Developer Intern</b> · Bethesda, MD</p>
  <div class="xp-metrics">
    <div class="xp-metric"><b>7%</b><span>closer to actual summer peak load than a competing external forecast</span></div>
    <div class="xp-metric"><b>~50x</b><span>faster model iteration: retraining went from yearly to near-weekly</span></div>
  </div>
  <p class="skills">
    <span>Python</span>
    <span>XGBoost</span>
    <span>LSTM</span>
    <span>Prophet</span>
    <span>FastAPI</span>
    <span>LangChain</span>
    <span>RAG</span>
    <span>SHAP</span>
    <span>Streamlit</span>
  </p>
  <details>
    <summary>Details</summary>
    <ul>
      <li>Engineered a multi-model time-series load forecasting pipeline (XGBoost, LSTM, SVR, Prophet) whose 2025 summer peak prediction was 7% closer to actual load than a competing external forecast.</li>
      <li>Deployed a RAG chatbot (FastAPI, LangChain) grounded in SHAP feature-attribution snapshots that answers natural-language questions about forecast trends and drivers.</li>
      <li>Built a Streamlit upload app that validates weather and load data and regenerates lag/rolling features, raising retrain cadence from yearly to near-weekly (~50x faster iteration).</li>
      <li>Built a metrics-governed Prophet retraining workflow that refits and promotes models only on validated improvements in MAPE and peak error, removing manual intervention.</li>
    </ul>
  </details>
</div>
<div class="experience-card" id="hull-street-energy">
  <div class="xp-head">
    <h3>Hull Street Energy</h3>
    <span class="xp-date">May 2024 - Aug 2024</span>
  </div>
  <p class="xp-role"><b>Software Developer Intern</b> · Bethesda, MD · <a href="https://hullstreetenergy.com/" target="_blank" rel="noopener">hullstreetenergy.com</a></p>
  <div class="xp-metrics">
    <div class="xp-metric"><b>70%</b><span>faster market-data queries across 200M+ PostgreSQL rows</span></div>
    <div class="xp-metric"><b>30%</b><span>lower database query volume with a Redis result cache</span></div>
    <div class="xp-metric"><b>~2 hrs</b><span>of manual calculation saved per analysis with an Excel-Python plugin</span></div>
  </div>
  <p class="skills">
    <span>PostgreSQL</span>
    <span>Redis</span>
    <span>Python</span>
    <span>xlwings</span>
    <span>openpyxl</span>
    <span>Excel Add-in</span>
    <span>LLM</span>
  </p>
  <details>
    <summary>Details</summary>
    <ul>
      <li>Accelerated multi-join portfolio and real-time market data queries across 200M+ rows by 70% through PostgreSQL table partitioning and composite/partial indexes behind an analytics dashboard.</li>
      <li>Designed a Redis result cache (hash + TTL + versioned keys) for hierarchical PostgreSQL drill-downs, reducing database query volume by 30%.</li>
      <li>Developed an Excel-Python plugin (xlwings/openpyxl) that calls Python analytics directly from spreadsheets, saving about 2 hours of manual calculation per analysis.</li>
      <li>Developed an LLM assistant integrated with the firm's proprietary market database to give analysts customized insights.</li>
      <li>Built and maintained a database and server for gas and power markets aggregating trade contracts and ICE/Platts data, with applications and Excel add-ins to visualize and analyze it.</li>
      <li>Modeled power-plant operating variables (heat rate, ramp rate, hot/warm/cold start states) to maximize gross margin.</li>
    </ul>
  </details>
</div>
<div class="experience-card" id="dearyou-health">
  <div class="xp-head">
    <h3>DearYou Health</h3>
    <span class="xp-date">Jan 2024 - May 2024</span>
  </div>
  <p class="xp-role"><b>Software Engineer</b> · Washington, DC · <a href="https://www.dearyouhealth.org/" target="_blank" rel="noopener">dearyouhealth.org</a></p>
  <div class="xp-metrics">
    <div class="xp-metric"><b>84%</b><span>lower counselor-match latency with Sentence-BERT embeddings and pgvector search</span></div>
  </div>
  <p class="skills">
    <span>React Native</span>
    <span>Firebase</span>
    <span>Sentence-BERT</span>
    <span>pgvector</span>
    <span>PostgreSQL</span>
    <span>Redis</span>
    <span>WebSockets</span>
    <span>k6</span>
  </p>
  <details>
    <summary>Details</summary>
    <p><strong>Overview:</strong> DearYou Health is a youth-powered nonprofit providing culturally-competent mental health support to underrepresented high school and college students. I worked on its student counseling match and scheduling app.</p>
    <ul>
      <li>Built a counselor-matching pipeline using Sentence-BERT survey embeddings, pgvector similarity search, Redis caching and asynchronous job queues, cutting match latency by 84%.</li>
      <li>Led React Native development of a cross-platform mental health support app that matches students with counselors.</li>
      <li>Integrated Google Calendar, Gmail and Firebase into a unified scheduling and real-time chat module.</li>
      <li>Simulated concurrent multi-user sessions with scripted WebSocket clients (k6) across parallel emulators, using mocked JWT users.</li>
    </ul>
  </details>
</div>
<div class="experience-card" id="quest2learn">
  <div class="xp-head">
    <h3>Quest2Learn</h3>
    <span class="xp-date">Jan 2023 - Oct 2023</span>
  </div>
  <p class="xp-role"><b>Software and UI/UX Engineer</b> · Baltimore, MD · <a href="https://www.q2l.app/" target="_blank" rel="noopener">q2l.app</a></p>
  <div class="xp-metrics">
    <div class="xp-metric"><b>6</b><span>remote-learning modules developed with CUHK in Hong Kong</span></div>
    <div class="xp-metric"><b>$20K</b><span>in funding from the Dean's Design and Singhal Family Entrepreneurship awards</span></div>
  </div>
  <p class="skills">
    <span>Unity</span>
    <span>AR</span>
    <span>UI/UX</span>
  </p>
  <details>
    <summary>Details</summary>
    <p><strong>Overview:</strong> Quest2Learn transforms any environment into an immersive science laboratory through augmented reality.</p>
    <ul>
      <li>Developed interactive science labs in Unity that let students practice laboratory techniques in an immersive virtual environment.</li>
      <li>Built prototypes including sample AR units and app mockups to explore features and iterate on the design.</li>
      <li>Collaborated with CUHK in Hong Kong to develop 6 user-centered learning modules for remote students.</li>
    </ul>
  </details>
</div>
</div>

## <span id="projects">Research & Projects</span>

<div class="timeline">
<div class="experience-card" id="delineo">
  <div class="xp-head">
    <h3>JHU Delineo: Spatial Disease Simulation with AWS</h3>
    <span class="xp-date">Aug 2023 - Dec 2024</span>
  </div>
  <p class="xp-role"><b>Johns Hopkins research project</b> · <a href="https://github.com/Delineo-Disease-Modeling" target="_blank" rel="noopener">GitHub</a></p>
  <div class="xp-metrics">
    <div class="xp-metric"><b>AWS Blog</b><span>co-author of a featured post on the AWS Physical AI Blog</span></div>
    <div class="xp-metric"><b>30%</b><span>better infection-modeling accuracy in confined environments</span></div>
    <div class="xp-metric"><b>Award</b><span>JHU 2024 Dean's Design Award for the poster on this work</span></div>
  </div>
  <a href="https://aws.amazon.com/blogs/physical-ai/modeling-infectious-disease-propagation-in-airports-using-spatial-simulations-on-aws/" class="featured-link" target="_blank" rel="noopener">Read the post on the AWS Physical AI Blog &rarr;</a>
  <p class="skills">
    <span>Unreal Engine 5</span>
    <span>MassEntity</span>
    <span>MassAI</span>
    <span>ZoneGraph</span>
    <span>Python</span>
    <span>AWS EC2 (GPU)</span>
    <span>Amazon S3</span>
  </p>
  <details>
    <summary>Details and demo video</summary>
    <p><strong>Overview:</strong> The Delineo Disease Modeling Project at Johns Hopkins models how infectious disease spreads through a population and how interventions change the outcome. With AWS, we built a 3D simulation of crowd movement and infection spread inside an airport to pinpoint transmission hotspots.</p>
    <ul>
      <li>Co-authored <a href="https://aws.amazon.com/blogs/physical-ai/modeling-infectious-disease-propagation-in-airports-using-spatial-simulations-on-aws/" target="_blank" rel="noopener">"Modeling Infectious Disease Propagation in Airports Using Spatial Simulations on AWS"</a> (AWS Physical AI Blog, August 2024) with AWS and Johns Hopkins collaborators, covering how the simulations run on EC2 GPU instances (g5.24xlarge) with Amazon S3 for data storage and analysis.</li>
      <li>Extended the Wells-Riley infection model with close-contact dynamics, mask filtration rates and airflow conditions, improving modeling accuracy in confined environments by 30%.</li>
      <li>Integrated Unreal Engine 5's MassEntity, MassAI and ZoneGraph frameworks, in collaboration with AWS, to simulate 3D crowd movement and infection spread in airports.</li>
    </ul>
    <p>Demo of the airport simulation running with AWS:</p>
    <video controls width="300">
      <source src="predefined_path_spawn.mp4" type="video/mp4">
    </video>
  </details>
</div>
<div class="experience-card" id="vectorcam">
  <div class="xp-head">
    <h3>JHU CBID VectorCam</h3>
    <span class="xp-date">Jun 2023 - Aug 2023</span>
  </div>
  <p class="xp-role"><b>Mosquito surveillance app</b> · <a href="https://cbidvectorcam.wordpress.com/" target="_blank" rel="noopener">Project site</a></p>
  <div class="xp-metrics">
    <div class="xp-metric"><b>40%</b><span>better mosquito classification accuracy with YOLO-based image processing</span></div>
  </div>
  <p class="skills">
    <span>Java</span>
    <span>Android Studio</span>
    <span>YOLO</span>
    <span>Computer Vision</span>
  </p>
  <details>
    <summary>Details</summary>
    <p><strong>Overview:</strong> A portable, easy-to-use field tool that allows entomologists to accurately speciate different mosquito species to help malaria intervention efforts.</p>
    <ul>
      <li>Implemented YOLO-based image processing for rapid mosquito analysis, improving classification accuracy by 40%.</li>
      <li>Built an Android app (Java, Android Studio) for mosquito vector surveillance supporting malaria prevention in sub-Saharan Africa.</li>
    </ul>
  </details>
</div>
<div class="experience-card" id="visualscore">
  <div class="xp-head">
    <h3>VisualScore</h3>
    <span class="xp-date">Mar 2024 - Jun 2024</span>
  </div>
  <p class="xp-role"><b>Open-source sheet music editor</b> · <a href="https://visual-score.com/" target="_blank" rel="noopener">visual-score.com</a></p>
  <p class="skills">
    <span>Python</span>
    <span>neoscore</span>
    <span>Open Source</span>
  </p>
  <details>
    <summary>Details</summary>
    <ul>
      <li>Started an open-source digital sheet-music project under JHU OSPO's FOSSProF program, supported by the Peabody Launch Grant.</li>
      <li>Built a drag-and-drop score editor on the neoscore Python library.</li>
    </ul>
  </details>
</div>
<div class="experience-card" id="nlp-tagging">
  <div class="xp-head">
    <h3>NLP Tagging Project</h3>
    <span class="xp-date">Oct 2023 - Nov 2023</span>
  </div>
  <p class="xp-role"><b>Sequence tagging</b> · <a href="https://github.com/michellewww/NLP-HW6-Tagging" target="_blank" rel="noopener">GitHub</a></p>
  <div class="xp-metrics">
    <div class="xp-metric"><b>95%+</b><span>tag-prediction accuracy with HMM and CRF taggers</span></div>
  </div>
  <p class="skills">
    <span>NLP</span>
    <span>HMM</span>
    <span>CRF</span>
    <span>Python</span>
  </p>
  <details>
    <summary>Details</summary>
    <p>Built HMM and CRF sequence taggers with biRNN context features, reaching over 95% tag-prediction accuracy.</p>
  </details>
</div>
<div class="experience-card" id="swarm">
  <div class="xp-head">
    <h3>Swarm Intelligence Simulation with Robotarium</h3>
    <span class="xp-date">Feb 2024</span>
  </div>
  <p class="skills">
    <span>MATLAB</span>
    <span>Robotarium</span>
  </p>
  <details>
    <summary>Details and demo video</summary>
    <p>The Swarm Intelligence Simulation Project focuses on the simulation of complex swarm behaviors among robots, leveraging MATLAB and the Robotarium toolkit. It explores the intricate dynamics of repulsion, orientation, and attraction within artificial swarm intelligence systems.</p>
    <video controls width="300">
      <source src="robotarium.mov" type="video/mp4">
    </video>
  </details>
</div>
<div class="experience-card" id="chat-room">
  <div class="xp-head">
    <h3>Chat Room</h3>
    <span class="xp-date">Apr 2023</span>
  </div>
  <p class="skills">
    <span>C++</span>
  </p>
  <details>
    <summary>Details and screenshot</summary>
    <p>The chat client program delivers real-time, synchronous communication through TCP/IP protocol, ensuring robust and efficient message exchanges. Advanced synchronization techniques, including mutexes, guard objects, and semaphores, are employed to maintain harmony between multiple threads.</p>
    <img src="chatroom.png" alt="chatroom demonstration">
  </details>
</div>
<div class="experience-card" id="where2eat">
  <div class="xp-head">
    <h3>Where2Eat</h3>
    <span class="xp-date">Feb 2023 - May 2023</span>
  </div>
  <p class="skills">
    <span>Java</span>
    <span>Android Studio</span>
  </p>
  <details>
    <summary>Details</summary>
    <ul>
      <li>Streamlines group meal planning by recommending dining spots based on collective preferences, eliminating repetitive communication.</li>
      <li>Utilizes advanced analysis of individual preferences within any group (friends, colleagues) to ensure an optimal dining experience for all.</li>
    </ul>
  </details>
</div>
</div>

## <span id="teaching">Teaching</span>

<div class="timeline">
<div class="experience-card" id="ca-databases">
  <div class="xp-head">
    <h3>Course Assistant: Databases</h3>
    <span class="xp-date">Aug 2024 - Dec 2024</span>
  </div>
  <p class="xp-role"><b>Johns Hopkins University</b></p>
  <div class="xp-metrics">
    <div class="xp-metric"><b>40+</b><span>students guided in weekly office hours</span></div>
    <div class="xp-metric"><b>~100</b><span>students in the class I graded for</span></div>
  </div>
  <p class="skills">
    <span>SQL</span>
    <span>Database Design</span>
  </p>
  <details>
    <summary>Details</summary>
    <ul>
      <li>Developed homework assignments and grading rubrics with the professor.</li>
      <li>Held weekly office hours guiding 40+ students with Socratic methods.</li>
      <li>Gave feedback on SQL queries, database design and theory.</li>
      <li>Graded assignments for a class of about 100 students.</li>
    </ul>
  </details>
</div>
<div class="experience-card" id="ca-uima">
  <div class="xp-head">
    <h3>Course Assistant: User Interface & Mobile Applications</h3>
    <span class="xp-date">Jan 2024 - May 2024</span>
  </div>
  <p class="xp-role"><b>Johns Hopkins University</b></p>
  <div class="xp-metrics">
    <div class="xp-metric"><b>3</b><span>student teams mentored through full-cycle mobile app development</span></div>
    <div class="xp-metric"><b>80+</b><span>students whose app assignments I evaluated</span></div>
  </div>
  <p class="skills">
    <span>Java</span>
    <span>Android Studio</span>
    <span>Firebase</span>
    <span>Figma</span>
  </p>
  <details>
    <summary>Details</summary>
    <ul>
      <li>Mentored 3 student teams through full-cycle mobile app development.</li>
      <li>Gave technical guidance on UI/UX design, including low- and high-fidelity prototypes.</li>
      <li>Evaluated 2 mobile app assignments for 80+ students.</li>
      <li>Ran weekly project consultations and assessed final projects and presentations.</li>
    </ul>
  </details>
</div>
</div>

## <span id="awards">Awards</span>

<ul class="awards-list">
  <li><strong>JHU 2024 Dean's Design Award</strong> for the poster on modeling infectious disease spread in airports with spatial simulations on AWS (Delineo).</li>
  <li><strong>2023 Dean’s Design Award and Singhal Family Entrepreneurship Award</strong>, securing $20,000 in funding for Quest2Learn.</li>
  <li><strong>FastForward U Summer Incubator grant ($4,500)</strong>, Johns Hopkins University, for GooseCart, my startup: a neighborhood marketplace for local deals.</li>
  <li><strong>Presentation slot at the 2022 ASCEND conference</strong> for my proposal with Nathaniel Gordon, "Spacecraft Diagnostic Generation from Remote Sensing for OSAM Mission".</li>
</ul>
