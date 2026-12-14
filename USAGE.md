The Orac project provides a Python API and a command-line interface (CLI) for interacting with OpenAI-compatible Large Language Models (LLMs). It focuses on defining LLM tasks using YAML configurations for prompts, multi-step flows, autonomous agents, and executable skills.

The core functionality revolves around the `Prompt` class for single interactions, the `Flow` class for orchestration, and the `Client` class for managing connections to various LLM providers.

### Initialization and Client Management

The project uses an explicit initialization pattern to manage LLM provider connections and user consent, ensuring secure access to API keys.

#### `orac.init()`

Initializes the global Orac client, handling provider configuration and interactive consent for accessing API keys stored in environment variables.

-   Initializes the global client instance.
-   Sets up the specified `default_provider` (defaults to OpenRouter).
-   Manages consent for accessing API keys from environment variables if `interactive` is True.

```python
import orac
from orac.config import Provider

# Initialize the client, typically handling consent interactively
# For demonstration, we use quick_init below, but this is the recommended way
# for applications that need to manage consent.

# client = orac.init(
#     interactive=True,
#     default_provider=Provider.OPENROUTER
# )
# print(f"Client initialized: {orac.is_initialized()}")
```

#### `orac.quick_init()`

Provides a non-interactive way to initialize the client using a direct API key, bypassing the consent mechanism.

-   Initializes the global client instance using a direct API key.
-   Sets the specified provider as the default.

```python
import orac
from orac.config import Provider

# Note: Replace "test-api-key" with a valid key for actual execution
client = orac.quick_init(Provider.OPENROUTER, api_key="test-api-key")

print(f"Client initialized: {orac.is_initialized()}")
```

#### `orac.get_client()`

Retrieves the globally initialized `Client` instance. Must be called after `orac.init()` or `orac.quick_init()`.

-   Returns the active global `Client` instance.
-   Raises a `RuntimeError` if the client has not been initialized.

```python
import orac

# Assuming client was initialized above
client = orac.get_client()

print(f"Client type: {type(client)}")
```

### Registering Custom Providers

Orac supports registering custom LLM providers programmatically, allowing you to connect to any OpenAI-compatible API endpoint. This is useful for self-hosted models, alternative providers, proxy servers, or development/testing environments.

#### Understanding Providers

Orac includes built-in support for several providers:
- `Provider.OPENAI` - OpenAI's API (`OPENAI_API_KEY`)
- `Provider.GOOGLE` - Google's Gemini API (`GOOGLE_API_KEY`)
- `Provider.ANTHROPIC` - Anthropic's Claude API (`ANTHROPIC_API_KEY`)
- `Provider.OPENROUTER` - OpenRouter's unified API (`OPENROUTER_API_KEY`)
- `Provider.AZURE` - Azure OpenAI Service (`AZURE_OPENAI_KEY`, `AZURE_OPENAI_BASE`)
- `Provider.ZAI` - Z.AI API (`ZAI_API_KEY`)
- `Provider.DEEPSEEK` - DeepSeek API (`DEEPSEEK_API_KEY`)
- `Provider.CLI` - Local CLI proxy (`CLI_API_KEY`)
- `Provider.CUSTOM` - For custom/self-hosted endpoints

Each provider has default base URLs and environment variable names. You can override these when registering.

#### `Client.add_provider(provider, ...)`

Registers a provider with the client, making it available for use with prompts, flows, and agents.

**Parameters:**
- `provider` - The provider to register (from `orac.Provider` enum)
- `api_key` - Direct API key (no consent or environment access needed)
- `api_key_env` - Environment variable name containing the API key
- `allow_env` - Allow reading from the provider's default environment variable
- `from_config` - Allow reading from stored configuration (requires consent)
- `base_url` - Custom base URL for the API endpoint
- `model_name` - Default model name for this provider
- `interactive` - Allow interactive consent prompting

```python
import orac
from orac.config import Provider

# Initialize client
client = orac.Client()

# Register OpenAI with direct API key
client.add_provider(
    Provider.OPENAI,
    api_key="sk-your-api-key-here"
)

print(f"Registered providers: {client.get_registered_providers()}")
```

#### Registering with Custom Base URL

You can register any OpenAI-compatible API by using `Provider.CUSTOM` with a custom `base_url`:

```python
import orac
from orac.config import Provider

client = orac.Client()

# Register a custom self-hosted LLM
client.add_provider(
    Provider.CUSTOM,
    api_key="your-custom-api-key",
    base_url="https://my-llm-server.company.com/v1/",
    model_name="my-custom-model"
)

# Set as default provider
client.set_default_provider(Provider.CUSTOM)

print(f"Default provider: {client.get_default_provider()}")
```

#### Using Environment Variables

You can register providers that read API keys from environment variables:

