# Connecting a Model

Imza talks to OpenAI-compatible endpoints and the Anthropic Messages API,
including models you host yourself. Open the connections screen at any time
with `/connect`. To connect external tool servers instead, see
[MCP servers](08_MCP-Servers).

![Connections modal](images/connections.png)

> API keys live in your OS keychain, not in `config.json`. On a machine with
> no keychain service, Imza keeps them in `config.json` for that run and warns
> you at startup. To choose that storage deliberately and silence the warning,
> set `preferences.credentials` to `plaintext`. See
> [Credentials](10_Configuration#credentials).

## Ways to connect

A connection needs a credential and an endpoint. Imza gets them from one of
three places.

| Source | What you do | Where it lives |
| ------ | ----------- | -------------- |
| API key | Paste the key into `/connect` | Your keychain |
| Subscription | Sign in with your ChatGPT plan | Your keychain |
| Environment | Export a variable in the shell that starts Imza | The variable |

Most providers take an API key. The subscription entry is the only one that
signs in instead. Four providers build their endpoint from an environment
variable and still take an API key, so they use two sources at once.

## Adding an API-key provider

In the Add Provider section:

1. **Provider**: type to search the built-in catalog and press Enter. Choose
   Custom for any OpenAI-compatible endpoint. A Base URL field appears, for
   example `http://localhost:1234/v1`. Imza strips a trailing
   `/chat/completions` path.
2. **Label**: an optional name that tells apart two connections to the same
   provider, for example `my Ollama`. It is required when the provider is
   already connected, and it cannot contain `/`.
3. **API Key**: your key, masked in the list. Leave it empty for endpoints
   that need no key.
4. **Test**: checks the connection and fetches the model list. Once it shows
   `✓ <N> models`, the button becomes Save.

Existing connections appear at the top with a status (`✓` ready, `✗` failed,
`⟳` fetching), the masked key, and the model count. Press `DEL` on a row to
remove it, then confirm with `y`. The last connection cannot be removed.

Keyboard: `↑↓` navigate, `Enter` or `DEL` remove, `Esc` close, `Ctrl+R`
refresh model lists.

## Subscription sign-in (ChatGPT plans)

Pick the subscription entry in the provider picker and the API key field is
replaced by a sign-in pane. Imza requests a device code and shows it with the
full verification URL, so a remote SSH session can open the link by hand. The
URL is also a clickable hyperlink where the terminal supports it. Imza opens
the page in your browser and polls until you approve, or until a fifteen
minute limit expires.

Credentials are stored on the connection and refreshed automatically before
they expire. Use a different Label to sign in with more than one account.

![OpenAI subscriptions](images/connect-openai.png)

## Cloud providers

Four providers run in your own cloud tenancy. Imza builds their endpoint from
a variable instead of a fixed address, so export the variable in the shell
that starts Imza. The provider then works like any other.

| Provider | Export |
| -------- | ------ |
| Databricks | `DATABRICKS_HOST`, your workspace URL |
| Azure OpenAI | `AZURE_RESOURCE_NAME`, the resource name |
| Cloudflare Workers AI | `CLOUDFLARE_ACCOUNT_ID` |
| Amazon Bedrock | `AWS_REGION`, optional, defaults to `us-east-1` |

You still enter the API key in the connections screen, and Imza stores it in
your keychain. For Bedrock that key is a Bedrock API key, not an access key
pair. Imza sends it as a bearer token and does not sign requests with AWS
credentials.

These four providers have no model-listing endpoint, so their model list comes
from the built-in catalog. Test still sends a real one-token request, so a key
the provider rejects fails instead of being saved.

If a variable is unset, the connections screen names it and refuses to test.

### When testing fails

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

## Custom endpoints

Choose Custom in the provider picker to reach any OpenAI-compatible server,
including one on your own machine. Enter the base URL and leave the key empty
if the server needs none.

Imza sends OpenAI Chat Completions to a custom endpoint. A URL ending in
`/responses` uses the Responses API instead. If the first request fails with
an API error, Imza retries the other dialects and remembers the one that
worked for that connection and model, so later turns start on it.

## Choosing the active model

`/model` opens the model picker. It lists every model from all your
connections, filterable by text, with the provider, model id, and context
window where known. Your current model is tagged `· current` at the top. Press
Enter to switch. Embedding, speech, and image-generation models are hidden.

## Reasoning effort

`/variant <effort>` sets the reasoning effort sent with each request: `off`,
`low`, `default`, or `high`. The active effort shows in the status line next
to the model name. Imza translates it into what your provider and model
support, and omits the fields they do not.

Your model and variant choices persist to the `providers` and `models`
sections of your configuration file. Override them for one run with
`imza --model|-M <model>` or `--variant|-V <variant>`.

See [Configuration](10_Configuration#models-and-reasoning-effort) for the keys
and how reasoning effort is applied, and the
[command line reference](Home#command-line).
