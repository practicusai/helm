# Upgrade Practicus AI to 27.1.0

Use a maintenance window to install the matched 27.1.0 release, migrate Console's PostgreSQL database, and replace running workloads before reopening access.

## Tested upgrade

The direct upgrade from 26.4.3 to 27.1.0 succeeded on the first attempt in one Amazon EKS environment running Kubernetes 1.35.11, Istio 1.31.0, and PostgreSQL 15.17.

The test installed the Console Helm chart 27.1.0. Console and Home ran 27.1.0 images matching the published digests. After the upgrade, the database reported 166 applied migrations and none pending. A three-case API smoke suite using SDK 27.1.0 passed all three checks: reachability, worker lifecycle, and authenticated app lifecycle.

The other Helm charts were not installed as part of this test, and no other platform was tested.

## 1. Prepare the upgrade

- Inventory Console, Home, worker and workspace images (including CPU and GPU), AppHost, ModelHost, add-ons and system apps. Record running digests, chart versions, namespaces and Helm release names. Keep the previous artifacts and record the app versions, routes and deployment settings you would restore.
- Confirm registry, Kubernetes and Helm access, database connectivity and schema-change permissions, and access to the object stores. Assign a restore owner. Rehearse the upgrade and restore on a populated copy before scheduling production. Ask Practicus AI support about upgrade paths from other starting versions.
- Record `showmigrations --list` from the current Console image and preserve the `django_migrations` table with the database. If a prerelease used an earlier form of a consolidated migration, have its history checked before proceeding. Do not fake migrations or edit the history to make a check pass.
- Review Helm overrides against the new chart. The chart defaults `advanced.oidcPkceRequired` to true; the bare Console process defaults `PRT_OIDC_PKCE_REQUIRED` to false. Check that Console OAuth authorization-code clients support PKCE with `S256`; a linked add-on can override the provider policy. External IdP sign-in has its own PKCE setting. In **Console admin → Platform Auth → Identity Providers**, check the saved connection and preview a sign-in before enabling it. Test IdP and LDAP sign-in, group mappings and deployer permissions. Keep a tested local superuser login for recovery.
- If Console provisions Git accounts or tokens on a server with a private CA, configure trust before the upgrade (see section 4). If Airflow DAGs embed refresh tokens in DAG parameters, worker JSON or legacy Airflow Variables, move them to an Airflow Connection. Have an Airflow admin create an HTTP connection with the platform refresh token in its password field, then set `refresh_token_conn_id` on `prt.WorkerConfig` to that connection ID. The default connection ID is `practicus_default`.

### Back up one consistent recovery point

Pause schedules, deployments, uploads and other writes, including workloads that can write to the backed-up stores. Keep writes paused through validation; use disposable data and test identities for the checks.

1. **PostgreSQL:** Take a restorable snapshot or a custom-format `pg_dump`. Preserve database roles, ownership, grants and required extensions. With a libpq service entry named `console-source` and credentials supplied through your usual secure channel, for example:

   ```bash
   pg_dump --dbname=service=console-source --format=custom --file=console-before-upgrade.dump
   pg_restore --list console-before-upgrade.dump
   ```

   Listing the archive checks that it is readable. Prove recovery by restoring to a separate database and testing it.
2. **Object storage and volumes:** Snapshot or copy the configured app and model artifact buckets and prefixes, and any add-on data, workspace volumes or external databases needed to restore service. Record object versions or snapshot IDs, access policies and how to restore them. Verify that you can read representative artifacts from the copy.
3. **Configuration:** Securely back up Helm values, deployment overrides, ConfigMaps, Secrets or their external references, ingress/TLS settings and IdP/add-on configuration. Preserve signing keys, encryption keys and session configuration. Record where to obtain them during a restore; keep sensitive backups access-controlled.

Stop if the backups cannot be restored together, the migration history is unexplained, or the matched artifacts are unavailable.

## 2. Install and check the database migration

