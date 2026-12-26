# Connecting a Model

Imza talks to OpenAI-compatible endpoints and the Anthropic Messages API,
including models you host yourself. Open the **Connections** tab of Settings
at any time with `/connect` (or `/connections`). To connect external tool
servers instead, see [MCP servers](08_MCP-Servers).

![Connections modal](images/connections.png)

A connection needs two things: a credential and an endpoint. Most providers
take an API key, which you paste into `/connect`. A few are different, and
[Exceptions](#exceptions) covers those.

> API keys live in your OS keychain, not in `config.json`. On a machine with
> no keychain service, Imza keeps them in `config.json` for that run and warns
> you at startup. To choose that storage deliberately and silence the warning,
> set `preferences.credentials` to `plaintext`. See
> [Credentials](11_Configuration#credentials).

## Connecting via API Key

This is the path for every hosted provider and for a model running on your
own machine.

In the **Add Provider** section of `/connect`:

1. **Provider**: type to search the built-in catalog and press Enter. This
   covers OpenAI, Anthropic, and the rest of the catalog. For a server that is
   not listed, choose **Custom**; a Base URL field appears, for example
   `http://localhost:1234/v1`. Imza strips a trailing `/chat/completions`
   path.
2. **Label**: an optional name that tells apart two connections to the same
   provider, for example `my Ollama`. It is required when the provider is
   already connected, and it cannot contain `/`.
3. **API Key**: your key, masked in the list. Leave it empty for endpoints
   that need no key, such as a local server.
4. **Test**: checks the connection and fetches the model list. Once it shows
   `✓ <N> models`, the button becomes Save.

Existing connections appear at the top with a status (`✓` ready, `✗` failed,
`⟳` fetching), the masked key, and the model count. Press `DEL` on a row to
remove it, then confirm with `y`. The last connection cannot be removed.

Keyboard: `↑↓` navigate, `Enter` activate or save, `DEL` remove (`y`
confirms), `Tab` switch Settings tabs, `Esc` close. To re-fetch model lists
across connections, press `Ctrl+R` inside `/model`.

### Local Models and Custom Endpoints

Choose **Custom** in the provider picker to reach any OpenAI-compatible
server, including one on your own machine. Enter the base URL and leave the
key empty if the server needs none.

Imza sends OpenAI Chat Completions to a custom endpoint. A URL ending in
`/responses` uses the Responses API instead. If the first request fails with
an API error, Imza retries the other dialects. It remembers the one that
worked for that connection and model, so later turns start on it.

## Subscription Sign-in (OpenAI)

Pick the subscription entry in the provider picker and the API key field is
replaced by a sign-in pane. Imza requests a device code and shows it with the
full verification URL, so a remote SSH session can open the link by hand. The
URL is also a clickable hyperlink where the terminal supports it. Imza opens
the page in your browser and polls until you approve, or until a fifteen
minute limit expires.

Credentials are stored on the connection and refreshed automatically before
they expire. Use a different Label to sign in with more than one account.

![OpenAI subscriptions](images/connect-openai.png)

## Amazon Bedrock without a key

Bedrock works two ways. Paste a Bedrock API key into `/connect` and Imza sends
it as a bearer token, like any other provider. Or leave the key empty and Imza
signs each request with SigV4 using the machine's own AWS identity. This is
the same pattern as OpenAI sign-in: no long-lived secret is pasted anywhere,
the credential comes from where the machine already keeps it.

With the key empty, Imza looks up credentials in this order:

1. `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, plus the optional
   `AWS_SESSION_TOKEN`
2. `AWS_WEB_IDENTITY_TOKEN_FILE` and `AWS_ROLE_ARN`, as on Kubernetes pods
   with IRSA
3. `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`, as on ECS and EKS tasks

If none of these resolve, the request fails and Imza shows the error instead
of sending it unsigned. Set `AWS_REGION` to pick the region; it defaults to
`us-east-1`.

## Exceptions

A few providers run in your own cloud tenancy, where the endpoint URL depends
on an environment variable from the provider catalog rather than a fixed
address (for example, Databricks connects through Unity Gateway at
`/ai-gateway/mlflow/v1` on your `DATABRICKS_HOST`). Export the variable in the
shell that starts Imza, then add the provider in `/connect` as usual.

| Provider | Export |
| -------- | ------ |
| Databricks | `DATABRICKS_HOST`, your workspace URL |
| Azure OpenAI | `AZURE_RESOURCE_NAME`, the resource name |
| Cloudflare Workers AI | `CLOUDFLARE_ACCOUNT_ID` |
| Amazon Bedrock | `AWS_REGION`, optional, defaults to `us-east-1` |

The API key still goes in the connections screen, and Imza stores it in your
keychain. For Bedrock that key is a Bedrock API key, not an access key pair.
Imza sends it as a bearer token. To authenticate with the machine's own AWS
identity instead, see [Amazon Bedrock without a key](#amazon-bedrock-without-a-key).

These four providers have no model-listing endpoint, so their model list comes
from the built-in catalog. Test still sends a real one-token request, so a key
the provider rejects fails instead of being saved.

If a variable is unset, the connections screen names it and refuses to test.

### When Testing Fails

| What you see | What it means |
| ------------ | ------------- |
| `Missing DATABRICKS_HOST`, or another variable | Export that variable in the shell that starts Imza, then restart it. |
| `401`, `invalid api key`, `authentication` | The key is wrong, expired, or belongs to a different account than the variable names. |
| `404`, `not found`, `model isn't supported` | The variable points at the right host, but the region, resource, or workspace has no such model. |
| `403`, `permission` | The key is valid and lacks access to the model or workspace. |
| Connection refused, or a timeout | The host in your variable is unreachable. Check for a typo, a private endpoint, or a firewall. |

The message is the provider's own wording, so it is the most reliable clue. A
wrong model name causes most `404`s, and a key copied from a different
workspace causes most `401`s.

## Migrating from OpenCode or Codex

If you have used [OpenCode](https://opencode.ai) or the
[Codex CLI](https://github.com/openai/codex) on this machine, Imza notices on
its first launch and offers to bring their settings over. The wizard lists the
tools it found. Pick one and press Enter to import, or Esc to skip. Nothing is
read or written until you choose, and only the tool you picked is imported.

The import covers:

- **Provider connections.** Every provider that has a credential, read from
  the tool's config and its credential store. Keys are stored the same way as
  any other connection (see [Credentials](11_Configuration#credentials)). Your
  default model becomes the active one.
- **MCP servers.** Local servers keep their command, args, environment and
  working directory. Remote servers keep their URL and headers, and a
  `Bearer` header becomes the server's token. OAuth-protected servers are
  added without credentials. Sign in to them from `/mcp`.
- **Instruction files.** Local paths from the tool's instruction list.

Providers the tool knows but Imza's catalog does not are added as **Custom**
connections under the tool's name, when they have an endpoint. Custom models,
agents, permissions and skills are not migrated. Entries Imza cannot use are
left out quietly. The wizard reports only a file it could not read.

OpenCode keeps its logins in its own database. Imza asks the `opencode`
command to export them with `opencode auth export`. If the command is not on
your `PATH` or fails, Imza reads OpenCode's older `auth.json` instead and says
so in the wizard. Both OpenCode's current config layout and its older one are
read.

For Codex, a ChatGPT login carries over as a working subscription connection
and an API key as the `openai` connection. Custom providers from
`config.toml` come over with the key from the environment variable they name,
so that variable must be set when Imza starts.

The wizard appears only when Imza has no connections yet. If you skip it and
change your mind later, open `/connect` and add the providers by hand.

## Choosing the Active Model

`/model` opens the model picker. It lists every model from all your
connections. Filter by model name, model id, or provider. Each row shows the
provider, model id, and context window where known. Long lists scroll to
follow the cursor. Your current model is tagged `· current` at the top. Press
`Enter` to switch, or `Ctrl+R` to refresh model lists from your providers.
Embedding, speech, and image-generation models are hidden.

## Reasoning Effort

`/variant <effort>` sets the reasoning effort sent with each request: `off`,
`low`, `default`, or `high`. The active effort shows in the status line next
to the model name.

Imza translates the effort into what your provider and model support, and
omits the fields they do not.

Your model and variant choices persist to the `providers` and `models`
sections of your configuration file. Override them for one run with
`imza --model|-M <model>` or `--variant|-V <variant>`.

See [Configuration](11_Configuration#models-and-reasoning-effort) for the keys
and how reasoning effort is applied, and the
[command line reference](Home#command-line).
