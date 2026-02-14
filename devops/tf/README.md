# Terraform Workflow

Use the local wrapper so checksum compatibility vars are always set:

```bash
./devops/tf/tf init -reconfigure -backend-config=backend
./devops/tf/tf plan
./devops/tf/tf apply
```

This wrapper always exports:

- `AWS_REQUEST_CHECKSUM_CALCULATION=when_required`
- `AWS_RESPONSE_CHECKSUM_VALIDATION=when_required`

Optional shell shortcut:

```bash
alias tf='./devops/tf/tf'
```