Update your stable `practicusai` Helm repository (`helm repo update practicusai`). The example uses the standard `practicus-console` release. Use your existing release name, set `PRT_NS` to your namespace, and use your reviewed site values files. Ensure any image overrides select the matching 27.1.0 images.

```bash
helm upgrade practicus-console practicusai/practicus-console \
  --namespace "$PRT_NS" --version 27.1.0 \
  --values values-keys.yaml --values values.yaml --wait
```

By default Console runs the migration at startup. If `database.bypassAutoMigration: true` is set, the chart sets `PRT_BYPASS_AUTO_DB_MIGRATION=true` and skips it. Run the matching `practicus-migrate-console-db` chart or run the following once from the new Console deployment while access is still paused. Do not run multiple migrators against the same database.

```bash
kubectl -n "$PRT_NS" exec deployment/prt-depl-console -c prt-cnt-console -- \
  /usr/local/practicus/migrate_db.sh
```

That script runs `prt_migrate_db`, which applies the schema and seeds system policies. For automatic migration, inspect the new Console pod's startup logs; set `CONSOLE_POD` to that pod's name. For the separate migration chart, check that `prt-pod-migrate-db` completed successfully and inspect its logs.

```bash
kubectl -n "$PRT_NS" logs "$CONSOLE_POD" -c prt-cnt-console
kubectl -n "$PRT_NS" exec "$CONSOLE_POD" -c prt-cnt-console -- \
  python3 /usr/local/practicus/manage.py showmigrations --list
```

**Console can become ready after a failed migration.** Look for the migration command's `Completed Practicus AI console db schema migration` message and inspect preceding errors, including seed errors. The startup script's `Completed database migrations` can appear even after `Database Migration failed`. Require all expected migrations to be `[X]` on the intended database.

Check seeded exchange pairs and app permissions under `apps/sys` in Console admin. For example, check the `assistant` → `agent-foundry` pair, `app_catalog_read` and `app_visibility_read` for `app-explorer`, and `user_impersonation` and `worker_launch` for `orchestrator`. Verify the **System App Deployers** group has deploy rights on `apps/sys` and the UI deployment permission. Check that deliberately disabled rows stayed disabled. Apps on custom prefixes need their own rows. Stop before opening traffic if any check fails.

## 3. Replace running workloads

1. Deploy matching Home, worker and workspace images, and add-ons. Replace existing workers and workspaces; rebuilding an image does not replace running pods. Rebuild custom images and app/model dependencies with the matching SDK. Check running image IDs against the approved digests.
2. Publish participating apps as new versions with approved deployer accounts. Review **Off with UI** in the app-version admin list first. Set `browser_enabled=True` for intended UIs and give those deployers `users.can_deploy_ui_apps` along with their app deployment rights. API-only versions stay off. Creating a new app requires **Can deploy apps** or **Admin** on the prefix. Use an active, restricted non-superuser in **System App Deployers** for system apps; grant it only the deployment settings, compute and targets it needs.
3. For app versions you retain, use **Update selected App version(s)** or **Re-create selected App version(s)** in Console admin to refresh the deployment and app routing. Check every reachable version and stage route. Refreshing routing alone does not replace pods. For models, use **Update selected Model Deployments** or **Re-create selected Model Deployments** to install the new runtime, then **Update selected models APIs** on the models to refresh their routes. Updating a ModelDeployment alone does not refresh model routes. Re-rendered workloads need their current credentials Secret and mounted `grants.json` with the intended permissions. Verify both without reading credential values.
4. After upgrading Console, remove the retired model docs VirtualServices. Set `HOST_NS` to the hosting namespace. List and inspect the matches before deleting them:

   ```bash
   kubectl -n "$HOST_NS" get virtualservice -l app.practicus.ai/virtsvc_category=prt-virtsvc-modelhost-docs
   kubectl -n "$HOST_NS" delete virtualservice -l app.practicus.ai/virtsvc_category=prt-virtsvc-modelhost-docs
   ```

   Verify the former docs deployments also run the new runtime. Existing model artifacts do not need re-uploading solely for the routing change. If a model uses legacy AutoML 1 and requires PyCaret, re-export or retrain it with AutoML 2 or another supported format before replacing the runtime. Republish models whose code or dependencies need updating.
