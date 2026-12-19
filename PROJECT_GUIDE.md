# Project Guide

## Project overview

This project explores a skills-gap analysis workflow. It prepares job-posting and university-syllabus data, extracts skills from both, maps them to skills in a knowledge graph, and helps identify learning topics that may address gaps between a student's coursework and job-market requirements.

The work is organized as Jupyter notebooks and data files rather than a packaged application. The notebooks are exploratory and may rely on local paths, external services, or previously generated files.

## Workflow at a glance

1. `job_prep_and_labeling.ipynb` cleans and separates job postings by market and role category.
2. `main.ipynb` extracts skills from postings, matches them against the knowledge graph and syllabus, and prepares a student-facing skill-gap review.
3. `syllabus.ipynb` extracts and organizes skills from course descriptions and learning outcomes.
4. `build_KG.ipynb` builds knowledge-graph data from roadmap sources and exports node and edge tables.
5. `eval.ipynb` supports manual review and evaluation of extracted skills.

The CSV, spreadsheet, cache, and checkpoint files below are inputs, intermediate results, or outputs used by these notebooks.

## Files

### Notebooks

- `build_KG.ipynb` — Fetches roadmap topics, creates a skill graph in Neo4j, and exports graph nodes and relationships as CSV files. **Caution:** an early cell deletes all nodes in the connected Neo4j database; verify the database and its contents before running it.
- `eval.ipynb` — Helps create a manually reviewed sample and evaluate job-posting skill extraction, including noted limitations in extraction quality.
- `job_prep_and_labeling.ipynb` — Inspects, deduplicates, and manually categorizes Jordan and Saudi job postings, then writes role- and market-specific datasets.
- `main.ipynb` — Main experimental pipeline: extracts skills from job postings, matches job and course skills to knowledge-graph nodes, builds skill coverage and gap trees, and provides an interactive review step.
- `syllabus.ipynb` — Loads course syllabus data, extracts skills, combines course text fields, and saves the enriched syllabus spreadsheet.

### Root-level data and generated files

- `Syllabus.xlsx` — Source course catalog with course ID, name, major, description, learning outcomes, and weekly topics.
- `Syllabus_skills.csv` — CSV version of syllabus data with combined text and raw extracted-skill results.
- `Syllabus_skills2.xlsx` — Enriched syllabus workbook with extracted skill names and descriptions for each course.
- `checkpoint_progress_syllabus.json` — Root-level progress checkpoint for syllabus skill extraction; stores completed indices and results.

- `test.md` — Mermaid diagram showing an example progression from foundational programming topics through advanced topics such as LLMs and deployment.

### `Jobs/`

The CSV files in this folder contain job-posting records. Most share the same job metadata columns; filenames distinguish the market, role category, or processing stage.

- `Cloud_DevOps_Jobs_Jordan_Dataset.csv` — Jordan job postings categorized as cloud/DevOps.
- `DS_final_jordan_saudi.csv` — Combined/final data-science job dataset for Jordan and Saudi Arabia.
- `Jordan_Jobs_Dataset.csv` — General Jordan job-posting dataset.
- `KSA_Cloud_DevOps_Jobs_Dataset.csv` — Saudi Arabia job postings categorized as cloud/DevOps.
- `KSA_Cybersecurity_Jobs_Dataset.csv` — Saudi Arabia job postings categorized as cybersecurity.
- `KSA_DS_AI_Jobs_Dataset.csv` — Saudi Arabia job postings categorized as data science and AI.
- `KSA_Jobs_Dataset.csv` — General Saudi Arabia job-posting dataset.
- `KSA_Software_Web_Jobs_Dataset.csv` — Saudi Arabia job postings categorized as software/web development.
- `QA_Jobs_Jordan_Dataset.csv` — Jordan job postings categorized as quality assurance.
- `Software_Web_Jobs_Jordan_Dataset.csv` — Jordan job postings categorized as software/web development.
- `linkedin_jobs_with_skills.xlsx` — Spreadsheet export of the job-posting dataset with a raw extracted-skills field.
- `linkedin_jobs_with_skills_raw.csv` — CSV export of job postings with raw extracted skills; used as a downstream input for skill matching.

### `KG_data/`

Each roadmap has a pair of CSV files. The node file defines skills/topics; the edge file records directed relationships between them.

- `AIDS_nodes.csv` — Nodes for the AI and Data Scientist roadmap.
- `AIDS_edges.csv` — Directed relationships between AI and Data Scientist roadmap topics.
- `AIENG_nodes.csv` — Nodes for the AI Engineer roadmap.
- `AIENG_edges.csv` — Directed relationships between AI Engineer roadmap topics.
- `ML_nodes.csv` — Nodes for the Machine Learning roadmap.
- `ML_edges.csv` — Directed relationships between Machine Learning roadmap topics.
- `SQL_nodes.csv` — Nodes for the SQL roadmap.
- `SQL_edges.csv` — Directed relationships between SQL roadmap topics.

### `cache_files/`

These files support resumed notebook runs and reduce repeated embedding, description, or matching work. They are generated state, not primary source data.

- `checkpoint_progress.json` — Progress and results checkpoint for job-skill extraction.
- `checkpoint_progress_syllabus.json` — Progress and results checkpoint for syllabus-skill extraction.
- `kg_embeddings.pt` — Serialized tensor data containing knowledge-graph skill embeddings for semantic matching.
- `skill_descriptions_KG_cache.json` — Cached descriptions for knowledge-graph skills.
- `skill_descriptions_cache_job.json` — Cached descriptions for skills found in job postings.
- `student_skill_match_cache.json` — Empty cache file at the time this guide was written; it currently contains no usable JSON data.

### `__pycache__/`

- `common.cpython-311.pyc` — Python-generated bytecode cache for a `common` module. It is not the original source code and is normally recreated by Python; no corresponding `common.py` source file is present in this project inventory.

## Team handoff notes

- Review the notebooks before sharing: credentials/API keys appear to be embedded in notebook code. Revoke or rotate any exposed credentials, remove them from the notebooks, and load replacements from environment variables or a secrets manager.
- `build_KG.ipynb` connects to Neo4j and contains a graph-clearing operation. Use a dedicated development database and confirm its target before running the notebook.
- Update machine-specific absolute paths in the notebooks and confirm required Python packages and external services are available to the team.
- Confirm that the job-posting data and the SkillNER wheel may be redistributed to the intended recipients.