```python
import orac
from orac.config import Provider

client = orac.Client()

# Method 1: Use default environment variable (requires consent if interactive=True)
client.add_provider(
    Provider.OPENAI,
    allow_env=True,  # Reads from OPENAI_API_KEY by default
    interactive=False  # Skip interactive consent
)

# Method 2: Specify custom environment variable
client.add_provider(
    Provider.GOOGLE,
    api_key_env="MY_CUSTOM_GOOGLE_KEY"  # Reads from this env var
)

# Method 3: Custom provider with custom env var
client.add_provider(
    Provider.CUSTOM,
    api_key_env="MY_SELFHOSTED_API_KEY",
    base_url="http://localhost:8080/v1/",
    model_name="llama-3.1-8b"
)

print(f"Registered providers: {client.get_registered_providers()}")
```

#### Managing Multiple Providers

You can register multiple providers and switch between them:

```python
import orac
from orac.config import Provider

client = orac.Client()

# Register multiple providers
client.add_provider(
    Provider.OPENAI,
    api_key="sk-openai-key"
)

client.add_provider(
    Provider.GOOGLE,
    api_key="google-api-key"
)

client.add_provider(
    Provider.CUSTOM,
    api_key="custom-key",
    base_url="https://custom-api.example.com/v1/",
    model_name="custom-model"
)

# Set default provider
client.set_default_provider(Provider.OPENAI)

# List all registered providers
providers = client.get_registered_providers()
print(f"Available providers: {[p.value for p in providers]}")

# Get information about a specific provider
info = client.get_provider_registry().get_provider_info(Provider.CUSTOM)
print(f"Custom provider info: {info}")
```

#### Using Providers with Prompts

Once providers are registered, you can use them with prompts by specifying the provider parameter:

```python
import orac
from orac import Prompt
from orac.config import Provider
from pathlib import Path
import tempfile

# Register multiple providers
client = orac.Client()
client.add_provider(Provider.OPENAI, api_key="sk-openai-key")
client.add_provider(Provider.GOOGLE, api_key="google-key")

# Create a test prompt
temp_dir = Path(tempfile.mkdtemp())
prompts_dir = temp_dir / "prompts"
prompts_dir.mkdir()

(prompts_dir / "test.yaml").write_text("""
prompt: "What is 2+2?"
""")

# Use with OpenAI
prompt = Prompt("test", prompts_dir=str(prompts_dir), client=client)
# Will use the default provider unless overridden

from unittest.mock import patch

# Override provider at runtime
with patch('orac.client.Client.chat', return_value="4"):
    result = prompt.completion(provider=Provider.GOOGLE)
    print(f"Result from Google: {result}")
```

#### Removing Providers

You can remove a provider from the client:

```python
import orac
from orac.config import Provider

client = orac.Client()

# Add providers
client.add_provider(Provider.OPENAI, api_key="sk-key")
client.add_provider(Provider.GOOGLE, api_key="google-key")

print(f"Before removal: {client.get_registered_providers()}")

# Remove a provider
removed = client.remove_provider(Provider.GOOGLE)
print(f"Removed: {removed}")
print(f"After removal: {client.get_registered_providers()}")
```

#### Common Use Cases

**Self-hosted Ollama:**
```python
import orac
from orac.config import Provider

client = orac.Client()
client.add_provider(
    Provider.CUSTOM,
    api_key="ollama",  # Ollama doesn't require a real API key
    base_url="http://localhost:11434/v1/",
    model_name="llama3.1:8b"
)
client.set_default_provider(Provider.CUSTOM)
```

**LM Studio:**
```python
import orac
from orac.config import Provider

client = orac.Client()
client.add_provider(
    Provider.CUSTOM,
    api_key="lm-studio",
    base_url="http://localhost:1234/v1/",
    model_name="local-model"
)
client.set_default_provider(Provider.CUSTOM)
```

**vLLM Server:**
```python
import orac
from orac.config import Provider

client = orac.Client()
client.add_provider(
    Provider.CUSTOM,
    api_key="vllm-server-key",
    base_url="http://your-vllm-server:8000/v1/",
    model_name="meta-llama/Llama-3.1-8B-Instruct"
)
client.set_default_provider(Provider.CUSTOM)
```

**Corporate Proxy:**
```python
import orac
from orac.config import Provider

client = orac.Client()
client.add_provider(
    Provider.OPENAI,
    api_key_env="CORP_OPENAI_KEY",
    base_url="https://llm-proxy.company.internal/openai/v1/"
)
client.set_default_provider(Provider.OPENAI)
```

**Multiple Accounts:**
```python
import orac
from orac.config import Provider

client = orac.Client()

# Personal account
client.add_provider(
    Provider.OPENAI,
    api_key="sk-personal-key",
    base_url="https://api.openai.com/v1/"
)

# Work account - would need a way to differentiate,
# but you could use different provider types
client.add_provider(
    Provider.CUSTOM,
    api_key="sk-work-key",
    base_url="https://api.openai.com/v1/",
    model_name="gpt-4"
)
```

