# Console UI Rehor dispatcher migration

The current app-interface source has one Console UI target: `devbot-ui` in
`platform-frontend-ai-dev-stage` on `hcmais01ue1`. Check the live cluster and
other deployment sources before treating that inventory as complete. The legacy
runner remains scheduled for 09:00–18:00 Monday–Friday, America/New_York.

## Profile and runtime contract

- Runner source is pinned to Rehor
  `5b5532eaf99bbdc88e37fce335e3660a9c158cfa`. The app-interface source
  inspected for this PR names stage dispatcher image tag
  `61d2b867bee23ed9af4b95889fe02dd2d2fd3f31`, whose Rehor source
  descends from this runner pin. That source relationship does not establish
  compatibility with the live image; verify the deployed dispatcher digest and
  an OpenCode/coordinator cycle before rollout. The next Rehor commit,
  `f724596`, is proposed by [hcc-ui-agent-dev PR #50](https://github.com/RedHatInsights/hcc-ui-agent-dev/pull/50)
  but currently fails this instance's container build: its stricter installer
  rejects the skill-only `slack` env because it has no `install.sh`. Keep
  `slack` active for the notification skill and coordinate a Rehor fix before
  advancing the pin.
- The profile already includes the `browser` env. Its frontend persona needs
  stage access, approved sandbox SSO credentials, and the authenticated
  screenshot upload helper. Those deployment inputs require separate setup.
- The profile intentionally omits `jira-sprint.with.email`. The dispatcher
  reads `BOT_JIRA_EMAIL` from its deployment Secret and passes it as the
  preflight run context's `jiraEmail`; `jira-sprint` uses that identity when no
  nonblank `with.email` is declared. This preserves bot-assigned sprint and
  backlog candidate pickup. Verify the deployed Secret key and a controlled
  pickup in each path before enabling this instance.
- OpenCode loads the instance `AGENTS.md` after the Rehor core and workflow
  instruction layers. `opencode.json` explicitly includes it so its supported
  diagnostics and screenshot upload instructions override conflicting workflow
  guidance.

Compatibility evidence to record before cutover: deployed dispatcher Rehor
commit and image digest; promoted Console UI runner image digest; resolved
profile image tag; profile discovery and all three preflights against those
images; one no-work cycle; controlled bot-assigned sprint and backlog pickup;
browser navigation and authenticated screenshot upload. The source checks in
this PR do not substitute for those live checks.

Source checks on this pin (2026-12-16, Node 22): Rehor preflights and dispatcher
builds passed; `jira-sprint.test.mjs` passed 46 tests, including bot-assigned
sprint and backlog fallback; dispatcher profile tests passed 26 tests;
discovery found exactly one Console UI profile and validated all three declared
preflights. Coordinator typecheck and OpenCode project configuration tests
passed (51 tests), including the order of workflow and instance instructions.
The full `dev-bot/Dockerfile.runner` build passed locally on arm64 with the
selected `slack` and `browser` presets. Konflux's build and a promoted image
digest still require verification on its build architecture.

## Before cutover

1. Confirm the live Deployment, ScaledObject, image digest, instance ID, Jira
   label/board, Secret names and keys, and recent work history. Check whether
   other environments run this instance.
2. Build and promote a runner image from this repository with the pinned Rehor
   revision. Record its immutable digest, confirm the `latest` tag in the profile
   resolves to that build, and confirm the deployed dispatcher supports its
   OpenCode/coordinator profile and preflights. Test
   profile discovery, a no-work cycle, and repository/Jira access.
3. Provision a dedicated Console UI tier-2 Slack webhook Secret through
   app-interface and ESO. Grant the dispatcher `get` on that Secret only.
   Confirm whether browser/E2E credentials and public downloads need separate
   sandbox provisioning; do not reuse the shared `devbot-secrets` values as
   sandbox environment variables. Add approved references to `sandbox.env`
   before enabling this profile. Remove the obsolete Slack template parameter
   from app-interface without copying its value.
4. Review the instance-repository change and the separate app-interface change
   with Console UI, Rehor, and app-interface owners. Keep the existing legacy
   Deployment and ScaledObject for rollback.

## Coordinated cutover

After the prerequisites pass, update each applicable app-interface target to
set `BOT_KEDA_DESIRED_REPLICAS: '0'` and add this repository to the dispatcher
allowlist. Apply the GitOps change as one coordinated stage cutover so the
legacy runner and dispatcher do not claim the same Jira work. Confirm the
legacy replica count reaches zero and the dispatcher discovers one Console UI
profile. Run a controlled Jira ticket, PR feedback, Slack notification, and
cleanup cycle. Validate relevant browser/E2E work if its credentials and
network routes are approved for the sandbox.

## Rollback

Remove this repository from the dispatcher allowlist and let in-flight sessions
drain. Restore `BOT_KEDA_DESIRED_REPLICAS: '1'` for the legacy target, then
verify the existing schedule resumes pickup. Retain the previous runner image
digest and GitOps revision until validation is complete. Repeat these gates for
any additional environment found in the deployment inventory.
