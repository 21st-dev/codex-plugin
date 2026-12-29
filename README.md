<p align="center">
  <a href="https://21st.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/logo-dark.svg"><img src="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/logo-light.svg" height="32" alt="21st"></picture></a>
</p>

<p align="center">
  <a href="https://21st.dev"><img src="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/marks.png" width="152" alt=""></a>
</p>

<h1 align="center">21st for Codex</h1>

<p align="center"><strong>Give your agent taste</strong></p>

<p align="center">
  Codex finds real interfaces with their code, shows you options
  and checks the UI it wrote.
</p>

<p align="center">
  <a href="https://21st.dev">Open 21st</a> ·
  <a href="https://21st.dev/docs">Docs</a> ·
  <a href="https://x.com/i/chat/group_join/g2131617220790821258/8G9mRT8ILp">Community on X</a> ·
  <a href="https://21st.dev/mcp/support">Support</a>
</p>

<p>
  <a href="https://21st.dev/docs/inspiration">
    <picture>
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/inspiration-phone.webp">
      <img src="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/inspiration.webp" width="100%" alt="Searching 21st for the moment “Send invitations”. One result is picked and saved to Personal Taste.">
    </picture>
  </a>
</p>

Find real UI components, themes, templates and landing page sections with
their code, put options in front of the user to pick, check UI code against one
design rule set, draw screens on canvases, and make editable product videos. The
video workflow uses the coding agent's own reasoning and the same project
operations as the web editor.

## Install

```bash
codex plugin marketplace add 21st-dev/codex-plugin
codex plugin add 21st@21st
```

Connect your 21st account when Codex asks. Then try: "Find a pricing section on
21st and add it to this page".

Your agent reads the Taste you saved on 21st.dev through this plugin. Notes kept
in a project's folder, and canvases drawn from files on your computer, come from
the 21st CLI. One command adds them:

```bash
npx -y @21st-dev/cli@latest setup
```

<p>
  <a href="https://21st.dev/docs/canvas">
    <picture>
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/iteration-phone.webp">
      <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/iteration.webp">
      <img src="https://raw.githubusercontent.com/serafimcloud/21st/main/.github/assets/iteration-loop.webp" width="100%" alt="Two directions of a launch page side by side on a canvas. A comment on the second one asks for a smaller headline, and version 2 follows.">
    </picture>
  </a>
</p>

## Bundled workflows

