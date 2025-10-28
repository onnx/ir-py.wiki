1. Draft a new release with https://github.com/onnx/ir-py/releases/new. When published, the wheel will be automatically built and uploaded to PyPI. onnx-sig-archinfra members can approve releases.

    Check the following: (1) tag is correctly named, with a `v` prefix (e.g. `v0.1.1`). (2) target branch is set to `main` or the desired commit to release. (3) release notes are generated

2. Bump the version at https://github.com/onnx/ir-py/blob/main/src/onnx_ir/__init__.py (`__version__`).