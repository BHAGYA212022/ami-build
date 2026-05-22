# AMI Build — example

This repository contains sample configuration files for building an AWS AMI using Packer.

Files
- [ami.json](ami.json): opinionated sample AMI configuration (metadata + provisioner steps).
- [build.json](build.json): Packer template (variables, `amazon-ebs` builder, shell provisioner).

Prerequisites
- Install Packer: https://www.packer.io/downloads
- Configure AWS credentials (environment variables or shared credentials file):

```bash
export AWS_ACCESS_KEY_ID=your_key_id
export AWS_SECRET_ACCESS_KEY=your_secret
export AWS_DEFAULT_REGION=us-east-1
```

Quick usage

Validate the Packer template:

```bash
packer validate build.json
```

Build the AMI (overriding variables inline if desired):

```bash
packer build \
  -var 'source_ami=ami-0abcdef1234567890' \
  -var 'ssh_keypair_name=my-ssh-key' \
  build.json
```

Common variable overrides
- `source_ami`: base AMI to use
- `instance_type`: temporary builder instance size
- `ssh_username`: user for SSH provisioning
- `ami_name`: output AMI name

Customizing
- Edit [ami.json](ami.json) to change packages, provisioner commands, tags, and artifact naming.
- Edit [build.json](build.json) to add builders, provisioners, or post-processors for your pipeline.

CI / Automation notes
- Run `packer validate` in CI to catch template errors early.
- Store AWS credentials in your CI secrets manager and pass them to the runner as environment variables.

Git workflow

```bash
git checkout main
git pull origin main
git add ami.json build.json README.md
git commit -m "Add AMI build samples and README"
git push origin main
```

Need help?
- If you want, I can run `packer validate` locally here (requires Packer installed) or update templates for a specific AMI, region, or CI provider.
