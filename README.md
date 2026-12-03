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