5. If you use App Explorer, redeploy it with `app_catalog_read` and `app_visibility_read`. With an App Explorer admin session bearer, POST `{}` to `/internal/trigger-index` relative to its API base. Wait for the background index to finish before checking shared-app discovery, authorized docs access and endpoint flags in indexed versions. Keep production direct-call permissions off until the intended and refused paths below pass.

## 4. Update apps, clients and integrations

### SDK and CLI

- Use CPython 3.12 and install the matching SDK (`pip install practicuscore==27.1.0`). Replace flat CLI commands with grouped ones; run `prtcli --help` and `prtcli worker create --help`, for example. Move Streamlit pages to `prt.apps.st.*` and supported session helpers rather than reading platform cookies directly.
- `prt.metadata.search_tables_async`, `search_dashboards_async` and `search_mlmodels_async` no longer take `domain_fqn` directly. Passing it raises `TypeError`. Use `scope=prt.metadata.MetadataSearchScope(domain_fqn="finance")`; add `service_names` to the same scope if you also filter by service.
- In app session and assistant helpers that validate explicit tokens, a supplied token is used unchanged or refused. Blank, malformed, expired, near-expiry or known wrong-target tokens can raise `prt.exceptions.ExplicitTokenError`. Explorer and Checkpointer send an explicit token without using their shared token cache; the service can still reject it. Renew your own cached token with the no-token call. For another user, get a fresh token for that same user, such as through a `token_provider`. Never retry a user's call with the app's identity.
- `APITool` rejects a blank token and a token combined with `auto_token=True`. Auto-managed tokens still renew and are no longer exposed through `tool.token`. Standalone model and add-on session helpers retain their existing renewal behavior; use the app session helpers when you need to preserve a supplied identity.

#### SDK root migration

Before upgrading the SDK, search your code for the names below in both direct imports and attribute access. In the table, `prt` means `import practicuscore as prt`.

| Previous name at the package root | Use in 27.1.0 |
| --- | --- |
| `get_region_list` | `prt.regions.get_region_list` |
| `region_factory` | `prt.regions.region_factory` |
| `set_default_region` | `prt.regions.set_default_region` |
| `create_workspace` | `prt.regions.create_workspace` |
| `get_or_create_worker` | `prt.regions.get_or_create_worker` |
| `ModelServer` | `prt.models.server` |
| `PrtList` | `prt.regions.PrtList` for type annotations. Use the collection returned by the SDK as-is. |
| `MetadataSearchScope` | `prt.metadata.MetadataSearchScope` |
| `Log`, `get_logger`, `get_user_logger` | Use `prt.get_app_logger()` for app logging. The SDK's internal enum is `practicuscore.log_manager.Log`. |
| `TrinoPolicyRequest`, `TrinoRowFilter`, `TrinoColumnMaskRule`, `TrinoColumnMask` | Define these request and response models in your app with the same JSON fields. There is no replacement SDK import. |
| `DeprecatedAlias` | Remove this SDK-internal helper from app code. If you need to keep an alias for your own app, define it there. |
| `trust_local_certificates` | Remove the explicit call. The SDK handles local certificate trust at import time according to its configuration. |
| `main` | Use `prtcli` or `python -m practicuscore`. |
| `api_base`, `api_k8s`, `code_helper`, `core_def`, `util` | Use a documented SDK API where available, or import the submodule explicitly. |

A bare `import practicuscore as prt` no longer loads some submodules for you. If your code reads `prt.core_def.CoreDef`, use `from practicuscore.core_def import CoreDef` instead.

### Browser, MCP, docs and Git

