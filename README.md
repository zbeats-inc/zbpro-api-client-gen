# ZBPro API Client Generator

This repository stores the ZBPro Diagnostic API OpenAPI specification and provides Docker commands for generating Java and Python client libraries.

## API resources

- Swagger UI: https://staging21-api.zbpro.ai:9043/swagger-ui/index.html
- OpenAPI JSON: https://staging21-api.zbpro.ai:9043/v3/api-docs/zbeats-api
- Local specification: [`spec/zbeats-api.json`](spec/zbeats-api.json)

The API specification defines the OpenAPI 3.1 service contract, including the available endpoints, request and response models, and bearer authentication requirements.

## Prerequisites

- Docker
- An internet connection for the first pull of `openapitools/openapi-generator-cli`
- Access to the ZBPro staging API when opening Swagger UI or refreshing the specification

Run commands from the repository root.

## Generate a Java client

```bash
docker run --rm \
  -v "${PWD}:/local" \
  openapitools/openapi-generator-cli generate \
  -i /local/spec/zbeats-api.json \
  -g java \
  -o /local/generated/java \
  --additional-properties=\
groupId=com.yourcompany,\
artifactId=your-api-client,\
artifactVersion=1.0.0,\
apiPackage=com.yourcompany.client.api,\
modelPackage=com.yourcompany.client.model,\
library=okhttp-gson
```

The generated Maven project is written to `generated/java`.

## Generate a Python client

```bash
docker run --rm \
  -v "${PWD}:/local" \
  openapitools/openapi-generator-cli generate \
  -i /local/spec/zbeats-api.json \
  -g python \
  -o /local/generated/python \
  --additional-properties=\
packageName=your_api_client,\
projectName=your-api-client,\
packageVersion=1.0.0
```

The generated Python package is written to `generated/python`.

Replace the placeholder package and organization values with those used by your project.

## Refresh the API specification

Download the latest OpenAPI JSON from the staging environment:

```bash
curl -fSL \
  https://staging21-api.zbpro.ai:9043/v3/api-docs/zbeats-api \
  -o spec/zbeats-api.json
```

Review the API changes before committing an updated specification.

## Convert JSON to YAML

Tools such as [Swagger Editor](https://editor.swagger.io/) can convert the specification from JSON to YAML. After conversion, keep both formats synchronized only when YAML is required by your generation workflow.