#### Provider Status and Debugging

Get comprehensive information about registered providers:

```python
import orac
from orac.config import Provider

client = orac.Client()
client.add_provider(Provider.OPENAI, api_key="sk-key")

# Get client status including all providers
status = client.get_client_status()
print(f"Client initialized: {status['initialized']}")
print(f"Registry status: {status['registry_status']}")

# Get specific provider information
registry = client.get_provider_registry()
info = registry.get_provider_info(Provider.OPENAI)
print(f"OpenAI config: {info}")
```

### Prompt Execution

The `orac.Prompt` class is the primary interface for executing single LLM interactions defined in YAML files.

#### `orac.Prompt(prompt_name, ...)`

Loads a prompt specification from a YAML file, resolves configuration, and prepares for execution.

-   Loads the YAML file corresponding to `prompt_name` (e.g., `capital.yaml`).
-   Merges configuration from base settings, YAML file, and runtime arguments.
-   Sets up conversation management if enabled.

```python
import orac
from orac import Prompt
from pathlib import Path
import tempfile

# Create a temporary prompt file for demonstration
temp_dir = Path(tempfile.mkdtemp())
prompts_dir = temp_dir / "prompts"
prompts_dir.mkdir()

(prompts_dir / "capital.yaml").write_text("""
prompt: "What is the capital of ${country}?"
parameters:
  - name: country
    type: string
    default: France
""")

# Initialize Prompt instance
capital_prompt = Prompt("capital", prompts_dir=str(prompts_dir))

print(f"Prompt name: {capital_prompt.prompt_name}")
print(f"Prompt template: {capital_prompt.prompt_template_str}")
```

#### `Prompt.completion(**kwargs_params)`

Executes the prompt, resolves template variables using `kwargs_params`, and returns the raw string response from the LLM.

-   Resolves input parameters, applying type conversion and defaults.
-   Formats the prompt and system prompt templates.
-   Handles file attachments (local and remote).
-   Calls the underlying `Client.chat()` method.

```python
import orac
from orac import Prompt
from orac.config import Provider
import tempfile
from pathlib import Path

# Assuming client is initialized globally
# Create a temporary prompt file for demonstration
temp_dir = Path(tempfile.mkdtemp())
prompts_dir = temp_dir / "prompts"
prompts_dir.mkdir()

(prompts_dir / "capital.yaml").write_text("""
prompt: "What is the capital of ${country}?"
parameters:
  - name: country
    type: string
    default: France
""")

from unittest.mock import patch

# Mock the API call for demonstration purposes
with patch('orac.client.Client.chat', return_value="Tokyo"):
    capital_prompt = Prompt("capital", prompts_dir=str(prompts_dir))
    
    # Execute the prompt with a specific country
    result = capital_prompt.completion(country="Japan")

    print(f"Result: {result}")
```

#### `Prompt.completion_as_json(**kwargs_params)`

Executes the prompt and attempts to parse the response as JSON, returning a Python dictionary.

-   Calls `Prompt.completion()`.
-   Raises `json.JSONDecodeError` if the response is not valid JSON.

```python
import orac
from orac import Prompt
import json
import tempfile
from pathlib import Path

# Create a temporary JSON-returning prompt
temp_dir = Path(tempfile.mkdtemp())
prompts_dir = temp_dir / "prompts"
prompts_dir.mkdir()

(prompts_dir / "recipe.yaml").write_text("""
prompt: "Give me a recipe for ${dish} in JSON format."
parameters:
  - name: dish
    type: string
response_mime_type: application/json
""")

mock_json_response = '{"title": "Cookies", "ingredients": ["flour", "sugar"]}'

from unittest.mock import patch

# Mock the API call to return JSON
with patch('orac.client.Client.chat', return_value=mock_json_response):
    recipe_prompt = Prompt("recipe", prompts_dir=str(prompts_dir))
    
    # Execute and parse as JSON
    result = recipe_prompt.completion_as_json(dish="cookies")

    print(f"Result type: {type(result)}")
    print(f"Title: {result['title']}")
```

#### `Prompt.__call__(**kwargs_params)`

The callable interface for `Prompt`, which automatically detects and parses JSON responses if possible.

-   If the response is valid JSON, returns a dictionary.
-   Otherwise, returns the raw string response.
-   If `force_json=True` is passed, raises a `ValueError` if the response is not JSON.

