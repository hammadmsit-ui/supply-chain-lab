# Container supply chain security lab

A personal lab that scans a container image, records everything inside it, and signs it, so anyone can check what they are running and where it came from. It runs in GitHub Actions and stores no signing keys.

## How it works

```mermaid
flowchart LR
  Code["Code"] --> Build["Build image"]
  Build --> Scan{"Trivy scan"}
  Scan -- "fixable HIGH or CRITICAL" --> Stop["Pipeline stops"]
  Scan -- "clean" --> Push["Publish the scanned image"]
  Push --> SBOM["Syft: SBOM"]
  SBOM --> Sign["Cosign: sign image and SBOM"]
  Sign --> Verify["Verify signature"]
```

Pull requests are built and scanned only. Images are published and signed from `main`.

## What was tested

All tests were run on December 31, 2026.

| Test | Action | Result |
|---|---|---|
| Clean release | Pushed the app to `main` | Scan passed; image published with a 93-package SBOM, signed and verified |
| Vulnerable library | Opened a pull request adding `lodash` 4.17.20 | Blocked: 2 HIGH vulnerabilities (CVE-2021-23337 and CVE-2026-4800) |
| Signed image | Checked the signature from a laptop | Verified as signed by this repo's workflow |
| Unsigned image | Ran the same check on a public `busybox` image | Rejected: no signatures found |

### Signed release
![The pipeline passes, and the summary shows the image address, the signer and 93 packages](docs/01-signed-release.png)

### Vulnerable library blocked
![The scan job fails and the publish job is skipped](docs/02-blocked.png)

### Signature check: signed image accepted, unsigned image rejected
![Cosign verifies the lab image and finds no signatures on the busybox image](docs/03-verified.png)

## Security choices

- **Pinned tools:** every GitHub Action is pinned to an exact commit. In March 2026, attackers moved version tags of the Trivy action to malicious code ([advisory](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)). A pinned commit cannot be moved that way.
- **The scanned image is the published image:** it is passed between jobs, not rebuilt.
- **No signing key:** Cosign uses the workflow's short-lived GitHub identity.
- **Least privilege:** only the release job can publish or sign.
- **Smaller image:** npm and other package managers are removed, and the app does not run as root.

## Check the signature yourself

Install [Cosign](https://github.com/sigstore/cosign), then use the image address from the release job summary. On Windows, `winget` names the command `cosign-windows-amd64`.

```bash
cosign verify \
  --certificate-identity https://github.com/hammadmsit-ui/supply-chain-lab/.github/workflows/security.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  IMAGE_ADDRESS
```

## Test the gate

`demo/vulnerable-dependency.patch` adds an old version of `lodash` with known HIGH vulnerabilities. Apply it on a branch and open a pull request to see the scan fail.

## Limits

This is a lab, not a production setup.

- Vulnerabilities with no fix available do not stop the pipeline
- Base images are pulled by tag, not pinned to a digest
- Nothing yet blocks an unsigned image from being deployed to a cluster

## Credit

Based on [project-53 from DevCloudNinjas/DevOps-Projects](https://github.com/DevCloudNinjas/DevOps-Projects/tree/master/project-53-supply-chain-security-lab), used under the MIT License. The hardened workflow, signing, verification and gate test were added for this lab.
