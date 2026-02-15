# app-contracts

Central repository for OpenAPI specifications of the tellian-tutor platform.

## Structure

| Path | Service | Format |
|------|---------|--------|
| `svc-core/openapi.yaml` | Django REST Framework API | YAML (drf-spectacular) |
| `svc-ai-processor/openapi.json` | FastAPI evaluation service | JSON (FastAPI native) |

## How specs are generated

| Service | Tool | Command |
|---------|------|---------|
| svc-core | drf-spectacular | `./manage.py spectacular --file openapi.yaml` |
| svc-ai-processor | FastAPI native | `python scripts/export_openapi.py` |

## Updating specs

1. Generate the updated spec in the source service repo
2. Copy the spec file to this repo under the appropriate directory
3. Commit and tag a new version

## Related

- [general](https://github.com/tellian-tutor/general) — product vision, architecture, planning
- [svc-core](https://github.com/tellian-tutor/svc-core) — Django API monolith
- [svc-ai-processor](https://github.com/tellian-tutor/svc-ai-processor) — FastAPI evaluation service
