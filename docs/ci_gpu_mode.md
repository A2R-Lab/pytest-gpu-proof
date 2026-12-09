# CI-GPU mode

CI-GPU mode uses the same receipt and verifier but records `mode: ci-gpu`.
Choose it when GPU tests must run on a controlled runner rather than a
developer machine. The verifier binds the mode to the runner's signing key:
a `ci-gpu` receipt verifies only when the repository policy lists
`allowed_key_fingerprints` and the receipt was signed by one of them, so the
label cannot be claimed by an arbitrary developer key. Any holder of a listed
key can still claim it.

## Dedicated signing identity

Create a dedicated key and register its public half on the GitHub account named
in the receipt. Generate it outside any repository checkout, so the private
key cannot be staged by accident:

```bash
mkdir -p ~/gpu-proof-keys && cd ~/gpu-proof-keys
ssh-keygen -t ed25519 -f ci-signing-key -N ""
ssh-keygen -lf ci-signing-key.pub     # the fingerprint for the policy
```

Store the private key as a protected CI secret. A simplified job is:

```yaml
jobs:
  gpu-proof:
    runs-on: YOUR_GPU_RUNNER
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install pytest-gpu-proof
      - name: Record GPU receipt
        env:
          GPU_PROOF_KEY: ${{ secrets.GPU_PROOF_SIGNING_KEY }}
        run: |
          KEY_FILE="$(mktemp "$RUNNER_TEMP/gpu-proof-key.XXXXXX")"
          trap 'rm -f "$KEY_FILE"' EXIT
          printf '%s\n' "$GPU_PROOF_KEY" > "$KEY_FILE"
          pytest tests/gpu --gpu-proof-enable \
            --gpu-proof-mode=ci-gpu \
            --gpu-proof-key="$KEY_FILE" \
            --gpu-proof-github-user=gpu-ci \
            --gpu-proof-out=gpu-proof.json
      - uses: actions/upload-artifact@v4
        with:
          name: gpu-proof-receipt
          path: gpu-proof.json
```

`mktemp` creates a uniquely named file readable only by the runner user, and
the `trap` removes it whether the tests pass or fail. Use your
platform's secret-file mechanism where available.

## Enforce the origin mode and signer

```yaml
signer_mode: restricted
allowed_signers: [gpu-ci]
allowed_key_fingerprints: ["SHA256:..."]
require_mode: ci-gpu
max_age_days: 7
allow_dirty: false
```

The two mode-related fields do different jobs. A `ci-gpu` receipt is refused
unless `allowed_key_fingerprints` lists the key that signed it.
`require_mode: ci-gpu` additionally refuses a receipt recorded in `local`
mode. The example in `examples/github_gpu_runner/` ships this policy as JSON.

The mode field is signed, so it cannot be changed from `local` after the run.
It still does not itself prove that GitHub or a particular runner executed the
tests; the controlled workflow and key custody provide that operational trust.
