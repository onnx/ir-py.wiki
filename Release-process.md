1. Draft a new release with https://github.com/onnx/ir-py/releases/new. When published, the wheel will be automatically built and uploaded to PyPI. https://github.com/orgs/onnx/teams/sig-archinfra-approvers members can approve releases.

    Check the following: (1) tag is correctly named, with a `v` prefix (e.g. `v0.1.1`). (2) `__version__` in https://github.com/onnx/ir-py/blob/main/src/onnx_ir/__init__.py matches the tagged version (3) target branch is set to `main` or the desired commit to release. (4) release notes are properly generated.

2. Bump the version in https://github.com/onnx/ir-py/blob/main/src/onnx_ir/__init__.py (`__version__`) after the release.