- Use an app deployment setting with one replica and auto-scaling off for new browser-enabled Streamlit deployments.
- AppHost's browser-disabled API listener and ModelHost strip incoming `Cookie` and outgoing `Set-Cookie` headers, including on direct runtime connections. Responses apply `Content-Security-Policy: sandbox` and `X-Content-Type-Options: nosniff`. Use bearer or other supported non-cookie authentication. Browser-enabled AppHost listeners retain browser behavior.
- MCP `tools/list` requires a valid bearer for the target app by default, including for cached tools. A browser login cookie or a docs-only token is insufficient. Update clients to send the bearer. Set `PRT_MCP_DISCOVERY_AUTH_REQUIRED=false` on the AppHost runtime only if you intend public tool listing. This does not change `initialize` or tool invocation authorization.
- Authenticate A2A discovery as well as A2A calls. Have clients send a bearer accepted by the target app when fetching its agent card.
- Hosted app Swagger/ReDoc are gone. Use App Explorer or request `openapi.json` with an eligible bearer. ModelHost per-prefix `/docs`, `/redoc` and `/openapi.json` are gone. Remove `documentation_deployment` from model prefix admin writes. Use model discovery or `?get_meta=true` with a model session bearer.
- Console verifies certificates by default for Gitea/Forgejo HTTPS user checks, user creation and token creation. For a private CA, set Helm `certificateAuthority.enabled: true` with `certificateAuthority.publicKeyBase64` (a base64-encoded PEM bundle), or use `certificateAuthority.isOpenshift` for the cluster-injected bundle. Outside Helm, set `REQUESTS_CA_BUNDLE` in Console's environment to a PEM bundle path. Include other roots the process needs. The SDK omits `verify_ssl` by default. An explicit `verify_ssl=false` in an API request (Python `verify_ssl=False`) applies only to that provisioning request. This does not force HTTPS or change SDK-to-Console TLS.

### Identity and approvals

- Use a normal Console credential for Console APIs. The shared superuser admin check refuses app-stamped (`wl`) and impersonated (`imp_by`) credentials, even for superusers. Use a direct active-superuser bearer or session for those operations. For model deployment operators, use active non-superusers with `users.can_manage_model_deployments`, access to Model Explorer and grants on the dedicated model prefix. Use a matching Model Explorer deployment with scoped mints and a store approved for operator hosts. This path permits only granted model operations.
- For live user calls, opt in with `APISpec(allow_delegation=True)` and exchange the live user bearer for a bearer for the destination app. Use app-to-add-on exchange in place of the retired add-on impersonation mint. For background work, store a trusted schedule owner and mint at execution time with `require_grant=True` and the supported scope (`worker` or `model_deployments` for Console mints). Unscoped and refresh-token impersonation mints are refused. The old `users.can_impersonate_users` permission no longer authorizes mints.
- As an active superuser, add a pair under **App Exchange Pairs** in Console admin or POST to `/console/api/apphost/admin/exchange-pairs/`. Set `actor_prefix`, `actor_name`, `target_prefix`, `target_name` and `enabled`. Prefer exact app names; a blank target name covers the whole target prefix, including future apps. A pair trusts the calling app's code and does not grant the user target access. Add workload permissions in **App Permission Grants** or POST `app_prefix`, `app_name`, `permission` and `enabled` to `/console/api/apphost/admin/app-permissions/`. For a scheduler grant `user_impersonation` and `worker_launch` on its exact path. Upgrade seeding adds missing system rows without changing disabled rows; disable unwanted seeded rows rather than deleting them.
- Use `human_gated=True` for a write that only creates a pending request. It is metadata. Move caller restrictions to `direct_user_only=True` **before redeploying**. The latter accepts ordinary direct user sessions and eligible app sessions where the app acts as itself with permission for that target. It refuses delegated, impersonated and durable tokens, and cannot be combined with `disable_authentication=True`. Keep approval endpoints out of agent tools; the app still checks the approver's role and the pending request's state.
- `can_call_direct_user_only` defaults to off on exchange pairs. Turn it on only for an exact, trusted calling app that needs to act as itself on the target. It covers every `direct_user_only` endpoint there and grants no target access or approval role. Do not enable it for an app that runs agents. Turning a pair off prevents new issuance; tokens already issued may work until expiry.
- Check HTTP status and documented `code` when present, rather than matching upstream error text. Console returns a safe `reference` on unexpected failures. Capture newly issued connection credentials and hosting tokens when returned; admin readback does not recover write-only secrets. Use the effective requester and calling app or actor in audit records to distinguish user and workload activity.