```python
import orac
from orac import Prompt
import tempfile
from pathlib import Path

# Create a temporary JSON-returning prompt
temp_dir = Path(tempfile.mkdtemp())
prompts_dir = temp_dir / "prompts"
prompts_dir.mkdir()

(prompts_dir / "recipe.yaml").write_text("""
prompt: "Give me a recipe for ${dish} in JSON format."
parameters:
  - name: dish
    type: string
response_mime_type: application/json
""")

mock_json_response = '{"title": "Tacos", "steps": 3}'

from unittest.mock import patch

# Mock the API call to return JSON
with patch('orac.client.Client.chat', return_value=mock_json_response):
    recipe_prompt = Prompt("recipe", prompts_dir=str(prompts_dir))
    
    # Use callable interface
    result = recipe_prompt(dish="tacos")

    print(f"Result type: {type(result)}")
    print(f"Steps: {result['steps']}")
```

### File Attachments

The `Prompt` class supports attaching files for multimodal LLM interactions. Files can be local paths, glob patterns, or remote URLs.

#### Attaching Files at Initialization

Pass files when creating the `Prompt` instance:

```python
import orac
from orac import Prompt

# Attach local files
prompt = Prompt("analyze", files=["report.pdf", "data.csv"])

# Attach remote files via URL
prompt = Prompt("analyze", file_urls=["https://example.com/image.jpg"])

# Mix local and remote
prompt = Prompt("analyze",
    files=["local_doc.pdf"],
    file_urls=["https://example.com/remote.pdf"]
)
```

#### Attaching Files at Completion Time

You can also attach files when calling `completion()`:

```python
from orac import Prompt

prompt = Prompt("analyze")

# Attach remote files at runtime
result = prompt.completion(file_urls=["https://example.com/image.jpg"])
```

#### YAML Configuration for Files

Prompts can specify default files and file requirements in their YAML configuration:

```yaml
# prompts/document_analyzer.yaml
prompt: "Analyze the attached documents and provide a summary."
model_name: gemini-2.5-flash

# Default files to attach (supports glob patterns)
files:
  - data/*.pdf
  - images/*.png

# Default remote files
file_urls:
  - https://example.com/reference.pdf

# Require at least one file to be attached (fails if no files provided)
require_file: true
```

#### File Resolution

Files are resolved in this order:
1. **Runtime files**: Passed via `files=` parameter or CLI `--file` flag
2. **Runtime URLs**: Passed via `file_urls=` parameter or CLI `--file-url` flag
3. **YAML files**: From `files:` field in prompt YAML (glob patterns expanded)
4. **YAML URLs**: From `file_urls:` field in prompt YAML

Remote files are automatically downloaded and cached.

#### Supported File Types

Supported file types depend on the LLM provider:
- **Images**: PNG, JPG, GIF, WebP (most providers)
- **Documents**: PDF (Google Gemini, some others)
- **Text**: Plain text, code files (most providers)

### Generation Configuration

The `generation_config` field in prompt YAML files allows you to control model generation parameters like temperature, max tokens, and other provider-specific settings.

#### Setting Generation Parameters in YAML

```yaml
# prompts/creative_writer.yaml
prompt: "Write a story about ${topic}"
provider: openrouter
model_name: openai/gpt-4o

generation_config:
  max_tokens: 16000      # Maximum output tokens
  temperature: 0.9       # Higher = more creative
  top_p: 0.95           # Nucleus sampling
  frequency_penalty: 0.5 # Reduce repetition
```

#### Common Generation Parameters

| Parameter | Description | Typical Range |
|-----------|-------------|---------------|
| `max_tokens` | Maximum number of tokens in the response | 100 - 128000 |
| `temperature` | Controls randomness (higher = more random) | 0.0 - 2.0 |
| `top_p` | Nucleus sampling threshold | 0.0 - 1.0 |
| `top_k` | Top-k sampling (if supported) | 1 - 100 |
| `frequency_penalty` | Penalize repeated tokens | -2.0 - 2.0 |
| `presence_penalty` | Penalize tokens based on presence | -2.0 - 2.0 |
| `stop` | Stop sequences (list of strings) | - |

#### Example: Long-form Content Generation

For prompts that generate long outputs (e.g., albums, documents), increase `max_tokens`:

```yaml
# prompts/album_generator.yaml
prompt: "Design a ${track_count}-track album concept for: ${description}"
provider: openrouter
model_name: openai/gpt-4o
response_mime_type: application/json

generation_config:
  max_tokens: 16000  # Ensure enough space for full response

parameters:
  - name: description
    type: string
  - name: track_count
    type: integer
    default: 5
```

#### Overriding at Runtime

You can override generation config when calling the prompt programmatically:

```python
from orac import Prompt

prompt = Prompt("writer", generation_config={"temperature": 0.2})
result = prompt(topic="science fiction")
```

### Usage & Cost Tracking

Orac can optionally report token usage and estimated cost for API calls. This is available at every level of the Python API: `Client`, `Prompt`, `Flow`, `Agent`, and `Team`.

