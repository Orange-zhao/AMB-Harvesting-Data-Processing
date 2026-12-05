# AMB-Harvesting-Data-Processing
Data harvesting, deduplication, metadata cleaning, and screening pipelines for the Asian Medical Bibliography project.

## Main Components

### 1. Data Harvesting
Scripts for collecting bibliographic records from sources including:
- OpenAlex
- Crossref
- PubMed
- PubMed Central (PMC)
- Semantic Scholar
- DOAJ
- Europe PMC

### 2. Data Processing
- Metadata normalization
- DOI-based deduplication
- Normalized-title deduplication
- Cross-source record matching

### 3. Screening and Tagging
Planned components:
- Rule-based scope screening
- LLM-assisted screening
- Controlled-facet tagging
- Entity extraction and linking

## Repository Structure

- `harvesting/` – Data collection scripts
- `deduplication/` – Duplicate detection
- `screening/` – Scope screening
- `tagging/` – Metadata tagging and entity extraction
- `config/` – Configuration templates
- `docs/` – Technical documentation
- `tests/` – Test scripts and fixtures

## Environment

- Python 3.12
- SQLite / PostgreSQL
- API access may be required for certain sources.

See the documentation for setup instructions.

## Data and Security

This repository is intended for code and technical documentation.

Production databases, raw bibliographic datasets, API credentials, passwords, and private configuration files must not be uploaded.

## Project Status

The harvesting pipeline is under development. Query optimization, pagination, metadata quality checks, cross-source deduplication, and scope screening are ongoing.
