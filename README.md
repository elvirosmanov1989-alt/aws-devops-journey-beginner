## Lab 1: Create the AWS Organization & core OUs (2026-11-28)

**Region:** eu-west-1 | **Cost:** $0

**What I did**
- Firstly, I changed my exisiting  AWS account into the management account of an AWS Organization (all features enabled)
- Checked that SCPs are enabled on the root
- Created a $50/month cost budget with email alerts (80% actual, 100% forecasted)
- Created 3 OUs under Root: Security, Infrastructure, Workloads

**Result**

![OU hierarchy](organization.png)
![Monthly budget](budget.png)

**What I learned**
- What is organizations, OUs, why multi-account is important 
    - dev cannot reach to prod, because prod is diff account,
    -  every account seperately billed,
    -  Guardrails- policies attached to groups of accounts, quotas/limits.)
 Basically, seperating environments 
    - if there is a mistake it stays inside a certain account.

** I have struggled with long commands in linux, I created organization via commands on cli, however budgets directly on console since it was more easier visually to understand budgets on console. 

## Lab 2: Control Tower Landing Zone & Account Factory (2026-12-07)

**Region:** us-east-1 (Control Tower home Region) | **Cost:** cents per day

**What I did**
- Launched the AWS Control Tower landing zone from the console, it created the Log Archive and Audit accounts in the Security OU
- Created the Workloads and Infrastructure OUs with the CLI and registered both in Control Tower
- Gave my IAM user access to the Account Factory portfolio in Service Catalog
- Created sonic-dev, sonic-staging and sonic-prod in the Workloads OU through Account Factory
- Saved all account IDs and the Organization ID in ~/sonic-lab.env (not pushed to Git)
- Signed in to the IAM Identity Center access portal and checked that all 6 accounts are there

**Result**

![Access portal](lab2-access-portal.png)

**What I learned**
- The Control Tower home Region cannot be changed, so the CLI Region has to match it (mine was set to eu-west-1, the landing zone is in us-east-1)
- Account Factory can only create accounts in a registered OU, and your user must be added to the Account Factory portfolio first
- Control Tower creates one Identity Center user and the same user gets access to all accounts

**What was hard**
- I wanted to do it in Linux with the CLI, but I did the landing zone setup in the console, since it is a wizard


## Lab 3: First SCP - Region & Root-User Guardrails (2026-12-07)

**Region:** us-east-1 | **Cost:** $0

**What I did**
- Tested in sonic-dev as AWSAdministratorAccess that I can work in any Region (VPC in Ireland, before the SCP)
- Created the SCP sonic-workloads-region-root-guardrail with 2 statements: deny outside us-east-1 and deny root user
- Attached it to the Workloads OU only (not the Root), FullAWSAccess stays attached
- Tested again in sonic-dev: VPC in Ireland is denied, VPC in us-east-1 works, IAM still works

**Result**

![Ireland VPC dashboard errors](lab3-blocked-ireland.png)

Policy file: [lab3-region-guardrail.json](lab3-region-guardrail.json)

**What I learned**
- An SCP does not give permissions, it sets a ceiling. An explicit deny in an SCP wins even over AdministratorAccess
- Global services like IAM must be in the NotAction list, otherwise admins cannot manage roles
- SCPs never apply to the management account, so workloads should stay out of it

## Lab 3: First SCP - Region & Root-User Guardrails (2026-12-07)

**Region:** us-east-1 | **Cost:** $0

**What I did**
- Created the SCP `sonic-workloads-region-root-guardrail` that denies all actions outside us-east-1 (except global services like IAM) and denies the root user
- Attached it to the Workloads OU, so it applies to sonic-dev, sonic-staging and sonic-prod
- Tested from sonic-dev: Ireland is blocked, us-east-1 works

Policy file: [lab3-region-guardrail.json](lab3-region-guardrail.json)

