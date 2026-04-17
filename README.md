# Openenv

Openenv is a lightweight AI-driven data cleaning environment that uses OpenAI chat models to choose data transformation actions on sample CSV datasets. It provides a small reinforcement-style loop around a `DataCleaningEnv` environment, which evaluates actions like removing duplicates, filling missing values, converting date columns, and dropping columns.

## Repository Structure

- `Dockerfile` - container image definition for running the project.
- `inference.py` - main entrypoint that loads the data cleaning environment and queries the OpenAI model for the next action.
- `openenv.yaml` - environment metadata describing the task variants and available actions.
- `requirements.txt` - Python dependencies for running the project.
- `env/`
  - `environment.py` - `DataCleaningEnv` implementation that loads raw CSVs, applies actions, and computes rewards.
  - `actions.py` - `Action` schema used to validate model outputs.
  - `observation.py` - `Observation` schema representing environment state.
  - `grader.py` - grading helper for comparing cleaned output to expected output.
  - `tasks.py` - task definitions for `easy`, `medium`, and `hard` difficulty levels.
- `data/` - dataset files used by the environment, including raw and expected CSVs for each difficulty.

## Prerequisites

- Python 3.10
- An OpenAI API key
- Recommended: a virtual environment

## Installation

```powershell
cd c:\Users\hemch\Downloads\Openenv\Openenv
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Configuration

Create a `.env` file in the project root and add your OpenAI key:

```text
OPENAI_API_KEY=your_api_key_here
```

The project uses `python-dotenv` to load environment variables.

## Running the Environment

Run the AI data cleaning agent with:

```powershell
python inference.py
```

This starts the environment in the default `easy` task mode, prompting the configured OpenAI model to select actions until the episode ends.

## Task Difficulty Levels

The environment supports three tasks:

- `easy` - remove duplicate rows
- `medium` - handle missing values and formatting
- `hard` - apply a broader ETL-style cleaning pipeline

## Supported Actions

- `remove_duplicates`
- `fill_nulls` (requires `column` and optionally `value`)
- `convert_date` (requires `column`)
- `drop_column` (requires `column`)

## Docker

Build and run the containerized application:

```powershell
docker build -t openenv .
docker run --rm -e OPENAI_API_KEY=$env:OPENAI_API_KEY openenv
```

## Notes

- `inference.py` uses `gpt-4o-mini` by default.
- The environment reads raw task data from `data/raw_<task>.csv`.
- Rewards are computed based on missing values and duplicate row reduction.

## License

This repository does not include a license file. Add one if you want to share or publish the project.
