# Skills Gap Analysis Project

This experimental Jupyter and Neo4j project analyzes skills mentioned in job postings, compares them with skills taught in university courses and technical roadmaps, and presents learning gaps through an interactive interface.

## Project structure

```text
scraper/
├── notebooks/                 # Analysis and build workflows
├── data/
│   ├── LinkedinData/          # Raw LinkedIn scraper CSV exports
│   ├── jobs/
│   │   ├── input/             # Jobs queued for processing
│   │   └── processed/         # Extraction results and market datasets
│   ├── knowledge_graph/       # Knowledge graph node exports
│   └── syllabus/
│       ├── raw/               # Original syllabus files
│       └── processed/         # Syllabus enriched with extracted skills
├── cache/
│   ├── build_kg/              # Reusable data for knowledge graph generation
│   ├── course_matching/       # Matching decisions and embeddings
│   └── syllabus/              # Syllabus extraction checkpoint
├── mapped_skills/             # Market/course skill-to-roadmap mappings
├── archive/                   # Historical or non-runtime outputs
├── index.html                 # Interactive planner interface
└── prompt_v3.txt              # Job classification and skill extraction prompt
```

The notebooks locate the repository root from their initial setup cell and use it as the working directory. Run the notebooks from this project, not from an unrelated working directory.

## Recommended workflow

1. `notebooks/build_KG.ipynb` — builds or updates knowledge graph data and node descriptions.
2. `notebooks/syllabus.ipynb` — reads the source syllabus and extracts course skills.
3. `notebooks/job_prep_and_labeling.ipynb` — prepares job postings, extracts classifications and skills, and creates market datasets.
4. `notebooks/KG_course_matching.ipynb` — maps course skills to knowledge graph nodes.
5. `notebooks/planner.ipynb` — serves the skill coverage planner and its `index.html` interface.
6. `notebooks/stage.ipynb` — optional step for assigning Data Science topics to learning stages.
7. `notebooks/eval.ipynb` — separate manual evaluation workflow; not required to run the planner.

## Notebooks

| Notebook | Purpose and contents |
|---|---|
| `notebooks/build_KG.ipynb` | Fetches roadmap topics, prepares nodes and descriptions, and interacts with Neo4j. Exports `data/knowledge_graph/all_nodes.csv` and uses `cache/build_kg/`. |
| `notebooks/syllabus.ipynb` | Reads source files from `data/syllabus/raw/`, combines syllabus text, extracts course skills, and saves `data/syllabus/processed/courses_with_skills_final.csv`. |
| `notebooks/job_prep_and_labeling.ipynb` | Reads all CSV files from `data/LinkedinData/`, combines and deduplicates job postings, creates the processing queue, calls a model to classify jobs and extract skills, and generates market datasets. |
| `notebooks/KG_course_matching.ipynb` | Matches syllabus skills to roadmap nodes using keyword and semantic matching plus model review. Saves results under `mapped_skills/` or `archive/` and uses matching caches. |
| `notebooks/planner.ipynb` | Implements university coverage and market-skill logic, API endpoints, and writes or updates `index.html`. Uses market datasets and `mapped_skills/market_skills_mapped.json`. |
| `notebooks/stage.ipynb` | Assigns Data Science plan topics and market skills to learning stages; writes `data/processed/stages_ds.json`. Requires Planner functions and the model client to be available in the same Python session. |
| `notebooks/eval.ipynb` | Samples job extraction results for manual evaluation. It requires evaluation inputs and checkpoint files that are not currently present, so it cannot run as part of the current workflow without restoring them. |

## Data files

### Jobs: `data/jobs/`

- `input/jobs_to_process.jsonl` — JSON Lines input queue. Each line contains a job ID, title, and description for classification.
- `processed/extraction_v3.jsonl` — Job classifications and extracted skills generated with prompt version 3.
- `processed/market_ai_eng.csv` — AI Engineering market-skill statistics consumed by the planner.
- `processed/market_ds.csv` — Data Science market-skill statistics consumed by the planner.

`data/LinkedinData/` contains 48 raw LinkedIn scraper CSV exports (about 87.7 MB). Filenames generally identify the scrape date and target role or market. The job preparation notebook reads every CSV in this folder, combines the records, and deduplicates them before generating the processing queue.

