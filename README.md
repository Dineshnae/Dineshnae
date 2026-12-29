<a href="https://dineshnae.github.io/"><img src="assets/banner.png" width="100%" alt="Dinesh Natarajan. I write engineering tasks for AI agents, and graders that check the physics."></a>

Mechanical CAD, structures, FEA and CFD, for evaluation and reinforcement learning. Each task comes with a reference solution, a Docker environment and a Python grader. Then I look for ways to pass it without doing the engineering. I close them, and name the ones that stay open.

**[Portfolio](https://dineshnae.github.io/)** · **[CV](./Dinesh_Natarajan_CV.pdf)** · **[LinkedIn](https://linkedin.com/in/dinesh-natarajan-baaa95206)** · **[dineshnatarajan02@gmail.com](mailto:dineshnatarajan02@gmail.com)**

Aerospace engineer (MSc, University of Salford), based in Bengaluru, India. Available 20 or more hours a week, with at least 4 hours of daily overlap with US Pacific time.

## Two open benchmarks

<a href="https://github.com/Dineshnae/aerotrace-engineering-agent-evals"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/aerotrace-dark.png"><img src="assets/aerotrace-light.png" align="right" width="400" alt="Case AT-012: the model answered plus 0.45 millimetres where minus 0.45 is right. Seven of eight gates passed, so the answer was not accepted"></picture></a>
<h3><a href="https://github.com/Dineshnae/aerotrace-engineering-agent-evals">AEROTRACE</a></h3>
<p>Can an agent find the released geometry, compute every load case, and decide PASS, FAIL or HOLD? HOLD is right when the evidence is incomplete or contradictory, or when the beam formula does not apply. 28 synthetic structural reviews, two for each of 14 traps.</p>
<ul>
<li>A strict grader with eight gates catches 183 of 183 planted errors of nine kinds</li>
<li>168 graded trials of two OpenAI models on 6 November 2026: every decision was right</li>
<li>Grading the whole answer still found two wrong numbers</li>
<li>Scores this close to the ceiling rank no models, and all cases are public</li>
</ul>
<p><a href="https://dineshnae.github.io/#aerotrace">Try the grader in the browser</a> · <a href="https://dineshnae.github.io/aerotrace-engineering-agent-evals/">Benchmark site</a> · <a href="https://github.com/Dineshnae/aerotrace-engineering-agent-evals/blob/main/docs/LIVE_RESULTS.md">Study of 168 trials</a> · <a href="https://github.com/Dineshnae/aerotrace-engineering-agent-evals/blob/main/docs/MODEL_CARD.md">How it was made</a></p>
<br clear="both">
<a href="https://github.com/Dineshnae/m6-lab"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/m6-lab-dark.png"><img src="assets/m6-lab-light.png" align="right" width="400" alt="Pressure around the ONERA M6 wing at 65 percent of the half span: the simulated lines follow the wind-tunnel points"></picture></a>
<h3><a href="https://github.com/Dineshnae/m6-lab">M6 Lab</a></h3>
<p>Can an agent run a wing simulation, and can it tell whether one can be trusted? Two graded tasks on a wing made for them, beside a simulation of the ONERA M6 wing: 85 runs on five grids, checked against 30 published wind-tunnel tests (AGARD AR-138, 1979).</p>
<ul>
<li>RMS error in pressure coefficient 0.064 in the standard test; NASA's codes reach 0.063 to 0.065 on their finest grids</li>
<li>Accuracy limits were fixed before the runs. Of the eight with a verdict, three were met and five missed; all are published</li>
<li>In the two tasks four Claude models solved 6 of 8 trials, 4 of 8 before the limits of one task were corrected in the open</li>
<li>What decided the wing task: with the settings of its own example the solver writes the friction at the wall a quarter too low on the finest grid, and nothing warns about it. Two of the four models handed that number in</li>
<li>38 of 42 kinds of wrong answers and shortcuts are stopped; the other four are listed with the reason</li>
</ul>
<p>Briefs, graders and a practice set are public; real inputs, references and submissions are not.</p>
<p><a href="https://dineshnae.github.io/m6-lab/">3D web app</a> · <a href="https://github.com/Dineshnae/m6-lab/tree/main/bench">Tasks and graders</a> · <a href="https://github.com/Dineshnae/m6-lab/blob/main/report/VALIDATION_REPORT.md">Validation report</a> · <a href="https://github.com/Dineshnae/m6-lab#how-it-was-made">How it was made</a></p>
<br clear="both">

## What a finished task contains

Tasks for clients, all CAD tasks among them, are confidential and not shown. These examples come from my open projects AEROTRACE and M6 Lab ([how it was made](https://github.com/Dineshnae/m6-lab#how-it-was-made)); evaluators get the private reference solutions of M6 Lab on request.

| Part | What it does | Example |
|---|---|---|
| Problem statement | Reads like a work order from an engineering office: inputs, units, limits, output files and what is graded. | [Brief of an audit](https://github.com/Dineshnae/m6-lab/blob/main/bench/tasks/cfd-result-audit/instruction.md) |
| Reference solution | Checked against a measurement, a second solver or a closed-form solution. Scores 1.0 on its own grader. | [Validation report of the solver](https://github.com/Dineshnae/m6-lab/blob/main/report/VALIDATION_REPORT.md) |
| Environment | A Docker image with pinned versions and fixed limits for time, CPUs and network. | [Solver image](https://github.com/Dineshnae/m6-lab/blob/main/bench/images/agent/Dockerfile) |
| Grader | Deterministic Python that recomputes the result from the files the agent leaves. It judges the result, not the method, and is tried against several right answers. | [Grader of the wing task](https://github.com/Dineshnae/m6-lab/blob/main/bench/tasks/transonic-wing-cfd/tests/grade.py) |
| Reward-hacking tests | Wrong, lazy and dishonest answers with their scores, and those that still pass, with the reason. | [Card of the wing task](https://github.com/Dineshnae/m6-lab/blob/main/bench/tasks/transonic-wing-cfd/README.md) |
| Trial report | What current models scored, where they failed, and what the numbers do not show. | [Study of 168 trials](https://github.com/Dineshnae/aerotrace-engineering-agent-evals/blob/main/docs/LIVE_RESULTS.md) |

## Engineering projects

| Project | Result | Tools |
|---|---|---|
| [Aircraft engine bracket](https://github.com/Dineshnae/engine-bracket-fea-ansys) | MSc dissertation, 2023, extended in 2026: 22% lighter at a factor of safety of 1.73; GD&T scheme to ASME Y14.5-2018; pin-bore height ±0.206 mm RSS against ±0.30 mm allowed, ±0.35 mm in the worst case | PTC Creo, ANSYS Mechanical, CATIA V5, Siemens Teamcenter |
| [Twin-boom surveillance UAV](https://github.com/Dineshnae/twin-boom-uav-design) | MSc group project, 2022: from requirements to a 3D-printed model in a team of three; design with 2.2 m span and 2.8 kg take-off weight | SolidWorks, XFLR5, CATIA V5 |
| [Cessna 172 flight dynamics](https://github.com/Dineshnae/aircraft-flight-dynamics-cessna172) | Short period of 5.60 rad/s with a damping ratio of 0.58, meets the short-period criteria of MIL-F-8785C; [results page](https://dineshnae.github.io/aircraft-flight-dynamics-cessna172/) | MATLAB, Simulink |
| [ReconLoop](https://github.com/Dineshnae/reconloop) · [demo](https://huggingface.co/spaces/dn2066/reconloop) | Matches payments, invoices and bank records. No wrong link by its rules on 20 held-out synthetic batches; a model may only break ties, tested with a mock, not graded; 83 tests | Python, Gradio, GitHub Actions |

## Experience

| When | Role |
|---|---|
| Nov 2026 to present | **Engineering Expert (contract)**, Turing |
| Sep 2026 to present | **AI Trainer, Mechanical and Aerospace Engineering Expert (contract)**, Handshake AI Fellowship. Eleven expert tasks accepted after multi-stage review, in mechanical CAD, structures and the analysis of test data |
| Sep to Nov 2026 | **Aerospace Engineering Expert, AI Training (contract)**, Innodata Inc., via Upwork |
| Jun to Sep 2026 | **Reinforcement Learning Task Author, Engineering Simulation (contract)**, Alignerr (Labelbox). CFD tasks in OpenFOAM and structural-dynamics tasks in OpenSeesPy |
| Oct 2025 to May 2026 | **Career break**: return from the United Kingdom to India; Machine Learning Specialization and Airbus Supply Chain Specialist completed |
| May 2023 to Sep 2025 | **Procurement and Inventory Operations Supervisor**, Tops, Manchester |
| Oct 2020 to Apr 2021 | **Product Design Engineer (intern)**, Black Space Research and Development. Finite-element model of a truck rear underrun guard |

**Education:** MSc Aerospace Engineering, University of Salford, 2023. BTech Aerospace Engineering, Karunya Institute of Technology and Sciences, 2021.

**Certificates:** HAI Rubrics Academy, Handshake AI, 2026. Machine Learning Specialization, DeepLearning.AI and Stanford Online, 2026. [Airbus Supply Chain Specialist](./Airbus_supply_chain_specialist.pdf), Airbus Beyond on Coursera, 2026. [Master Diploma in Product Design](./cadd_product_design_diploma.pdf), CADD Centre, 2022.

Open to contract and full-time work in AI evaluation, engineering simulation and CAD, remote or in Bengaluru.
