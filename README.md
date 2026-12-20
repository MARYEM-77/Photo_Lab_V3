# Photo Lab V1 -> V2 -> V3 (Azure)

A small photo service built in three steps on Azure. V3 adds an optional "Analyse with GenAI" feature and is deployed by a GitHub Actions pipeline.

## Versions

| Version | Compute | Deployment | GenAI |
|---|---|---|---|
| V1 | Azure Functions (`func-photo-v1-b01-16`) | ZIP deployment | No |
| V2 | Azure Container Apps (`ca-photo-v2-b01`) | Container image | No |
| V3 | Azure Container Apps (`ca-photo-v3-b01`) | Pipeline: tests, image build, ARM template | Yes |

All versions reuse the same Blob Storage (`efreiphotob016`) and Cosmos DB (`cosmos-photo-b01-17`). V3 is a separate Container App; V1 and V2 are not modified.

## What V3 adds

- `GENAI_ENABLED` flag (off by default locally), returned by `/health`. The UI button is shown only when it is enabled.
- `app/genai.py`: `analyse_image(image_bytes) -> str`, using the Azure OpenAI Responses API (deployment `photo-vision`), a bearer-token provider based on `DefaultAzureCredential`, and a base64 `data:image/png` URI sent from the backend. The browser never receives a cloud credential.
- `POST /photos/{id}/analyse`: requires the lab token, reads the record and thumbnail from storage, calls the model, and saves `analysis` and `analysis_model` in the existing metadata record. A repeat click reuses the saved result. If the provider fails, a controlled error is returned and the photo and thumbnail are preserved.
- Upload and thumbnail generation never call GenAI, so they keep working when GenAI is unavailable.

## Repository layout

- `app/`: application code, Dockerfiles, tests (`app/tests/test_app.py`), sample image
- `infra/azure-v3.json`: ARM template, creates only the V3 Container App and reads existing resources (registry, environment, identity, storage, Cosmos DB, Azure OpenAI)
- `tools/`: `deploy_azure.py` and `smoke.py`
- `.github/workflows/azure.yml`: the pipeline

## Pipeline

1. `test` job (pull requests and pushes): checkout, Python 3.12, install dependencies, run tests.
2. `deploy` job (needs `test`, only on a push to `main` or manual dispatch, never on a pull request): runs in the protected `lab-azure` environment and logs in to Azure with OIDC (no stored secret).
3. Build an AMD64 image tagged with the Git SHA and push it to `registrylab2`.
4. Deploy the ARM template. The first run creates `ca-photo-v3-b01`; later runs update the same app.
5. Smoke test: `/health`, upload of a synthetic image to real storage, metadata read, thumbnail retrieval. It does not call the paid model.
6. One real GenAI analysis is run manually and checked in Cosmos DB.

## Configuration (no secrets in the repository)

- Variables on the `lab-azure` environment: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `RESOURCE_GROUP`, `APP_NAME`, `ACA_ENVIRONMENT`, `ACR_NAME`, `RUNTIME_IDENTITY`, `STORAGE_NAME`, `COSMOS_NAME`, `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_DEPLOYMENT`.
- Secret: `LAB_ACCESS_TOKEN`.

## Run the tests locally

`cd app` then `python -m pytest -q`. The tests use the memory adapter and a fake GenAI provider. They do not prove cloud IAM, real model access or deployment success; those are checked after deployment.

## Re-run the deployment

Push to `main`, or run `gh workflow run "Photo Lab Azure" --ref main`. Approve the `lab-azure` environment if a reviewer is required.

## Cleanup

Delete only V3: `az containerapp delete -g rg-photo-b01 -n ca-photo-v3-b01 --yes`. Storage and Cosmos DB belong to the earlier lab and are not deleted. V2 stays available as a fallback.
