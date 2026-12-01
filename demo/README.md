# Task Tracker on AWS: Project Summary 

**Prepared by:** Abdul (Group 1A) \| **Programme:** Cloud Internship \|
**Region:** Europe (Ireland)

------------------------------------------------------------------------

## The Project in One Minute

I took a small web app, the **Task Tracker**, from my own laptop to a
safe, automated, self-scaling website on AWS. I did it in three stages:

1.  **Build it by hand** to understand every part.

2.  **Describe it in code** (Terraform) so it can be rebuilt in minutes.

3.  **Automate and protect it** with a review pipeline, automatic
    scaling and safe deployments.

------------------------------------------------------------------------

## The Big Picture (Mind Map)

TASK TRACKER ON AWS  
\|  
---------------------------------------------------------  
\| \| \| \| \| \|  
WEEK 1 WEEK 2 WEEK 3 WEEK 4 WEEK 5-6 RESULT  
Build by Repeat & Code it Automate Scale & Safe,  
hand understand (Terraform) & secure protect repeatable,  
(GitHub) self-scaling

------------------------------------------------------------------------

## Page 3: How the System Works (Restaurant Idea)

| Restaurant                  | AWS part                              |
|-----------------------------|---------------------------------------|
| Recipe book                 | Docker image (the packaged app)       |
| Storeroom                   | ECR (stores the image)                |
| Kitchen staff               | ECS tasks (running copies of the app) |
| Front door and receptionist | Load balancer and health checks       |
| Locked filing room          | Database (RDS)                        |
| Door locks                  | Security groups                       |
| Staff notebook              | CloudWatch logs                       |

Visitor --\> Load balancer --\> App copies --\> Database  
(open to all) (only from LB) (only from app)

------------------------------------------------------------------------

## Week 1, Build and Deploy by Hand

- Ran the app locally with Docker and learned that tasks live in a
  storage volume.

- Connected my computer to AWS and pushed the app image to **ECR**.

- Created a log group, an ECS cluster, a task definition and a service
  on **Fargate** (no servers to manage).

- Created the target group first, then the **load balancer**, and joined
  the service to the existing target group.

------------------------------------------------------------------------

##  Week 2, Repeat and Understand

- Redeployed from the ECR image and checked the app and its /health
  page.

- Rebuilt the cluster, task definition (CPU, memory, role), service and
  load balancer on my own.

- Used logs and metrics to see how traffic reaches the app.

------------------------------------------------------------------------

## Week 3, Moving to Code (Terraform)

- **Terraform** is a blueprint: I write what I want and it builds it.

- **State file:** Terraform's notebook of what it built. Without it,
  Terraform forgets.

- **Drift:** someone changes AWS by hand, so reality no longer matches
  the code.

- Built in code: private PostgreSQL database, three layers of security
  groups, IAM role, cluster, service, load balancer and outputs.

------------------------------------------------------------------------

------------------------------------------------------------------------

## Week 4, Two Folders, Two Lifecycles

infra-bootstrap/ NEVER destroyed: state bucket and pipeline roles  
infra/ rebuilt freely: app, database, load balancer

If the roles lived in infra/, a nightly destroy would remove the
pipeline's access. I also moved Terraform's state to **S3** (versioned
and encrypted), and recovered from a copy that was almost empty by
restoring my backup.

------------------------------------------------------------------------

##  Week 4, Passwordless Login (OIDC)

The festival wristband idea:

1.  GitHub creates a signed note: "this run comes from my repo".

2.  The workflow shows it to AWS and asks for a role.

3.  AWS checks the signature and the repo allow-list.

4.  AWS hands back temporary access that expires in about an hour.

Nothing permanent is stored in GitHub, so there is no key to leak.

------------------------------------------------------------------------

## Page 11: Week 4, Pipeline Safety

|  | Plan role | Deploy role |
|----|----|----|
| Runs on | Pull request | Merge to main |
| Power | **Read-only** | Can change things |
| Why | A pull request may hold somebody else's unreviewed code | Only reviewed code reaches main |

-auto-approve is safe in the pipeline because a reviewed pull request, a
protected main and a branch-locked role replace the human prompt. On a
laptop none of those exist.

------------------------------------------------------------------------

## Weeks 5-6, Health Checks and Autoscaling

- **Health checks:** every 15 seconds, 5 second timeout, 2 good checks
  to join, 3 bad to leave, 60 second start-up grace period.

- **Autoscaling:** minimum 2 copies, maximum 6 (a cost ceiling), target
  about 60 requests per minute per copy.

- **Grow fast, shrink slowly:** wait 60 seconds between scale-outs, 300
  between scale-ins.

------------------------------------------------------------------------

##  Weeks 5-6, Safe Deployments and Experiments

- **Minimum healthy 100%** and **maximum 200%**: start new copies first,
  then retire old ones.

- **Circuit breaker with rollback:** a failing new version is
  automatically replaced by the last good one.

- **Experiments:** a watcher window showed copies rising under load and
  falling slowly afterwards; a visitor script showed no dip in capacity
  during a deployment.

------------------------------------------------------------------------

## Page 15: Results, Lessons and Next Steps

**Result:** a repeatable system that is built from code, deploys only
reviewed changes, scales with demand and rolls back by itself.

**Lessons**

1.  Read the exact error message.

2.  Fix one layer at a time.

3.  Use one variable so ports always agree.

4.  Never destroy infra-bootstrap/.

5.  Mind the cost: ceilings, short log retention, destroy practice
    resources.

**Known weaknesses and next steps:** replace full administrator access
on the deploy role with least privilege, move the database password into
AWS Secrets Manager, add HTTPS and alarms.

**Repository:** https://github.com/internship-cws-cloud/group1a-scale
