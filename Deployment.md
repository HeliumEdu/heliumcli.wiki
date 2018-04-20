## Getting Started

TBD

## Current Risks

These deployment configurations currently have two accepted risks:

* Deployments are done onto live nodes (chance of downtime)
  * This risk can be minimized by deploying using only the `--code` flag whenever possible

### Zero Downtime Releases

Even if the `--code` flag is used to avoid interrupted live sessions during a deploy, there is a small chance of interrupted or odd behavior during a deployment. There are a few possible solutions to this. One is to implement a rigid blue/green deployment infrastructure. Another solution would probably be to utilize deployable AMIs and roll an ELB to a new AMI once deployment is completed.

The current blocker is cost constraints for engineering resources, infrastructure, and the financial cost that is incurred by these options. It is not prioritized at this stage of the project.
