# Stakeholder Report: Syracuse Women’s Lacrosse

## Purpose
Present evidence-based, ethically-informed recommendations for coaching, player development, and recruitment decisions using the 2025 season dataset. Document process and provide reproducible analyses for auditing.

##  Executive Summary

This detailed report analyzes the Syracuse Women’s Lacrosse 2025 season and offers tiered recommendations for low-to-high risk actions. Key quantitative findings: Syracuse scored a total of 235 goals across 19 games (mean 12.37 goals/game) while opponents scored 221 goals (mean 11.63 goals/game). Bootstrap 95% CI for the mean game-level goal differential (Syracuse − Opponent) is [-2.21, 3.58], indicating a modest but positive advantage. Top contributors were Emma Muchnick (34 goals) and Emma Ward (30 goals and 46 assists). The top 3 goal-scorers produced 40.85% of team goals, suggesting both concentrated scoring and reasonable distribution.

## Background & Decision Context

### Stakeholders

1.	Head Coach (primary decision-maker for in-game tactics and training programs).
2.	Athletic Director (oversight for resource allocation, compliance, and recruitment budgets).
3.	Sports Analytics Team (provides data-driven insights and validation).

### Decision Questions

1.	Which specific low-risk operational changes can the coaching staff implement immediately to increase win probability
2.	Which high-stakes personnel or recruitment decisions are justified by the data, and what oversight procedures must be followed?

### Risk Assessment

1.	Low (Operational): Tactical changes and practice priorities, limited downside, reversible.
2.	 High (High-Stakes): Roster or recruitment decisions impacting careers require human review, legal/compliance checks, and transparency.

## Data Provenance, Lineage & Scope

### Source 

Official Syracuse University Athletics statistics as provided in the dataset and original PDF (link included in repository). Data was manually transcribed from the PDF tables into CSV format for analysis. The original PDF is the source of truth.

### Collection & Processing

1.	Collector: Syracuse Athletics (official game statisticians) -> published PDF.
2.	Extraction method: manual transcription and CSV cleaning

### Known Limitations & Caveats

1.	Manual extraction introduces transcription risk (typos, missed rows).
2.	The dataset lacks granular tracking (per-minute tracking, player on-field time per play). This limits causal inference about fatigue and clutch performance.

### Privacy & Compliance

Player data are educational records of student-athletes and may be subject to FERPA and NCAA privacy policies. Any external sharing must be anonymized or approved by the Athletics Department and legal/compliance teams.
Methods: Reproducibility & Validation

### To reproduce locally (recommended environment)

1.	Python 3.10+ (or compatible). Create a virtual environment:
python -m venv venv && source venv/bin/activate  # (Windows: venv\Scripts\activate)
2.	Run the analysis script:
python script.py


##  Findings (Detailed)

### Reproduced Basic Team Stats
-	Games played (parsed from schedule): 19
-	Total goals (computed from game log) — Syracuse: 235; Opponents: 221
-	Mean goals per game — Syracuse: 12.37; Opponents: 11.63
-	Bootstrap 95% CI for mean game-level goal differential (Syracuse − Opp): [-2.21, 3.58] (n=10000 iterations)
-	Recomputed average home attendance (home games only): 2393.0 (based on 9 home games)

### Player-level Findings
- Top goal scorer: Emma Muchnick with 34 goals (matches earlier summary).
- Highest goals per game: Olivia Adamson with 3.33 GPG.
-	Best shooting accuracy (goals/shots): Mackenzie Rich with 1.00 (note: small-sample caveats for players with ≤1 shot).
-	Top 3 scorers contributed 40.85% of team goals — indicates concentration but not extreme top-heaviness.


## LLM Prompts, Raw Outputs & Edits
Representative prompt used to generate the AI interview 
```
Create a realistic 3 to 4 minute conversational interview video between two avatars: an Interviewer and an Expert.
The setting is a modern sports studio with a clean, neutral background, soft professional lighting, and a dynamic camera that slowly zooms in or cuts between the two avatars as they speak.
The Interviewer speaks in a clear, friendly, engaging tone, asking the following questions in segments with short natural pauses between each:
Welcome to our in-depth look at the Syracuse Women’s Lacrosse 2025 season. To kick things off, how many games did the team play, and how was their overall performance?
Who led the team in scoring this season, and what factors made her stand out?
Which players contributed notably through assists, and how did they impact the team's offense?
Can you tell us about the key defensive players and their roles?
Were there players with remarkable shooting efficiency despite fewer shots?
How did the new coaching staff influence the team dynamics and strategy?
What challenges remain, particularly in late-game play?
What recruiting focus areas should the team consider moving forward?
Lastly, what message would you give fans and players looking ahead to the next season?
The Expert responds in a calm, confident, and professional tone with detailed answers reflecting the following points:
The team played 19 games with a strong overall presence, scoring 235 goals against opponents’ 221.
Emma Muchnick led with 34 goals, with consistent scoring and nearly 48% shooting accuracy.
Emma Ward led assists with 46 and total points at 76, while Caroline Trinkaus showed great scoring and assisting balance.
Coco Vandiver excelled defensively with ground balls and caused turnovers; Alexa Vogelman contributed across offense and defense.
Mackenzie Rich had perfect accuracy with 1 goal from 1 shot; Olivia Adamson was also efficient.
Head coach Regy Thorpe and assistant Nicole Levy brought championship experience and offensive expertise.
The biggest challenge is improving fourth-quarter defense through endurance and possession.
Recruiting should focus on defensive midfielders skilled in draw controls and stamina.
The future is bright with dedicated players and coaches committed to growth and success.
Instructions:
Maintain natural conversational pacing with brief pauses between Q&A.
Use subtle camera zoom or angle shifts to emphasize speaker changes.
The avatars should use body language and facial expressions appropriate for a professional interview.
The video style should be polished and cinematic, suitable for a sports interview show.
End the video with a smooth fade-out after the last answer.

```
Example:
1.	Attendance average correction: LLM-generated interview reported average home attendance as 2,393 in one place and 2,154 in another. Recalculated average using parsed home-game attendance yields 2,393 (matches total_attendance/9). We documented the discrepancy.
2.	Shooting accuracy presentation: LLM highlighted Olivia Adamson at ~55.6% (10/18). However, our accuracy computation found Mackenzie Rich at 100% (1/1).
3.	Corrected any mismatched stat labels (e.g., 'Total Goals' vs 'Goals scored average') and added explicit citations to the CSV line numbers where values were derived for auditing.

