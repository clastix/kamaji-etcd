docs: HELMDOCS_VERSION := v1.8.1
docs: docker
	@docker run --rm -v "$$(pwd):/helm-docs" -u $$(id -u) jnorwood/helm-docs:$(HELMDOCS_VERSION)

schema: HELM_SCHEMA_VERSION := v2.6.1
schema: go
	@go run github.com/losisin/helm-values-schema-json/v2@$(HELM_SCHEMA_VERSION)

go:
	@hash go 2>/dev/null || {\
		echo "You need go" &&\
		exit 1;\
	}

docker:
	@hash docker 2>/dev/null || {\
		echo "You need docker" &&\
		exit 1;\
	}