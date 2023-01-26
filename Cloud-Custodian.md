[Source](https://github.com/cloud-custodian/cloud-custodian)

## Basics

- Rules engine for managing public cloud accounts and resources
- Users define policies to enable a well-managed cloud infrastructure that is secure and cost-optimzed
- Unified metrics and reporting
- AWS, Azure and GCP
- Ensure real-time compliance with security policies, tag policies and cost management e.g., garbage collection of unused resources
- YAML configuration files
- Integrates with serverless capabilities of each provider for real-time enforcement of policies or run as a cron job

## Quick install

```bash
python3 -m venv custodian
source custodian/bin/activate
pip install c7n
```

## Usage

- A policy specifies:
1. Type of resource to run policy against
2. Filters to narrow down set of resources
3. Actions to take on filtered resources
- Create EC2 with `Custodian` tag
- Create `custodian.yml`
```yaml
policies:
- name: my-first-policy
  resource: aws.ec2
  filters:
    - "tag:Custodian": present
```
- Expand to stop the instances with the `Custodian` tag
```yaml
policies:
- name: my-first-policy
  resource: aws.ec2
  filters:
    - "tag:Custodian": present
  actions:
    - stop
```
- Run Custodian:
```bash
custodian run --output-dir=. custodian.yml
```
- Other example policies [here](https://cloudcustodian.io/docs/aws/examples/index.html)