# `integrated_channels` and `channel_integrations`: two copies of enterprise integrated channels

* **Discovered:** 2026-11-23
* **Checked against:** edx-enterprise `01b24b583f`, enterprise-integrated-channels `e1f0dbd749`,
  openedx-platform `b9e3b3b866` (not recorded at the time; these are the tips of the default
  branches on the discovery date)
* **Written by:** Claude; the model version was not recorded at the time. Edited for publication by
  Claude Fable 5.2 on 2026-12-16.
* **Method:** read from code, git history and GitHub only.

Enterprise "integrated channels" (SAP SuccessFactors, Canvas, Cornerstone and so on) exists as two
Python packages that can be installed side by side. This doc covers how they differ, what selects
between them, and how they are coupled to `enterprise`.

## The two implementations

| | Legacy | New |
|---|---|---|
| Python package | `integrated_channels` | `channel_integrations` |
| Lives in | `openedx/edx-enterprise` (`src/integrated_channels`) | `openedx/enterprise-integrated-channels` |
| Django app labels | `integrated_channel`, `sap_success_factors`, `canvas`, ... | `channel_integration`, `sap_success_factors_channel`, `canvas_channel`, ... |
| DB tables | `integrated_channel_*`, `sap_success_factors_*`, ... | `channel_integration_*`, `sap_success_factors_channel_*`, ... |
| Management commands | `transmit_learner_data`, ... | `ic_transmit_learner_data`, ... (`ic_` prefix) |
| REST API | `/integrated_channels/api/` | `/channel_integrations/api/` |
| Commits touching it | 2024: 122, 2025: 19, 2026: 4 (all tooling and chores) | 2025: 104, 2026: 122 |

The new package started as a copy of the legacy one. It was renamed from `integrated_channels` to
`channel_integrations` in its third PR "to avoid conflict with already present app in platform",
which is why the two can be installed side by side with separate tables.

The new package is not a plugin. It has no entry points, and the platform wires it in by hand: the
platform added the dependency and the `channel_integrations.*` apps to `OPTIONAL_APPS` in
https://github.com/openedx/openedx-platform/pull/36935.

New features in 2026 went to the new package only: SAP self-signed SAML auth, the Cornerstone
Transcript API, completion webhooks, `TpaOrgAllowlist`, structured logging, Snowflake.

## What selects between them

`ENABLE_LEGACY_INTEGRATED_CHANNELS` is read only by edx-enterprise, is never set in the platform,
and defaults to True. It was added in https://github.com/openedx/edx-enterprise/pull/2470 and
extended in https://github.com/openedx/edx-enterprise/pull/2483.

What it controls:

* `enterprise/signals.py`: whether grade and completion signals dispatch the legacy or the new
  `transmit_single_learner_data` tasks.
* `enterprise/utils.py` `get_integrations_for_customers`: which config models are queried.
* `enterprise/urls.py`: whether the legacy `cornerstone/`, `canvas/` and `blackboard/` routes are
  mounted. They shadow the new ones when on.

What it does not control:

* `enterprise/signals.py` always imports the legacy config models and
  `mark_orphaned_content_metadata_audit` at module level, and `enterprise/views.py` always imports
  `integrated_channels.cornerstone.utils`. So the legacy apps must be installed even with the
  toggle off.
* `/integrated_channels/api/` and `enterprise_learner_portal/` are always mounted.
* The new package's own receivers (webhooks on grade change and enrollment) and its social-auth
  pipeline step are always registered when it is installed.
* Scheduled jobs. Operators choose legacy or `ic_`-prefixed commands in their own cron.

## The default configuration reads and writes different tables

frontend-app-admin-portal uses `/channel_integrations/api/v1` with no fallback to the legacy API.
On a stock install, where the toggle is True:

* The admin portal reads and writes channel configs through the new API, into the new tables.
* Signal-driven learner transmissions use the legacy tasks, which read the legacy tables.

So an integration configured through the admin portal gets a config that the default transmission
path never sees, unless the toggle is also set to False. No operator-facing documentation of the
toggle was found.

## Moving data between them

* There is no Django data migration. Upgrading does not move anything from the legacy tables to
  the new ones.
* The new package has a copy command, `ic_migrate_data_from_legacy_app`, with per-customer
  filtering and bulk inserts, and a companion `ic_truncate_destination_tables`. It is MySQL-only
  (`INSERT IGNORE INTO ... SELECT`) and is marked temporary ("will be deleted").
* Not copied: `IntegratedChannelAPIRequestLogs`, which was deliberately removed from the mapping,
  and anything Degreed v1. The new package has no `degreed` app. Legacy has `degreed` and
  `degreed2`.
* The schemas were identical when the command was written and have since diverged. The new package
  has added fields (for example SAP `auth_type` and `sapsf_api_server_url`, Cornerstone
  `client_id` and `client_secret`) and models (`EnterpriseWebhookConfiguration`,
  `WebhookTransmissionQueue`, `TpaOrgAllowlist`). The command copies common columns only, so it
  should still run, but that was not tested.

## Coupling

* `channel_integrations` imports `enterprise.models`, `enterprise.utils`, `consent.models` and
  others throughout, without declaring the dependency.
* `enterprise` imports `integrated_channels` unconditionally and `channel_integrations`
  conditionally. With the toggle off that is a circular package dependency:
  enterprise -> channel_integrations -> enterprise.
* Retirement handlers for the legacy apps still live in edx-enterprise, with a TODO in the legacy
  `apps.py` to move them to the new repo.