Usage tracking is **opt-in** — pass `include_usage=True` to any completion method. When enabled, the method returns a `CompletionResult` object instead of a plain string.

#### `CompletionResult` and `Usage`

```python
from orac import CompletionResult, Usage

# CompletionResult fields:
#   .text   — the LLM response (str, or dict for JSON methods)
#   .usage  — Usage object or None

# Usage fields:
#   .prompt_tokens      — input tokens (includes cached)
#   .cached_tokens      — input tokens served from prompt cache (billed at cache rate)
#   .completion_tokens  — output tokens
#   .total_tokens       — total tokens
#   .model              — model name used
#   .cost               — estimated cost in USD (None if model not in pricing table)
```

Cached prompt tokens are extracted automatically from the provider response
(OpenAI's `prompt_tokens_details.cached_tokens`, Anthropic's
`cache_read_input_tokens`, or the generic `cached_tokens` field used by some
shims) and billed at the model's cache-hit rate when one is listed.

#### Tracking Usage with Prompts

```python
import orac
from orac import Prompt

# Without include_usage (default) — returns str as usual
result = prompt.completion(country="Japan")
print(result)  # "Tokyo"

# With include_usage — returns CompletionResult
result = prompt.completion(country="Japan", include_usage=True)
print(result.text)                 # "Tokyo"
print(result.usage.prompt_tokens)  # 12
print(result.usage.cached_tokens)  # 0  (cache hits, when supported)
print(result.usage.completion_tokens)  # 1
print(result.usage.total_tokens)   # 13
print(result.usage.model)          # "gemini-2.5-flash"
print(result.usage.cost)           # 0.000002

# Also works with __call__ and completion_as_json
result = prompt(dish="tacos", include_usage=True)
print(result.text)   # {"title": "Tacos", ...} (dict if JSON detected)
print(result.usage.cost)

result = prompt.completion_as_json(dish="pizza", include_usage=True)
print(result.text)   # parsed dict
print(result.usage.cost)
```

#### Tracking Usage with Client

```python
import orac
from orac.config import Provider

client = orac.get_client()

result = client.completion("What is 2+2?", include_usage=True)
print(result.text)        # "4"
print(result.usage.cost)  # 0.000001

result = client.chat(
    message_history=[{"role": "user", "text": "Hello"}],
    include_usage=True
)
print(result.usage.total_tokens)
```

#### Tracking Usage with Flows

Flows accumulate usage across all steps. Pass `include_usage=True` to `execute()` and the returned output dict will include a `_usage` key with aggregate totals:

```python
from orac import Flow
from orac.flow import load_flow

flow_spec = load_flow("flows/research_assistant.yaml")
engine = Flow(flow_spec, prompts_dir="prompts")

results = engine.execute({"topic": "AI ethics"}, include_usage=True)

# Normal outputs
print(results["summary"])

# Aggregate usage across all steps
print(results["_usage"]["total_tokens"])  # 1523
print(results["_usage"]["cost"])          # 0.001420
```

You can also access `engine.total_usage` directly after execution for the `Usage` object.

#### Tracking Usage with Agents

Agents accumulate usage across all LLM iterations in their ReAct loop. Costs from
**delegated sub-agents and agent-as-tool calls are folded into the parent's
running total automatically**, so a single `total_usage` represents end-to-end
spend for the whole run:

```python
from orac import Agent

result = agent.run(include_usage=True, topic="quantum computing")
print(result.text)                 # final answer
print(result.usage.total_tokens)   # total across all iterations + sub-agents
print(result.usage.cost)           # total cost
```

The `agent.total_usage` attribute is also available after `run()` completes.

#### Tracking Usage with Teams

`Team.run()` also accepts `include_usage=True`. The leader agent's running
total includes every delegation through `tool:delegate` and direct
`agent:<name>` invocations, so team-level cost rolls up the entire crew:

```python
from orac.team import Team, load_team_spec

team = Team(load_team_spec("teams/research.yaml"), registry)
result = team.run(include_usage=True, topic="protein folding")
print(result.text)
print(result.usage.cost)            # sum of leader + every delegated agent
print(team.total_usage.total_tokens)  # also accessible after run()
```

#### Built-in Model Pricing

Orac ships a built-in pricing table (`orac.MODEL_PRICING`) for the headline
paid-tier models across every supported provider — OpenAI, Anthropic, Google,
xAI, DeepSeek, and Z.AI (GLM). Costs are calculated automatically when the
model is recognized. The snapshot covers cache-hit rates and active vendor
discounts and is current as of `2026-05-06`.

