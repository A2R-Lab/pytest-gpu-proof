# Quickstart

## 1. Install

```bash
python -m pip install pytest-gpu-proof
```

Run the following commands from the root of the project whose code will be
attested. You need:

- a Git repository with your changes committed. The working tree must be
  clean when you record and when you verify. Untracked files count, so list
  build output and caches such as `.pytest_cache/` and `__pycache__/` in
  `.gitignore`;
- an SSH private-key file whose public key is registered on your GitHub
  account;
- network access to github.com when verifying.

## 2. Select and compare a GPU test

```python
import numpy as np
import pytest


def compare(ref, candidate):
    np.testing.assert_allclose(candidate, ref, rtol=1e-5, atol=1e-6)


@pytest.mark.gpu_proof
@pytest.mark.gpu_required
def test_matmul(gpu_proof_check):
    gpu_proof_check(
        name="matmul",
        reference=numpy_matmul,
        candidate=cuda_matmul,
        args=(a, b),
        compare=compare,
        metadata={"dtype": "float32"},
    )
```

The fixture calls the reference and candidate with the same arguments. A
failed comparison fails pytest and is recorded. Plain marked tests are also
supported when comparison happens elsewhere.

## 3. Add the CI job, then commit everything

By default the receipt fingerprints every Git-tracked file, so anything you
add after recording invalidates the receipt. Add the verification job, your
ignore rules and any policy file now, before the first recording.

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
- run: pip install pytest-gpu-proof
- run: gpu-proof verify --receipt gpu-proof.json --repo .
```

`fetch-depth: 0` gives CI enough history to establish ancestry: the receipt
names an earlier commit, and the verifier checks that it is an ancestor of the
one being tested.

A repository trust policy is optional. Write it as JSON, or as YAML after
installing `pytest-gpu-proof[yaml]`:

```yaml
# gpu-proof-policy.yaml
signer_mode: open
max_age_days: 30
required_fingerprint_paths: ["."]
required_fingerprint_excluded_paths: [gpu-proof.json]
allow_dirty: false
```

```yaml
- run: pip install "pytest-gpu-proof[yaml]"
- run: gpu-proof verify --receipt gpu-proof.json --repo . --policy gpu-proof-policy.yaml
```

Stage the test and the workflow by path. Do not use `git add -A` here: it
would also stage anything else in the checkout, such as a signing key.

```bash
git add tests/gpu .github/workflows/verify.yml
```

If you created a `.gitignore` or a policy file, add them too:

```bash
git add .gitignore gpu-proof-policy.yaml
```

Look at what is staged, then commit:

```bash
git diff --cached --stat
git commit -m "Add GPU test and receipt verification"
```

## 4. Record

```bash
pytest tests/gpu \
  --gpu-proof-enable \
  --gpu-proof-github-user YOUR_GITHUB_USER
```

The command writes `gpu-proof.json` only after a complete selected collection
has a terminal outcome. Setup failures, teardown failures, selected skips, and
session failure are recorded as such.

If runtime behavior also depends on generated or ignored inputs, name them
explicitly:

```bash
pytest tests/gpu --gpu-proof-enable \
  --gpu-proof-fingerprint-extra-paths=generated/kernel_table.cuh
```

## 5. Verify locally

```bash
gpu-proof verify --receipt gpu-proof.json --repo .
```

Verification fetches the current public SSH keys for the signed GitHub user.
It then validates the signature, manifest, Git ancestry, clean-tree state,
complete outcomes, and freshness.

## 6. Commit the receipt

```bash
git add gpu-proof.json
git commit -m "Record local GPU correctness receipt"
git push
```

The receipt file is excluded from its own fingerprint, so this commit does not
invalidate it. Any later change to a fingerprinted file needs a new recording.

Continue with [local mode](local_mode.md), [policy](policy.md), or the bundled
CUDA examples in the repository's `examples/` directory.
