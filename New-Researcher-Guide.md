<html><head></head><body><h1>New Researcher Guide</h1><p>Welcome to the <strong>Anoneurx Research Project</strong>.</p><p>This page is the starting point for anyone joining the research team. Read this page before making changes to the repository or beginning literature analysis.</p><hr><h2>1. Start Here</h2><p>Follow this order:</p><pre><code class="language-text">1. Read this page
       ↓
2. Read Research Overview
       ↓
3. Read Research Questions
       ↓
4. Read Research Gap
       ↓
5. Read Literature Review
       ↓
6. Read current Research Log
       ↓
7. Check open tasks/issues
       ↓
8. Begin assigned work
</code></pre><p>Do not start by modifying the main research documents.</p><p>First understand the research direction and current state.</p><hr><h1>2. What Are We Researching?</h1><p>The project investigates:</p><p><strong>Trust-Aware Robot Self-Assessment &amp; Reliability Monitoring</strong></p><p>The research examines how a robotic system can assess the reliability of its own information and internal processes and potentially use that reliability information during downstream decision-making.</p><p>The project currently investigates:</p><ul><li><p>Robot self-assessment</p></li><li><p>Reliability estimation</p></li><li><p>Trust-aware sensor fusion</p></li><li><p>Estimator-policy coupling</p></li><li><p>External reliability monitoring</p></li><li><p>Uncertainty estimation</p></li><li><p>Cyber-physical safety</p></li><li><p>Real-time evaluation</p></li></ul><hr><h1>3. Current Research Phase</h1><p>Always check the <strong>Research Log</strong> before beginning work.</p><p>The current phase is:</p><blockquote><p><strong>Literature &amp; Architecture Analysis</strong></p></blockquote><p>Current priority:</p><ol><li><p>Recover the existing 32-paper literature table.</p></li><li><p>Analyze each paper using the standard analysis framework.</p></li><li><p>Study the selected key papers in depth.</p></li><li><p>Identify architectural overlap.</p></li><li><p>Determine the research gap.</p></li><li><p>Design the proposed architecture.</p></li></ol><hr><h1>4. Research Principles</h1><h3>Evidence First</h3><p>Do not make research claims without evidence.</p><p>Avoid statements such as:</p><blockquote><p>"Nobody has done this before."</p></blockquote><p>Instead document:</p><blockquote><p>"The reviewed literature identified X, Y, and Z, while no reviewed system was found that demonstrated A under the specified conditions."</p></blockquote><p>Claims can change as the literature review expands.</p><hr><h3>Separate Fact From Interpretation</h3><p>Clearly distinguish:</p><p><strong>Documented fact</strong></p><p>What the paper explicitly reports.</p><p><strong>Our interpretation</strong></p><p>What we infer from the architecture or results.</p><p><strong>Research hypothesis</strong></p><p>What we want to investigate experimentally.</p><p>Do not mix these categories.</p><hr><h3>Do Not Force Novelty</h3><p>The objective is not to prove that our idea is novel at any cost.</p><p>The objective is to accurately determine:</p><pre><code class="language-text">What already exists
        +
What is missing
        +
What can be tested
</code></pre><p>If existing research overlaps with our idea, document the overlap.</p><hr><h1>5. Working With Papers</h1><p>When assigned a paper, do not only summarize the abstract.</p><p>Extract the following:</p>
Field | Required Information
-- | --
Citation | Authors, title, venue, year
Problem | What problem is addressed?
Method | What method is proposed?
Inputs | What information enters the system?
Outputs | What does it produce?
Estimator | What estimation mechanism is used?
Reliability | How is reliability/confidence calculated?
Coupling | How does reliability interact with estimation?
Policy | Does it influence behavior?
External Monitoring | Is another component monitoring reliability?
Timing | Is real-time performance evaluated?
Dataset | What data/environment is used?
Metrics | What metrics are reported?
Limitations | What limitations are reported?
Overlap | Which parts overlap with our research?

<hr><h1>6. Paper Analysis Rule</h1><p>Every paper should answer these questions:</p><h3>A. What goes in?</h3><pre><code class="language-text">Inputs
Sensors
Observations
State
Context
</code></pre><h3>B. What happens?</h3><pre><code class="language-text">Estimation
Fusion
Reliability assessment
Decision making
</code></pre><h3>C. What comes out?</h3><pre><code class="language-text">State estimate
Reliability score
Policy decision
Robot action
</code></pre><h3>D. How are the components connected?</h3><p>This is especially important.</p><p>Document whether:</p><pre><code class="language-text">Reliability
    ↓
Estimator

Reliability
    ↓
Fusion

Reliability
    ↓
Policy

Reliability
    ↓