### Syllabus: `data/syllabus/`

- `raw/syllabus.xlsx` — Original syllabus workbook.
- `raw/courses_syllabus(Sheet1).csv` — CSV version of the course information.
- `processed/courses_with_skills_final.csv` — Course data with combined text, extracted skill names, and skill descriptions; input to course matching.

### Knowledge graph: `data/knowledge_graph/`

- `all_nodes.csv` — Export of graph nodes with their IDs, names, and parent nodes.

### Skill mappings: `mapped_skills/`

- `market_skills_mapped.json` — Maps market skill names to knowledge graph node IDs; required by the planner.
- `mapped_skills_full.json` — Course-skill mapping results, including match status, match type, and candidate nodes.
- `course_skill_roadmap_edges.csv` — Edges linking course skills to roadmap topics.
- `neo4j_import.sql` — SQL import statements for the mapping data.

## Cache files

These files avoid repeated fetching, model calls, or computations. They are not primary source data. Some can be regenerated, but deleting them may trigger external requests or expensive recomputation.

### `cache/build_kg/`

- `topics/ai-agents.json`
- `topics/ai-data-scientist.json`
- `topics/ai-engineer.json`
- `topics/api-design.json`
- `topics/data-analyst.json`
- `topics/data-engineer.json`
- `topics/docker.json`
- `topics/git-github.json`
- `topics/kubernetes.json`
- `topics/linux.json`
- `topics/machine-learning.json`
- `topics/mlops.json`
- `topics/power-bi.json`
- `topics/python.json`
- `topics/r-programming.json`
- `topics/sql.json`

Each `topics/` file stores topics fetched for the roadmap slug in its filename.

- `kg_path_descriptions_cache.json` — Generated descriptions for knowledge graph paths and topics, saved to reduce model calls.
- `kg_nodes_ready.json` — Knowledge graph nodes with descriptions; used by course matching.
- `subtree_order_cache.json` — Saved pedagogical ordering of children under graph nodes; used to update relationship ordering in Neo4j.

### `cache/course_matching/`

- `judge_cache.json` — Cached model decisions for matching course skills to graph nodes.
- `cache_kg_*.pkl` — Embeddings for knowledge graph node text; created when matching runs.
- `cache_q_*.pkl` — Embeddings for course skill text; created when matching runs.

### `cache/syllabus/`

- `checkpoint_progress_syllabus.json` — Partial results and progress for syllabus skill extraction, allowing interrupted runs to resume.

## Archive

`archive/` is not part of the main runtime workflow. It contains historical files, saved results, or artifacts:

- `course_kg_match.json` — Saved initial matching results.
- `course_kg_match_scoped.json` — Saved matching results using scoped candidates.
- `cs_clean.json` — List of skills and descriptions associated with course names.
- `title_classification_cache.json` and `title_classification_cache2.json` — Older job-title classifications; the files differ for some titles.
- `countries.png` and `overview.png` — Images/diagrams retained from earlier project work.

The course-matching notebook writes files named `course_kg_match*.json` to `archive/` when the corresponding cells are run.

## Root-level files

- `index.html` — Interactive interface served by the planner.
- `prompt_v3.txt` — Prompt for job classification and skill extraction; read by the job preparation notebook.
- `PROJECT_GUIDE.md` — Short pointer to this README.

## Important notes

- The planner also expects `market_da.csv` and `market_de.csv` in addition to the Data Science and AI Engineering files. Those two datasets are currently missing, so the Data Analyst and Data Engineer planner roles will not work until their data is generated or restored.
- `eval.ipynb` requires `linkedin_jobs_with_skills.xlsx` and an evaluation checkpoint file, neither of which is currently present.
- `stage.ipynb` depends on Planner functions and a model client being loaded in the same Python session. A fresh standalone kernel does not have those objects.
- `build_KG.ipynb` connects to Neo4j and contains an operation that can delete graph data. Review the notebook and confirm the target database before running it.
- API credentials are currently embedded in notebook cells. Revoke or rotate exposed credentials and replace them with environment variables before sharing or publishing the project.