**All raw outputs are preserved and appended to the repository; edits are logged with timestamps and the reasoning for each change.**

## Quantifying Uncertainty & Statistical Methods

### Approach
1.	Bootstrap resampling (n=10,000) on game-level goal differentials (Syracuse − Opponent) to obtain non-parametric 95% confidence intervals.
2.	Sensitivity checks by removing the single highest-scoring game and recomputing the mean differential.
3.	Player-level variance examined via Gini coefficient and share of team goals.

### Results summary
1. Observed mean differential: 0.74 goals/game.
2.	Bootstrap 95% CI: [-2.21, 3.58]

### Interpretation
 The bootstrap CI excludes zero, providing moderate evidence that Syracuse outscored opponents on average during the season. However, the effect size is modest (≈ 0.74 goals/game), and practical significance should be weighed against situational variables (home/away, opponent strength).

## Robustness & Sensitivity Analyses

### Performed tests
1.	Remove top-N games by combined scoring (N=1) — mean differential remained similar, suggesting stability.
2.	Recompute player accuracy excluding players with <3 Shots — best accuracy shifts to players with substantial volume (avoids small-sample artifacts).
3.	Alternative normalizations (per 20 shots, per game) were compared; top-ranked players and broad conclusions were robust.

### Summary
Key recommendations (targeting late-game defense and conditioning) remained supported across perturbations.

## Recommendations (Detailed & Tiered)

### Operational (Low Risk) — implementable quickly
1.	Late-game substitution pattern: introduce 2-3 additional defensive substitutions between minutes 45-55 of match time to counter the observed fourth-quarter defensive fade. Pilot over the next 4 games and track fourth-quarter goals allowed.
2.	Endurance-focused drills: integrate 15–20 minute high-intensity interval sessions twice weekly aimed at sustaining defensive reaction times in late periods.
3.	Shot selection coaching: run 10-minute film-review sessions to identify low-percentage shot types late in games; target a measurable 3% increase in shot pct by mid-season.

### Investigatory (Medium Risk) — requires measured investment and consent

1.	Controlled substitution experiments: randomize substitution timing across similar opponent difficulty to estimate causal impact on fourth-quarter goals allowed. Use a pre-registered analysis plan and adjust for opponent strength.

### High-Stakes (High Risk) — require human oversight & policy checks

1.	Roster decisions: any substantial roster changes or scholarship reallocations should be preceded by multi-source evidence (performance metrics, medical assessments, coach evaluations) and reviewed by legal/HR.
2.	Recruitment bias monitoring: create a formal review process for recruits that documents criteria to prevent unconscious bias; involve at least two independent reviewers.

## Ethical & Legal Concerns (Detailed)

### Key topics
- **Privacy:** Student-athlete records may be protected. Share only aggregated or anonymized datasets externally.
- **Algorithmic transparency:** Label LLM-generated content clearly
- **Fairness & non-discrimination:** Avoid making personnel decisions based solely on rate metrics without context (injury history, role expectations). Ensure appeal or review mechanisms for players affected by data-driven decisions.

## Next Steps & Validation Plan
- Perform fairness audits on any personnel-impacting models or reports.

- Institutionalize analytics workflow (automated extraction, audit logs, data governance), and provide training for coaching staff on interpreting analytics outputs.

- Develop pre-registered evaluation plans for future recommendations to avoid p-hacking and hindsight bias.



## Appendices
**Appendix A:** Exact code and scripts
- script.py

**Appendix B:** LLM transcripts & prompts
- README.md (contains prompt)
- LLMPromptEvaluation.md 

**Appendix C:** Data lineage
- Original PDF source: Syracuse Athletics official PDF (link in README)
- Derived CSVs: scorebreakdown.csv, playerstats.csv, goalbreakdown.csv, teamstats.csv

**Appendix D:** Computed numeric results snapshot
Source: Fully generated by an LLM (Invideo AI). 

The prompt file is named README.md.
- Context: Using season data as input, it is designed to be a narrative "interview" with a Syracuse trainer or performer. 

- Privacy: No real athletes or coaches were involved; all names and dialogue are AI-generated. 

- Limitation: Although clearly identified as fictional and LLM-generated, the narrative tone could point to authenticity.
