# qe-ai-pipeline

AI coding tools have sped up how fast our teams ship code, so QE has to keep pace. Our pipeline turns a Jira Epic into a reviewed test plan and executable test cases. A Glean agent reads the Slack thread, Jira tickets and scoped GitHub PRs, then proposes coverage. A QA tester approves or corrects it before any spreadsheet is built. A serverless Slack bot on AWS then publishes the approved workbook to Xray. Mobile and web AI agents execute the cases, and CloudWatch gives us logs for debugging. The human approval gate keeps the tester in control of what gets published.

AI-assisted QE pipeline that turns a Jira Epic and its Slack and GitHub context into a reviewed test plan and test cases, then publishes them to Xray through a serverless Slack bot on AWS.

![AI-assisted QE pipeline](qe-ai-pipeline.svg)

## How it works

1. **Generate.** A Glean QE agent reads the Slack channel, the Jira Epic and its child tickets, and the GitHub PRs scoped to each ticket's platform. It reconciles conflicting sources, resolves platform and build scope, audits coverage, and proposes flows with P0/P1/P2 priorities and open questions.
2. **Approve.** A QA tester reviews the proposal. Corrections send the agent back to revise. No spreadsheet is built before explicit approval.
3. **Validate.** The approved workbook (Test Plan and Test Cases sheets) is checked for the fixed column schema, priorities, step numbering, and duplicates.
4. **Publish.** The tester edits the workbook if needed, uploads it to Slack, and tags the bot with the feature name. The bot runs on AWS Lambda behind API Gateway, parses the workbook, and creates the test plan and test cases in Xray.
5. **Execute and monitor.** Mobile (iOS, Android) and web AI test agents run the test cases. Lambda logs go to CloudWatch for debugging.

## Design choices

- Human approval before any spreadsheet is built.
- Read-only access to Jira; the newest decision wins when sources conflict.
- Every requirement maps to at least one test case.
- PR context is limited to each platform's repository.
- Analytics validation is out of scope.
- Serverless bot: nothing to host or patch.