Robot behavior
</code></pre><p>or whether the reliability estimate is only used for offline evaluation.</p><hr><h1>7. Where to Put Your Work</h1><h3>Paper analysis</h3><p>Put structured information in:</p><pre><code class="language-text">literature/papers.csv
</code></pre><p>Detailed analysis goes in:</p><pre><code class="language-text">notes/
</code></pre><h3>Research findings</h3><p>Put confirmed findings in:</p><pre><code class="language-text">research/
</code></pre><h3>Experimental results</h3><p>Put results in:</p><pre><code class="language-text">experiments/results/
</code></pre><h3>Important decisions</h3><p>Record them in:</p><pre><code class="language-text">docs/research-log.md
</code></pre><h3>References</h3><p>Update:</p><pre><code class="language-text">literature/bibliography.bib
</code></pre><hr><h1>8. Git Workflow</h1><p>Do not directly edit important files on the main branch unless authorized.</p><p>Create a branch:</p><pre><code class="language-bash">git checkout -b literature/&lt;your-name&gt;
</code></pre><p>For example:</p><pre><code class="language-bash">git checkout -b literature/paper-analysis
</code></pre><p>Make your changes, then:</p><pre><code class="language-bash">git add .
git commit -m "Add analysis of selected literature"
git push origin literature/paper-analysis
</code></pre><p>Open a Pull Request.</p><hr><h1>9. Commit Messages</h1><p>Use clear commit messages.</p><h3>Good</h3><pre><code class="language-text">Add REAL-SAP literature analysis
Update 32-paper literature matrix
Add reliability taxonomy
Document architecture overlap
Add experimental methodology
</code></pre><h3>Avoid</h3><pre><code class="language-text">update
changes
stuff
fixed
new
final
</code></pre><p>The commit history should help another researcher understand what happened.</p><hr><h1>10. Before Submitting a Pull Request</h1><p>Check:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Sources are included.</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Claims are supported.</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Paper metadata is correct.</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> No copyrighted PDF has been uploaded without permission.</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> No confidential information is included.</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> CSV/JSON formatting is valid.</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Citations are updated.</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Research conclusions are clearly distinguished from observations.</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> No unsupported novelty claim has been added.</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> README/Wiki documentation is updated if necessary.</p></li></ul><hr><h1>11. Research Communication</h1><p>When reporting a finding, use this format:</p><h3>Finding</h3><p>What was observed?</p><h3>Evidence</h3><p>Which paper, experiment, dataset, or source supports it?</p><h3>Interpretation</h3><p>What does the evidence appear to mean?</p><h3>Confidence</h3><p>How certain are we?</p><h3>Open Question</h3><p>What still needs to be verified?</p><p>Example:</p><pre><code class="language-text">Finding:
The reviewed system uses reliability information during sensor fusion.

Evidence:
Section X and Figure Y of the paper.

Interpretation:
Reliability affects the estimator, but the reviewed architecture
does not appear to pass the reliability estimate directly to the
behavior policy.

Confidence:
Medium — implementation details require further verification.

Open Question:
Does the supplementary material describe policy-level integration?
</code></pre><hr><h1>12. Do Not Delete Research History</h1><p>Research evolves.</p><p>Do not silently replace an old conclusion with a new one.</p><p>Instead record:</p><pre><code class="language-text">Previous understanding
        ↓
New evidence
        ↓
Updated understanding
        ↓
Reason for change
</code></pre><p>This makes the project scientifically traceable.</p><hr><h1>13. Collaboration Etiquette</h1><p>When working on another researcher's area:</p><ul><li><p>Read their existing work first.</p></li><li><p>Avoid overwriting their files.</p></li><li><p>Use branches and Pull Requests.</p></li><li><p>Discuss major architectural changes before implementing them.</p></li><li><p>Cite sources.</p></li><li><p>Keep discussions technical and evidence-based.</p></li><li><p>Document disagreements rather than hiding them.</p></li></ul><p>Different interpretations are normal in research.</p><hr><h1>14. What You Can Work On</h1><p>New researchers can contribute to:</p><h3>Literature</h3><ul><li><p>Finding relevant papers</p></li><li><p>Paper analysis</p></li><li><p>Literature matrix</p></li><li><p>Reference management</p></li><li><p>Architecture comparison</p></li></ul><h3>Engineering</h3><ul><li><p>Prototype implementation</p></li><li><p>Simulation</p></li><li><p>Evaluation scripts</p></li><li><p>Data processing</p></li><li><p>Visualization</p></li></ul><h3>Research</h3><ul><li><p>Hypothesis development</p></li><li><p>Experimental design</p></li><li><p>Metrics</p></li><li><p>Failure analysis</p></li><li><p>Reproducibility</p></li></ul><h3>Documentation</h3><ul><li><p>Research notes</p></li><li><p>Diagrams</p></li><li><p>Wiki documentation</p></li><li><p>Experiment records</p></li></ul><hr><h1>15. Current Priority Tasks</h1><p>Check the GitHub Issues/Projects board for assigned tasks.</p><p>If no task is assigned, do not independently redefine the research direction.</p><p>Ask for an assignment or work on an explicitly marked open task.</p><hr><h1>16. Confidentiality &amp; Data</h1><p>Do not upload:</p><ul><li><p>Private credentials</p></li><li><p>API keys</p></li><li><p>Passwords</p></li><li><p>Personal information</p></li><li><p>Confidential correspondence</p></li><li><p>Restricted datasets</p></li><li><p>Copyrighted papers without redistribution permission</p></li></ul><p>Use <code>.gitignore</code> for local secrets and generated files.</p><hr><h1>17. Definition of Done</h1><p>A research task is complete when:</p><pre><code class="language-text">Work completed
      +
Evidence documented
      +
Sources recorded
      +
Results reproducible
      +
Changes reviewed
      +
Research log updated
</code></pre><p>A task is not considered complete simply because code or notes have been added.</p><hr><h1>18. Final Rule</h1><blockquote><p><strong>Understand → Verify → Document → Discuss → Implement</strong></p></blockquote><p>Do not optimize for speed at the cost of research accuracy.</p><p>The purpose of this repository is not only to produce a working system. It is to maintain a reproducible and auditable record of how the research was conducted.</p><hr><h2>Welcome to Anoneurx Research</h2><p>Your contribution becomes part of the project's research record.</p><p>Start with the <strong>Research Overview</strong>, then check the <strong>Research Log</strong> and your assigned task.</p></body></html>