Pricing entries are `Pricing` dataclasses with `input`, `output`, and an
optional `cached_input` rate. Each rate is a `TokenRate` that supports
context-tier pricing (e.g. Gemini 2.5 Pro's `>200k` long-context surcharge,
GPT-5.4's short/long context tiers).

```python
import orac
from orac.openai_client import Pricing, TokenRate, _flat, _tiered

# Inspect built-in pricing
for name, pricing in orac.MODEL_PRICING.items():
    print(f"{name}: ${pricing.input.rate*1e6:.3f}/M input, "
          f"${pricing.output.rate*1e6:.3f}/M output")

# Add a custom flat-rate model
orac.MODEL_PRICING["my-custom-model"] = Pricing(
    input=_flat(1.0),         # $1.00 per million input tokens
    output=_flat(2.0),        # $2.00 per million output tokens
    cached_input=_flat(0.1),  # $0.10 per million cached prompt tokens
)

# Or a tiered model with a 200k long-context cutoff
orac.MODEL_PRICING["my-tiered-model"] = Pricing(
    input=_tiered(2.0, 4.0),
    output=_tiered(12.0, 18.0),
    cached_input=_tiered(0.2, 0.4),
)
```

**Name matching:** lookups are case-insensitive, strip OpenRouter-style vendor
prefixes (`anthropic/claude-opus-4-7` → `claude-opus-4-7`) and route suffixes
(`:beta`, `:thinking`, `:free`), then fall back to longest-prefix matching for
versioned aliases (`gpt-5.4-2026-01-01` → `gpt-5.4`). If a model is not in the
pricing table, `usage.cost` will be `None` but token counts are still
reported.

#### Accumulating Usage Across Multiple Calls

The `Usage` class supports addition for tracking cumulative costs:

```python
from orac import Usage

total = Usage()
for country in ["France", "Japan", "Brazil"]:
    result = prompt.completion(country=country, include_usage=True)
    total = total + result.usage
    print(f"{country}: {result.usage.total_tokens} tokens, ${result.usage.cost:.6f}")

print(f"Total: {total.total_tokens} tokens, ${total.cost:.6f}")
```

### Conversation Management

The `Prompt` class integrates with `ConversationDB` to manage multi-turn interactions.

#### `Prompt.get_conversation_history()`

Retrieves the list of messages stored for the current conversation ID.

-   Requires `use_conversation` to be enabled for the `Prompt` instance.
-   Returns a list of dictionaries containing message history.

```python
import orac
from orac import Prompt
import tempfile
from pathlib import Path

# Create a temporary chat prompt
temp_dir = Path(tempfile.mkdtemp())
prompts_dir = temp_dir / "prompts"
prompts_dir.mkdir()

(prompts_dir / "chat.yaml").write_text("""
prompt: "${message}"
parameters:
  - name: message
    type: string
conversation: true
""")

from unittest.mock import patch

# Mock the API call to simulate a conversation
with patch('orac.client.Client.chat', side_effect=["Hello Alice", "Your name is Alice"]):
    # Initialize in conversation mode
    chat_prompt = Prompt("chat", prompts_dir=str(prompts_dir), use_conversation=True)
    
    # First interaction
    response1 = chat_prompt(message="Hi, my name is Alice")
    print(f"Response 1: {response1}")
    
    # Second interaction - context is preserved
    response2 = chat_prompt(message="What's my name?")
    print(f"Response 2: {response2}")
    
    # Get the conversation history
    history = chat_prompt.get_conversation_history()
    print(f"History length: {len(history)}")
```

### Custom API Endpoints and Authentication

Orac supports specifying custom API endpoint URLs and API keys via the `base_url` and `api_key` fields in YAML configuration files. This allows you to use self-hosted models, proxy servers, or alternative API providers that are OpenAI-compatible.

#### Using `base_url` and `api_key` in Prompt YAML

You can specify a custom base URL and API key directly in your prompt YAML file:

```python
import orac
from orac import Prompt
from pathlib import Path
import tempfile

# Create a temporary prompt file with custom base_url and api_key
temp_dir = Path(tempfile.mkdtemp())
prompts_dir = temp_dir / "prompts"
prompts_dir.mkdir()

(prompts_dir / "custom_endpoint.yaml").write_text("""
prompt: "What is the capital of ${country}?"
provider: openai
base_url: https://my-custom-api.example.com/v1/
api_key: ${CUSTOM_API_KEY}  # Can use env vars or literal string
model_name: gpt-4o-mini
parameters:
  - name: country
    type: string
    default: France
""")

# When you use this prompt, it will automatically use the custom configuration
custom_prompt = Prompt("custom_endpoint", prompts_dir=str(prompts_dir))

# The base_url and api_key are accessible as attributes
print(f"Using base URL: {custom_prompt.base_url}")
print(f"Using API key: {custom_prompt.api_key[:10]}..." if custom_prompt.api_key else "No API key")
```

#### Using `base_url` and `api_key` in Agent YAML

Agents can also specify custom base URLs and API keys:

```yaml
# agents/custom_agent.yaml
name: custom_agent
description: Agent using a custom API endpoint
provider: openai
base_url: https://my-custom-api.example.com/v1/
api_key: ${CUSTOM_API_KEY}  # Can use env vars or literal string
model_name: gpt-4o-mini
system_prompt: |
  You are a helpful agent using a custom API endpoint.
tools:
  - "tool:finish"
inputs:
  - name: query
    type: string
    required: true
```

#### Configuration Precedence

Both `base_url` and `api_key` are resolved in the following order (highest to lowest priority):
1. **CLI flags/Programmatic parameters**: `--base-url`, `--api-key` (if provided)
2. **YAML file**: `base_url` and `api_key` fields in prompt/agent YAML
3. **Provider defaults/Environment**: Standard endpoint and environment variable-based API keys

This means you can override YAML configuration at runtime using CLI flags or when calling methods programmatically.

#### Supported Use Cases

- **Self-hosted models**: Point to your own OpenAI-compatible API with custom credentials
- **Proxy servers**: Route requests through a proxy or gateway
- **Alternative providers**: Use services with OpenAI-compatible APIs
- **Development/testing**: Point to local or staging endpoints with test API keys
- **Multiple accounts**: Use different API keys for different prompts/agents
- **Environment-specific keys**: Use `${VAR}` syntax to reference environment variables

Example with various configurations:

```yaml
# Use OpenAI's API with custom base URL and API key from environment
provider: openai
base_url: https://api.openai.com/v1/
api_key: ${OPENAI_API_KEY}

# Use a custom self-hosted endpoint with literal API key
provider: custom
base_url: https://my-llm-server.local:8080/v1/
api_key: my-custom-api-key-123

# Use a proxy or gateway with specific credentials
provider: openai
base_url: https://api-proxy.company.com/openai/v1/
api_key: ${PROXY_API_KEY}

# Development/testing with local endpoint
provider: custom
base_url: http://localhost:8000/v1/
api_key: test-key
```

---

### Autonomous Agents: Events, Compaction, Pinning, and Multi-Turn Dialogue

`Agent` runs a ReAct loop driven by an `AgentSpec` loaded from YAML. It supports structured event callbacks, automatic history compaction, observation pinning, multi-turn follow-ups via `continue_with()`, and invoking other agents as tools (`agent:<name>`).

#### Running an Agent with Structured Events

Pass an `event_callback` to receive `AgentEvent` objects (`iteration_start`, `model_action`, `tool_start`, `tool_finish`, `invalid_action`, `finish`, `max_iterations`):

```python
import orac
from orac.agent import Agent, AgentEvent, load_agent_spec
from orac.config import Provider
from orac.registry import ToolRegistry

client = orac.init(default_provider=Provider.GOOGLE)
registry = ToolRegistry()
spec = load_agent_spec("research_agent")

def on_event(event: AgentEvent) -> None:
    print(f"[{event.type}] iter={event.iteration} {event.payload}")

agent = Agent(
    agent_spec=spec,
    tool_registry=registry,
    provider_registry=client.get_provider_registry(),
    provider=Provider.GOOGLE,
    event_callback=on_event,
)

answer = agent.run(topic="quantum computing")

# Continue the same agent dialogue with a follow-up user turn
follow_up = agent.continue_with("Focus specifically on error correction.")
```

#### History Compaction and Message Pinning

Before each iteration, `Agent` calls `maybe_compact()` from `orac.compaction`. Compaction triggers when either:
- `len(message_history) > compact_after_messages` (default `12`), or
- idle time since the last message exceeds `compact_time_gap_seconds` (default `300`) and there are more than `compact_keep_recent + 1` messages.

Older unpinned messages are summarized into a `[CONVERSATION SUMMARY]` message while preserving the most recent `compact_keep_recent` messages (default `4`). If an agent action JSON includes `"pin": true`, the resulting observation is marked pinned and preserved verbatim across compactions.

Configure compaction and reasoning options in agent YAML:

```yaml
name: deep_researcher
description: Long-running research agent
model_name: gemini-2.5-pro
thinking: true
reasoning_effort: high
max_iterations: 20
compact_after_messages: 12
compact_keep_recent: 4
summarization_model: gemini-2.5-flash-lite
compact_time_gap_seconds: 300
tools:
  - "tool:web_research"
  - "agent:fact_checker"
  - "tool:finish"
```

---

### CLI Reference

Orac uses a `orac <resource> <action> [args] [flags]` command structure.

#### Global Flags
- `--verbose`, `-v`: Enable verbose console logging
- `--quiet`, `-q`: Suppress progress output
- `--provider <provider>`: Override LLM provider (`openai`, `google`, `anthropic`, `azure`, `openrouter`, `z.ai`, `deepseek`, `cli`, `custom`)
- `--api-key <key>`: Override API key
- `--model-name <model>`: Override model name
- `--output <file>`, `-o`: Write output to file

#### Core Commands
```bash
# Prompts
orac prompt run <name> [--<param> <value> ...] [--file <path>] [--file-url <url>] \
    [--json-output] [--response-schema <file>] [--base-url <url>] \
    [--generation-config '<json>'] [--conversation-id <id>] [--reset-conversation] [--no-save]
orac prompt list | show <name> | validate <name>

# Flows
orac flow run <name> [--<input> <value> ...] [--dry-run] [--json-output]
orac flow list | show <name> | graph <name> | test <name>

# Skills
orac skill run <name> [--<input> <value> ...] [--json-output]
orac skill list | show <name> | validate <name>

# Agents & Teams
orac agent run <name> [--<input> <value> ...]
orac agent list | show <name>
orac team run <name> [--<input> <value> ...]
orac team list | show <name>

# Chat
orac chat send "<message>" [--conversation-id <id>] [--reset-conversation] [--no-save] [--base-url <url>] [--generation-config '<json>']
orac chat interactive [--conversation-id <id>] [--prompt-name <name>]
orac chat list | show <conversation_id> | delete <conversation_id>

# AI Resource Creation
orac create <prompt|flow|agent|skill> "<description>" [--name <name>] [--project] [--dry-run]

# HTTP API & Web UI Server
orac server [--host 0.0.0.0] [--port 8000] [--reload]

# Configuration & Authentication
orac config init [--project]
orac config show [--resolved]
orac config set <provider|model|api_key_env|base_url> <value> [--project]
orac auth init [--default-provider <provider>] [--non-interactive]
orac auth login <provider> [--allow-env | --api-key <key> | --api-key-env <var>] [--base-url <url>] [--model-name <model>]
orac auth status
orac auth consent show | grant <provider> | revoke <provider>

# Discovery
orac list
orac search <keyword>
```

#### Shortcuts
- `orac run <prompt>` / `orac r <prompt>` → `orac prompt run <prompt>`
- `orac flow <name>` / `orac f <name>` → `orac flow run <name>`
- `orac ask "<msg>"` / `orac c "<msg>"` → `orac chat send "<msg>"`
- `orac interactive` / `orac i` → `orac chat interactive`

---

### Environment Variables and Layered Configuration

Configuration resolves in this precedence order (highest to lowest):
1. Runtime arguments (CLI flags or Python kwargs)
2. Resource YAML (`prompt.yaml`, `agent.yaml`, `flow.yaml`)
3. Project config (`./.orac/config.yaml`)
4. User config (`~/.config/orac/config.yaml`)
5. Provider / package defaults

Resource directories are searched in order: `./.orac/<type>/` → `~/.config/orac/<type>/` → package `orac/<type>/`.

| Variable | Description | Default |
|---|---|---|
| `OPENROUTER_API_KEY`, `OPENAI_API_KEY`, `GOOGLE_API_KEY`, `ANTHROPIC_API_KEY`, `AZURE_OPENAI_KEY`, `ZAI_API_KEY`, `DEEPSEEK_API_KEY`, `CLI_API_KEY` | Provider API keys | — |
| `AZURE_OPENAI_BASE` | Azure OpenAI endpoint URL | `""` |
| `ORAC_DEFAULT_MODEL_NAME` | Fallback model name | `gemini-3-flash-preview` |
| `ORAC_DEFAULT_PROMPTS_DIR` | Package-level prompts directory | `orac/prompts` |
| `ORAC_DEFAULT_FLOWS_DIR` | Package-level flows directory | `orac/flows` |
| `ORAC_DEFAULT_SKILLS_DIR` | Package-level skills directory | `orac/skills` |
| `ORAC_DEFAULT_AGENTS_DIR` | Package-level agents directory | `orac/agents` |
| `ORAC_DEFAULT_TEAMS_DIR` | Package-level teams directory | `orac/teams` |
| `ORAC_DEFAULT_CONFIG_FILE` | Base YAML config file | `orac/config.yaml` |
| `ORAC_LOG_FILE` | Log output path | `<project_root>/llm.log` |
| `ORAC_DOWNLOAD_DIR` | Cache directory for remote file URLs | System temp dir (`orac_dl_*`) |
| `ORAC_CONVERSATION_DB` | SQLite conversation database path | `~/.orac/conversations.db` |
| `ORAC_DEFAULT_CONVERSATION_MODE` | Enable conversation mode by default (`true`/`1`/`yes`) | `false` |
| `ORAC_MAX_CONVERSATION_HISTORY` | Max messages kept in conversation history | `20` |
| `ORAC_DISABLE_DOTENV` | Set to any non-empty value to skip auto-loading `.env` in CLI | unset |
