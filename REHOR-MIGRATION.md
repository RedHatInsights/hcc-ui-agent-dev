# Console UI Rehor dispatcher migration

The current app-interface source has one Console UI target: `devbot-ui` in
`platform-frontend-ai-dev-stage` on `hcmais01ue1`. Check the live cluster and
other deployment sources before treating that inventory as complete. The legacy
runner remains scheduled for 09:00–18:00 Monday–Friday, America/New_York.

## Before cutover

1. Confirm the live Deployment, ScaledObject, image digest, instance ID, Jira
   label/board, Secret names and keys, and recent work history. Check whether
   other environments run this instance.
2. Build and promote a runner image from this repository with the pinned Rehor
   revision. Confirm the `latest` tag in the profile resolves to that build and
   that the deployed dispatcher supports its profile and preflights. Test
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
