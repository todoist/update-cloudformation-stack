# Update CloudFormation Stack Parameters Action

This GitHub Action updates existing CloudFormation stack by changing some of its parameters while preserving all other settings.

## Usage

```yaml
- uses: todoist/update-cloudformation-stack@<commit> # v1.0.0
  with:
    stack: my-stack-name
    parameters: |
      Name1=value1
      Name2=value2
```

Pin the action to the full commit SHA of a release tag. The action runs with
your deploy credentials, and a branch or tag can move under you; a commit
can't. Each release pins its image by digest, so the commit fixes the code
that runs too.

## Inputs

- `stack` - name of the CloudFormation stack to update
- `parameters` - pairs of parameters in the Name=Value format, each pair on a separate line
- `express` - optional, set to true to enable [CloudFormation express mode](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-express-mode.html)

## AWS Credentials

This action uses the AWS SDK default credential provider chain. Configure AWS credentials using standard GitHub Actions methods:

```yaml
- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::123456789012:role/my-role
    aws-region: us-east-1
```

## AWS Permissions

This action requires the following permissions:

- cloudformation:DescribeStacks
- cloudformation:UpdateStack
- cloudformation:DescribeStackEvents
- cloudformation:GetTemplateSummary (optional, for the parameter change record)

## Example

```yaml
jobs:
  update-stack:
    runs-on: ubuntu-latest
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/my-role
          aws-region: us-east-1
      - uses: todoist/update-cloudformation-stack@<commit> # v1.0.0
        with:
          stack: production-stack
          parameters: |
            ImageTag=v123
```

The action will monitor stack update progress and fail if update fails.

## Parameter change record

Once CloudFormation accepts the update, the action logs each parameter it
changes as `Name: "previous" → "new"`. Running under GitHub Actions, it also
adds a table of those changes to the job summary, so the run history of a
workflow shows what every value was before each deploy. To roll back, run the
update again with the previous value.

Parameters left out of the `parameters` input aren't listed, since they keep
their values. NoEcho parameters are never recorded. Telling them apart needs
`cloudformation:GetTemplateSummary`; without it the action warns and records
nothing.

## Failure reporting

When a stack update fails and rolls back, the action reports why instead of
leaving you to dig through the AWS Console:

- It scans the stack events for this specific update and reports the most likely
  root cause (the earliest failed resource) as the step's error message.
- Running under GitHub Actions, it writes a summary table of all failed
  resources (logical ID, type, status, reason) to the job summary, with a
  deep link to the stack's events in the AWS Console.

## Known Limitations

This action doesn't work for stacks that rely on template transformations
(stack template has non-empty [“Transform” section][transform]).

On such stacks UpdateStack API call does not recognize parameters-only changes and the action reports there's nothing to update.

[transform]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/transform-section-structure.html

## Releasing

1. Merge the change to `main`. The publish workflow pushes the image as
   `:latest` and as `:<commit>`, with a build provenance attestation.
2. Check the attestation ties that image to the merged commit on `main`:
   `gh attestation verify oci://ghcr.io/todoist/update-cloudformation-stack:<commit> --repo todoist/update-cloudformation-stack --source-digest <commit> --source-ref refs/heads/main`
3. In a second change, point `runs.image` in `action.yml` at that image's
   digest, and run the same check on `oci://ghcr.io/todoist/update-cloudformation-stack@sha256:<digest>`
   so a mistyped digest fails here instead of in callers' deploys.
4. Tag the merge commit of that second change with the next version and bump
   the callers' pinned SHA.