The shared source pack contains the default `21st` skill (find, show,
draw and check UI, build in the project's own language) and three optional packs:
`21st-registry`, `21st-design-sync` and `21st-video`. `21st-video`
discovers video blocks, creates a project, opens the editor, applies
revision-aware ops, uploads real assets, checks frames, proposes variants, and
exports.

The server lists `find`, `show`, `create`, `check`, `taste_recall`, `taste_learn` and `more`. The video tools are reached through `more {tool, arguments}`: `video_list_blocks`, `video_search_blocks`,
`video_create_project`, `video_get_doc`, `video_apply_ops`,
`video_propose_variants`, `video_upload_asset`, `video_finalize_asset`, `video_snapshot`,
`video_export`, and `video_export_status` when offered by the connected
server. Each tool works without a widget; the real editor opens in the
in-app browser. Tool availability is checked before starting a workflow.

## Working on this plugin

The rest is for people who change the plugin.

### Local testing

The monorepo marketplace is `.agents/plugins/marketplace.json` at the repo
root. It points to this directory, `distribution/codex-plugin`, so there is
one canonical package instead of a duplicate under `packages/`.

1. Run `pnpm skills:build`, `pnpm skills:check`, and `pnpm plugin:check` from
   the monorepo root.
2. Register and install a cached package with the CLI:

   ```bash
   codex plugin marketplace add ./distribution/codex-plugin
   codex plugin add 21st@21st
   ```

   The repo marketplace can also appear in the desktop Plugins Directory as
   **21st Repository Plugins**. Refresh the desktop app's plugin discovery
   when needed; a fresh CLI session reads the installed package independently.
3. Connect the 21st account when prompted. The entry requests authentication
   on install; the endpoint advertises OAuth discovery.
4. In a new chat, ask: "Make a launch video for this repo and open the
   editable project beside the chat."
5. Verify that the editor opens, reflects a tool edit, preserves a manual
   edit, and resolves the selected layer. Then check a variant, a snapshot,
   and an export.

Repo marketplace paths resolve from the repo root. Codex installs a cached
copy, so reinstall the package after source changes and test in a fresh chat
or CLI session. This does not establish that an already-running desktop chat
has reloaded its tools. See the [official plugin packaging documentation](https://developers.openai.com/plugins/build/plugins#install-a-local-plugin-manually).
The offline checks validate packaging; they do not establish successful
installation, OAuth, editor iframe behavior, or rendering in the actual host.

### Standalone marketplace

The dedicated public repository mirrors this directory when explicitly
released. Its `.agents/plugins/marketplace.json` points to `./`. Add the
marketplace through the CLI, then install and test in the desktop app:

```bash
codex plugin marketplace add 21st-dev/codex-plugin
codex plugin add 21st@21st
```

For a local package-only source, use
`codex plugin marketplace add ./distribution/codex-plugin` from the monorepo.
See [Add a marketplace from the CLI](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli).
No public submission is performed by this package or its build/check commands.

### Auth and editor handoff

The portable `mcp.json` connects to `https://21st.dev/api/mcp` using
`streamable-http` without embedding credentials. The repo marketplace uses
`policy.authentication: ON_INSTALL`. Account authorization is enforced by
the server. A created project's editor URL contains a short-lived, single-use
handoff, allowing the separate editor browser to edit and export the same
project. The browser session is scoped to that project; account actions such
as sharing or creating another project still require Clerk sign-in.

The compatibility `.mcp.json` declares OAuth under
`extensions["com.openai"].auth`, with 21st's sign-in endpoints and dynamic
client registration. That is what OpenAI's directory reads, and it does not
accept a remote server entry with an API key, a fixed bearer token or headers.
The portable `mcp.json` stays at the type and the url: with an `extensions`
block in it, Codex (0.156 and 0.174) drops the server.

For the directory, `pnpm plugin:zip` writes a Codex-format ZIP without the
portable manifest, so the directory reads `.mcp.json` and the overlay. Upload
that file, not a ZIP of this folder.

Someone who wants to use an API key instead adds the server by hand in their
own Codex config:

```toml
[mcp_servers.21st]
url = "https://21st.dev/api/mcp"
bearer_token_env_var = "API_KEY_21ST"
```

OAuth discovery and a local install still require a hands-on host check.
The marketplace authentication policy alone does not prove the OAuth flow.

For a standalone CLI login, use the bundled server's name and endpoint:

```bash
codex -c 'mcp_servers.21st.url="https://21st.dev/api/mcp"' mcp login 21st --oauth-client-registration auto
```

This command-specific server override leaves the stored server configuration
unchanged; successful login stores OAuth credentials. `--no-browser` supports
manual authorization and callback entry. Pre-registered clients must use the
exact callback Codex displays, as described in [OAuth client registration and callbacks](https://learn.chatgpt.com/docs/extend/mcp#oauth-client-registration-and-callbacks).

### Layout

```text
plugin.json                       # portable identity + OpenAI presentation
mcp.json                          # portable streamable-http MCP server
.agents/plugins/marketplace.json  # standalone local marketplace
.codex-plugin/plugin.json         # legacy compatibility fallback
.mcp.json                         # legacy API-key connection
marketplace.json                  # compatibility copy of the marketplace
assets/icon.svg                   # current /logo-icon.svg artwork
skills/                           # generated from distribution/source
```

The root manifest uses the Agent Plugins schema and `extensions.com.openai`.
The compatibility overlay is retained for older loaders; its metadata stays
in sync, but hosts use the root extension when present. See
[Plugin structure and metadata](https://developers.openai.com/plugins/build/plugins#plugin-structure).
Screenshots will be added after the real host workflow has been captured.
Local rendering, fullscreen MCP Apps UI, and public submission remain future
work.

## Community and support

[Join the 21st community on X](https://x.com/i/chat/group_join/g2131617220790821258/8G9mRT8ILp) for setup questions and feedback.
For account or billing issues, [contact support privately](https://21st.dev/mcp/support).
Keep API keys and account details out of the group chat.
