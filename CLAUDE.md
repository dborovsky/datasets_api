# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Setup
cp .env.example .env && bundle install
docker compose up -d
bin/rails db:create db:migrate

# Run server
bin/rails server

# Tests
bundle exec rspec                                      # all tests
bundle exec rspec spec/requests/datasets_spec.rb       # single file
bundle exec rspec spec/requests/datasets_spec.rb:42    # single example

# Lint
bin/rubocop
bin/rubocop -a   # auto-fix
```

## Architecture

Rails 8.1 API-only app with two endpoints:
- `POST /datasets/import` — bulk import with deduplication
- `GET /datasets?q=` — case-insensitive search by title and keywords

**Request flow:** `DatasetsController` → `DatasetImporter` service → `Dataset` model

**DatasetImporter** (`app/services/dataset_importer.rb`) handles all import logic: normalization, in-payload deduplication (via `Set`), DB deduplication, and returns `{ imported:, failed:, duplicates: }`.

**Dataset model** uses ILIKE for search against `title` and `keywords` (jsonb). The comment in the model explains the trade-off vs. full-text search with `tsvector`/GIN.

## Tests

Integration tests only in `spec/requests/`. Uses FactoryBot (`spec/factories/datasets.rb`). The service is covered through request specs, not unit tests.