## 5. Verify before reopening access

- Confirm running image IDs, bundled SDK, applied migrations and policy rows. Sign in through each configured method and check group-based access with both a permitted and a restricted user. Start an HTTPS worker or workspace and run a task on each compute type you use.
- Open an intended app UI and call a browser-off app with a bearer. Check that a test cookie never reaches browser-off app or model code and that `Set-Cookie` is stripped, at ingress and on direct runtime connections. Confirm app docs access with an eligible bearer and refusal with a cookie alone. Test MCP `tools/list` with and without a target bearer on a cold and warm server; if using the public-list override, check that tool invocation still requires its normal authorization.
- Run a prediction, metadata read, upload and cache reset with authorized test credentials; check affinity and streaming where used. Retired model docs URLs should return 404. Check that a model deployment operator can perform granted operations and an app or impersonated credential cannot use superuser admin APIs.
- Test an app exchange with a permitted and a restricted user. Verify refusal for a missing pair, lack of target access or a wrong-app bearer. Verify that a scheduled task runs as its stored owner and refuses a missing or disabled grant. Check audit records for the effective requester and calling app or actor without recording bearer values.
- Use a separate test pair to check approval access off → on → off. Verify that a direct user can approve when authorized, a delegated caller cannot, and an app acting as itself is admitted only with the pair permission. Use a fresh token after each change. Expect HTTP 403, an MCP tool error, or a WebSocket policy refusal, as appropriate. Check that the app still denies a caller who lacks the approval role.
- If applicable, test Git provisioning with the trusted private CA and run an Airflow DAG using its configured connection. Resume traffic and schedules only after the affected workflows pass.

## Troubleshoot and restore

| Symptom | Check and act |
| --- | --- |
| Console ready, schema or seed missing | Confirm the database target and whether automatic migration ran. Inspect the first error. Fix a permissions or configuration fault and rerun the release migrator once if safe. Restore if the database state is uncertain or the recovery window is closing. |
| UI fails or deploy returns `ui_publish_permission_required` | Check the target version and route, `browser_enabled`, and the deployer's permissions and credential type. Redeploy with a qualifying direct credential. |
| MCP listing or app exchange is refused | Check the exact target bearer and expiry, endpoint opt-in, named pair, user access and running app version. A cookie is not a substitute. |
| Git provisioning reports a certificate error | Check hostname, expiry and the chain from the Console pod. Fix trust or the server chain, then retry. |
| SSO or LDAP sign-in fails | Check the redirect URI, PKCE policy, IdP/LDAP reachability and group mappings. Use the tested local superuser login to repair configuration. |

If you roll back, stop traffic, schedules and writes; record any changes since the backup. Restore the **same recovery point** for PostgreSQL, object data, volumes and configuration. Restore required roles and extensions before loading a dump into a clean database. For example, with an empty recovery database configured as the `console-restore` service:

```bash
pg_restore --dbname=service=console-restore --single-transaction \
  --exit-on-error console-before-upgrade.dump
```

Redeploy the pinned previous release and workload versions against the restored stores. A Helm rollback by itself does not undo database or object writes. Before reopening traffic, check schema history, secrets/key availability, sign-in, routes, and representative app, model and worker calls. Reconcile any writes made after the recovery point before restarting schedules.

## Support

Practicus AI support can share the current list of known limits.
