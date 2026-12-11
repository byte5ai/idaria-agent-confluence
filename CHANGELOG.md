# Changelog

## Unreleased

- Breaking (0.7.0): follows the kernel's glossary code names (byte5ai/idaria#2978). `compat.core` is `>=2.0.0 <3.0`, so this version installs only on idaria core 2.x; a 1.x kernel refuses it. Builds against `@idaria/plugin-api` 2.0.0 and `@idaria/plugin-ui-helpers` 0.2.2 (exact devDependencies). The toolkit type `LocalSubAgentTool` is `LocalHelperTool`. Tools, keys and behaviour are unchanged.
- Packaging: `npm run package` now runs `tsc` itself on an empty `dist/` and stops on type errors, so the ZIP can no longer miss a module or carry files of deleted sources (byte5ai/idaria-plugin-starter#15). `npm run build` beforehand is no longer needed. No version bump.
- Build: `@idaria/plugin-api` and `@idaria/plugin-ui-helpers` from npm (exact devDependencies, ADR 0405); no idaria checkout needed. Packaging fails if the plugin-api version and the `compat.core` lower bound differ.
- Rollout: `compat.core` is now `>=1.120.0 <2.0`, so the next release installs only on idaria core v0.271.1 or newer. idaria.byte5.net runs v0.267, so publish to the idaria Hub only after its next deploy.
- The `package.json` inside the ZIP carries no `devDependencies` (ADR 0405 §7).
- Texts: README, manifest comments, code comments and two activation error messages use the words of the binding glossary (`docs/terminology.md` in byte5ai/idaria): administrator, kernel, secret, personality, helper; the German agent template says "Secrets". The packaging script and this changelog name the idaria Hub. Code names are unchanged. No version bump.

## 0.6.0

<!-- rebrand-keep:start -->
### Product rename omadia -> idaria

- The plugin id is now `@idaria/agent-confluence` (was `@omadia/agent-confluence`). Hard cut, no alias for the old id.
- `depends_on` names `@idaria/integration-confluence` (was `@omadia/integration-confluence`, needs >= 0.8.0); the agent-template capabilities and the peer/dev dependencies (`@idaria/plugin-api`, `@idaria/plugin-ui-helpers`) follow.
- The Teams tab DOM id `omadia-status` is now `idaria-status`.
<!-- rebrand-keep:end -->
- Unchanged: tools, permissions, Teams tab paths, behaviour.

## 0.5.0

- Capability plugin instead of a sub-agent (spec 2042 §5.10, ADR-0014,
  byte5ai/idaria#2053): `identity.kind` is now `tool` (no own credentials; it
  rides on `@idaria/integration-confluence`). The plugin id is unchanged.
- `activate` registers every tool of the `confluence.toolkit` service with
  `ctx.tools.register` and returns `{ close }`; it no longer returns a
  `toolkit` for a sub-agent. Tool names are unchanged.
- `AGENT.md`-style persona is gone: the `skills/` prompt partials
  (`playbook`, `runtime-note`) are removed. CQL patterns, the `expand`
  whitelist, answer rules and the write flow moved into the tool descriptions
  and `playbook.when_to_use`; the persona is now two inactive
  `agent_templates` (`playbook-assistant`, `playbook-assistant-de`).
- `capabilities[].side_effects` for all nine tools: read for search/get and
  for the three stage tools, write only for `confluence_commit_write`, which
  also declares its `writeCapabilities` to the kernel.
- Removed `llm:` preferences and `permissions.memory`. `description` is
  `en`/`de`. The ZIP no longer carries `skills/`.
- `compat.core` is `>=1.78.0 <2.0` (kind `tool`, `agent_templates`).
- Tests: `test/capabilityPlugin.test.mjs`; `scripts/check-skills.mjs` is gone
  with the skills.
- No model access and no network of its own: the plugin makes no `fetch` and
  uses no SDK; all Confluence traffic runs in the integration.
- Publish only after the S3a kernel (byte5ai/idaria#2140) runs on Fly.

## 0.4.0

- Teams tabs work again after idaria core #1596 (byte5ai/idaria#1620). The
  dashboards are now mounted three times:

  | Path | Auth | Content |
  |---|---|---|
  | `/p/agent-confluence/<page>` | `'session'` | the page for operators in a browser (unchanged) |
  | `/p/agent-confluence/teams/<page>` | `'public'` | data-free shell: gets a Teams SSO token via `getAuthToken()` and loads the page with it |
  | `/p/agent-confluence/teams/_data/<page>` | `'teams-sso'` | the same page, only for a kernel-verified Teams SSO token |

  `<page>` is `most-read` or `oldest`. The data router starts with a
  fail-closed guard (401 `auth.teams_sso_required` without
  `req.teamsSsoUser`) for cores that predate `'teams-sso'`.
- `ctx.uiRoutes` descriptors point at the shell (`/teams/most-read`,
  `/teams/oldest`), so channel-teams pins the shell as the tab URL. Tabs
  pinned before 0.4.0 still point at the session page and must be re-pinned.
- Manifest: `permissions.public_paths: ["/p/agent-confluence/teams"]` — the
  operator must grant it after the update, until then the Teams tabs answer
  401. `compat.core` is now `>=1.51.0 <2.0` (plugin-api with `'teams-sso'`).
- Every member of the Teams tenant who can open the tab sees the page titles,
  authors and links of the configured space, as read by the integration's
  service account.
- `npm test` also builds and runs `test/teamsTab.test.mjs` (data-free shell,
  401 without a Teams user, manifest declaration, route registration).

## 0.3.4

- The playbook no longer hard-codes the space key `HOME` (byte5ai/idaria#1493).
  The integration scopes every tool call to the space the operator configured,
  so the prompt now speaks of "the configured space" and tells the agent to take
  the real key from the `confluence_search` tool description and the name from
  `confluence_get_space()`. That covers the scope rule, the refusal sentence for
  other spaces, the "outside this space" hint and the link fallback (links are
  built from `_links.base` + `_links.webui`, never from a guessed host or key).
- Drop the dead managed-agent runtime from the playbook
  (byte5ai/idaria-agent-confluence#3): the Connection / Authentication / HTTP
  error sections, curl recipes and the bash tag-stripping snippet are replaced
  by a short proxy paragraph and tool-call recipes, and the runtime note no
  longer has to tell the model to ignore them.
- Recipes include `type = page ORDER BY lastmodified DESC`; this needs
  `@idaria/integration-confluence` >= 0.3.4 (byte5ai/idaria#1504). A 400 from
  Confluence now carries its reason, and the playbook tells the agent to fix
  the CQL from it.
- `npm test` runs `scripts/check-skills.mjs`, which fails on a hard-coded
  `HOME`, curl, `$confluence_*` env vars or shell snippets in `skills/`.

## 0.3.3

- Declare `confluence.client@1` and `confluence.toolkit@1` under
  `optional_requires:` (idaria#839). Both are resolved via `ctx.services.get`
  in activate() with an unconditional throw when absent, but their provider
  `@idaria/integration-confluence` still ships `provides: []`, so a `requires:`
  entry would be permanently unresolved and drop this agent from the eligible
  set. `optional_requires:` grants the same declaration the service gate asks
  for without a resolver edge; `depends_on` still orders the integration first.
  Retires the `@idaria/agent-confluence` row in
  `STANDALONE_LEGACY_SERVICE_GRANTS_2026_08_20`.
