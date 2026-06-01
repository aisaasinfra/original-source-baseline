# Verification

Maintainers with access to the private integration repository can verify this
attestation with the commands below.

## Public Baseline Repository

```powershell
git ls-remote --heads https://github.com/aisaasinfra/original-source-baseline.git baseline/original-source-deploy
git ls-remote --tags https://github.com/aisaasinfra/original-source-baseline.git original-source-deploy-2026-06-01
gh api repos/aisaasinfra/original-source-baseline/rulesets --jq '.[] | {name,target,enforcement}'
```

Expected:

- `baseline/original-source-deploy` exists.
- `original-source-deploy-2026-06-01` exists.
- Two active rulesets exist:
  - `protect-original-source-baseline-branch`
  - `protect-original-source-baseline-tag`

## Private Integration Repository

From the private `aisaasinfra/aisaasinfra` checkout:

```powershell
git show --no-patch --format="%H %s" 3c09959660f45ba547fb2bb1c7d42559d9c550a1
& 'C:\Program Files\Git\bin\bash.exe' lab/scripts/verify-upstreams.sh
& 'C:\Program Files\Git\bin\bash.exe' lab/scripts/verify-source-governance.sh
```

Expected:

```text
3c09959660f45ba547fb2bb1c7d42559d9c550a1 chore: add source baseline deployment
```

The governance script in the private repository may report the GitHub private
repository protection blocker. That is expected because protected refs are
provided by this public attestation repository under the free GitHub plan.

