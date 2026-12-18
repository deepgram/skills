# Deepgram Agent API

Voice Agent — build conversational voice agents.

## Documentation

- [Voice Agent Docs](https://developers.deepgram.com/docs/voice-agent)
- [API Reference](https://developers.deepgram.com/reference/deepgram-api-overview)

## Authentication

All API requests require authentication. Two methods are supported:

### ApiKeyAuth

Use `Authorization: Token <API_KEY>`
Example: `Authorization: Token 12345abcdef`


### JwtAuth

Use `Authorization: Bearer <JWT>`
Example: `Authorization: Bearer eyJhbGciOiJ...`



## REST API

### GET `/v1/agent/settings/think/models`

List Agent Think Models

Retrieves the available think models that can be used for AI agent processing

#### Responses

**200**: List of available think models
**400**: Invalid Request

### GET `/v1/projects/{project_id}/agents`

List Agent Configurations

Returns all agent configurations for the specified project. Configurations are returned in their uninterpolated form—template variable placeholders appear as-is rather than with their substituted values.

#### Responses

**200**: A list of agent configurations
**400**: Invalid Request

### POST `/v1/projects/{project_id}/agents`

Create an Agent Configuration

Creates a new reusable agent configuration. The `config` field must be a valid JSON string representing the `agent` block of a Settings message. The returned `agent_id` can be passed in place of the full `agent` object in future Settings messages.

#### Request Body

**application/json**

- `config` string **(required)** — A valid JSON string representing the agent block of a Settings message
- `metadata` object — A map of arbitrary key-value pairs for labeling or organizing the agent configuration
- `api_version` integer (default: `1`) — API version. Defaults to 1

#### Responses

**200**: Agent configuration created successfully
**400**: Invalid Request

### GET `/v1/projects/{project_id}/agents/{agent_id}`

Get an Agent Configuration

Returns the specified agent configuration in its uninterpolated form

#### Responses

**200**: An agent configuration
**400**: Invalid Request

### PUT `/v1/projects/{project_id}/agents/{agent_id}`

Update Agent Metadata

Updates the metadata associated with an agent configuration. The config itself is immutable—to change the configuration, delete the existing agent and create a new one.

#### Request Body

**application/json**

- `metadata` object **(required)** — A map of string key-value pairs to associate with this agent configuration

#### Responses

**200**: Agent configuration updated
**400**: Invalid Request

### DELETE `/v1/projects/{project_id}/agents/{agent_id}`

Delete an Agent Configuration

Deletes the specified agent configuration. Deleting an agent configuration can cause a production outage if your service references this agent UUID. Migrate all active sessions to a new configuration before deleting.

#### Responses

**200**: Agent configuration deleted
**400**: Invalid Request

### GET `/v1/projects/{project_id}/agent-variables`

List Agent Variables

Returns all template variables for the specified project

#### Responses

**200**: A list of agent variables
**400**: Invalid Request

### POST `/v1/projects/{project_id}/agent-variables`

Create an Agent Variable

Creates a new template variable. Variables follow the `DG_<VARIABLE_NAME>` naming format and can substitute any JSON value in an agent configuration.

#### Request Body

**application/json**

- `key` string **(required)** — The variable name, following the DG_<VARIABLE_NAME> format
- `value` any **(required)** — The value to substitute. Can be any valid JSON type (string, number, boolean, object, or array)
- `api_version` integer (default: `1`) — API version. Defaults to 1

#### Responses

**200**: Agent variable created successfully
**400**: Invalid Request

### GET `/v1/projects/{project_id}/agent-variables/{variable_id}`

Get an Agent Variable

Returns the specified template variable

#### Responses

**200**: An agent variable
**400**: Invalid Request

### PATCH `/v1/projects/{project_id}/agent-variables/{variable_id}`

Update an Agent Variable

Updates the value of an existing template variable

#### Request Body

**application/json**

- `value` any **(required)** — The new value to substitute

#### Responses

**200**: Agent variable updated
**400**: Invalid Request

### DELETE `/v1/projects/{project_id}/agent-variables/{variable_id}`

Delete an Agent Variable

Deletes the specified template variable

#### Responses

**200**: Agent variable deleted
**400**: Invalid Request

## WebSocket API

### WebSocket `/v1/agent/converse`
> Server: `wss://agent.deepgram.com`

Build a conversational voice agent using Deepgram's Voice Agent WebSocket

#### Client → Server Messages

**AgentV1Settings** — Configure the voice agent and sets the input and output audio formats

  - `type` `Settings` **(required)**
  - `tags` string[] — Tags to associate with the request
  - `experimental` boolean (default: `false`) — To enable experimental features
  - `flags` { history: boolean }
  - `mip_opt_out` boolean (default: `false`) — To opt out of Deepgram Model Improvement Program
  - `audio` { input: { encoding: `linear16` | `linear32` | `alaw` | `mulaw`, sample_rate: integer }, output: { encoding: `linear16` | `mulaw` | `alaw` | `mp3` | `opus` | `flac` | `aac`, sample_rate: integer, bitrate: integer, container: `none` | `wav` | `ogg` } } **(required)**
  - `agent` { language: string, context: { messages: object | object[] }, listen: { provider: object | object }, think: { provider: object | object | object | object | object | object | object, endpoint: object, functions: object[], prompt: string, context_length: `max` | number } | { provider: object | object | object | object | object | object | object, endpoint: object, functions: object[], prompt: string, context_length: `max` | number }[], think_live: { provider: object }, speak: { provider: object | object | object | object | object, endpoint: object } | { provider: object | object | object | object | object, endpoint: object }[], greeting: string } | string **(required)**

**AgentV1UpdateListen** — Send a message to update the Listen configuration on the fly during a conversation. The payload uses the same shape as agent.listen in the Settings message — model, language, and the other tunable fields live under listen.provider.

  - `type` `UpdateListen` **(required)** — Message type identifier for updating the listen configuration
  - `listen` { provider: { type: `deepgram`, version: `v1`, model: string, language: string, keyterms: string[], smart_format: boolean } | { type: `deepgram`, version: `v2`, model: string, language_hints: string[], eot_threshold: number, eager_eot_threshold: number, eot_timeout_ms: integer, keyterms: string[] } } **(required)** — Listen configuration to update. Contains a provider object with the same schema as Settings. The model and language can be changed mid-session. Keyterms can only be updated mid-session for Flux models.

**AgentV1UpdateThink** — Send a message to change the Think model in the middle of a conversation

  - `type` `UpdateThink` **(required)** — Message type identifier for updating the think model
  - `think` { provider: { type: `open_ai`, version: `v1`, model: `gpt-5` | `gpt-5-mini` | `gpt-5-nano` | `gpt-4.1` | `gpt-4.1-mini` | `gpt-4.1-nano` | `gpt-4o` | `gpt-4o-mini`, temperature: number, reasoning_mode: `none` | `minimal` | `low` | `medium` | `high` } | { type: `aws_bedrock`, model: `anthropic/claude-3-5-sonnet-20240620-v1:0` | `anthropic/claude-3-5-haiku-20240307-v1:0`, temperature: number, credentials: object } | { type: `anthropic`, version: `v1`, model: `claude-3-5-haiku-latest` | `claude-sonnet-4-20250514`, temperature: number } | { type: `google`, version: `ai-studio-v1beta` | `gemini-enterprise-agent-v1` | `v1beta`, model: `gemini-2.0-flash` | `gemini-2.0-flash-lite` | `gemini-2.5-flash`, temperature: number } | { type: `groq`, version: `v1`, model: `openai/gpt-oss-20b`, temperature: number, reasoning_mode: `none` | `minimal` | `low` | `medium` | `high` } | { type: `nvidia`, version: `v1`, model: string, temperature: number, reasoning_mode: `none` | `minimal` | `low` | `medium` | `high` } | { type: `deepgram`, model: `think-fast` | `phonellm-mini-alpha-2-fp8`, version: `v1`, temperature: number, reasoning_mode: `none` | `minimal` | `low` | `medium` | `high`, voice_prompt_opt_out: boolean }, endpoint: { url: string, headers: object }, functions: { name: string, description: string, parameters: object, defer_until_eot: boolean, initial_agent_filler: boolean, agent_filler_max_count: integer, agent_filler_interval_ms: integer, endpoint: object }[], prompt: string, context_length: `max` | number } | { provider: { type: `open_ai`, version: `v1`, model: `gpt-5` | `gpt-5-mini` | `gpt-5-nano` | `gpt-4.1` | `gpt-4.1-mini` | `gpt-4.1-nano` | `gpt-4o` | `gpt-4o-mini`, temperature: number, reasoning_mode: `none` | `minimal` | `low` | `medium` | `high` } | { type: `aws_bedrock`, model: `anthropic/claude-3-5-sonnet-20240620-v1:0` | `anthropic/claude-3-5-haiku-20240307-v1:0`, temperature: number, credentials: object } | { type: `anthropic`, version: `v1`, model: `claude-3-5-haiku-latest` | `claude-sonnet-4-20250514`, temperature: number } | { type: `google`, version: `ai-studio-v1beta` | `gemini-enterprise-agent-v1` | `v1beta`, model: `gemini-2.0-flash` | `gemini-2.0-flash-lite` | `gemini-2.5-flash`, temperature: number } | { type: `groq`, version: `v1`, model: `openai/gpt-oss-20b`, temperature: number, reasoning_mode: `none` | `minimal` | `low` | `medium` | `high` } | { type: `nvidia`, version: `v1`, model: string, temperature: number, reasoning_mode: `none` | `minimal` | `low` | `medium` | `high` } | { type: `deepgram`, model: `think-fast` | `phonellm-mini-alpha-2-fp8`, version: `v1`, temperature: number, reasoning_mode: `none` | `minimal` | `low` | `medium` | `high`, voice_prompt_opt_out: boolean }, endpoint: { url: string, headers: object }, functions: { name: string, description: string, parameters: object, defer_until_eot: boolean, initial_agent_filler: boolean, agent_filler_max_count: integer, agent_filler_interval_ms: integer, endpoint: object }[], prompt: string, context_length: `max` | number }[] **(required)**

**AgentV1UpdateThinkLive** — Change the Think Live model configuration in the middle of a conversation. Replaces the entire `think_live.provider` block, so include every parameter you want in effect; omitted parameters revert to their defaults. Does not affect the reasoning LLM (use UpdateThink for that). The server confirms with ThinkLiveUpdated

  - `type` `UpdateThink_Live` **(required)** — Message type identifier for updating the Think Live model configuration
  - `think_live` { provider: { type: `deepgram`, version: `v1`, agent_backchannel_sensitivity: number, presence_check_max_count: integer, presence_check_interval_ms: integer, frustration_max_count: integer, restricted_terms: string[] } } **(required)** — Configures Deepgram's Think Live model. Think Live is off until this object is provided

**AgentV1UpdateSpeak** — Send a message to change the Speak model in the middle of a conversation

  - `type` `UpdateSpeak` **(required)** — Message type identifier for updating the speak model
  - `speak` { provider: { type: `deepgram`, version: string, model: `aura-asteria-en` | `aura-luna-en` | `aura-stella-en` | `aura-athena-en` | `aura-hera-en` | `aura-orion-en` | `aura-arcas-en` | `aura-perseus-en` | `aura-angus-en` | `aura-orpheus-en` | `aura-helios-en` | `aura-zeus-en` | `aura-2-amalthea-en` | `aura-2-andromeda-en` | `aura-2-apollo-en` | `aura-2-arcas-en` | `aura-2-aries-en` | `aura-2-asteria-en` | `aura-2-athena-en` | `aura-2-atlas-en` | `aura-2-aurora-en` | `aura-2-callista-en` | `aura-2-cora-en` | `aura-2-cordelia-en` | `aura-2-delia-en` | `aura-2-draco-en` | `aura-2-electra-en` | `aura-2-harmonia-en` | `aura-2-helena-en` | `aura-2-hera-en` | `aura-2-hermes-en` | `aura-2-hyperion-en` | `aura-2-iris-en` | `aura-2-janus-en` | `aura-2-juno-en` | `aura-2-jupiter-en` | `aura-2-luna-en` | `aura-2-mars-en` | `aura-2-minerva-en` | `aura-2-neptune-en` | `aura-2-odysseus-en` | `aura-2-ophelia-en` | `aura-2-orion-en` | `aura-2-orpheus-en` | `aura-2-pandora-en` | `aura-2-phoebe-en` | `aura-2-pluto-en` | `aura-2-saturn-en` | `aura-2-selene-en` | `aura-2-thalia-en` | `aura-2-theia-en` | `aura-2-vesta-en` | `aura-2-zeus-en` | `aura-2-sirio-es` | `aura-2-nestor-es` | `aura-2-carina-es` | `aura-2-celeste-es` | `aura-2-alvaro-es` | `aura-2-diana-es` | `aura-2-aquila-es` | `aura-2-selena-es` | `aura-2-estrella-es` | `aura-2-javier-es` | `flux-aisha-en` | `flux-alexis-en` | `flux-alicia-en` | `flux-alma-en` | `flux-ama-en` | `flux-aruzhan-en` | `flux-ayana-en` | `flux-bree-en` | `flux-brittany-en` | `flux-brooke-en` | `flux-bruce-en` | `flux-bukola-en` | `flux-ciara-en` | `flux-claire-en` | `flux-clark-en` | `flux-cliff-en` | `flux-cole-en` | `flux-colin-en` | `flux-conor-en` | `flux-dawit-en` | `flux-declan-en` | `flux-deepa-en` | `flux-deepak-en` | `flux-denise-en` | `flux-dennis-en` | `flux-devon-en` | `flux-diane-en` | `flux-donovan-en` | `flux-douglas-en` | `flux-drew-en` | `flux-drita-en` | `flux-elijah-en` | `flux-elise-en` | `flux-elmarie-en` | `flux-farah-en` | `flux-florence-en` | `flux-gemma-en` | `flux-gina-en` | `flux-giorgio-en` | `flux-gunel-en` | `flux-hal-en` | `flux-haley-en` | `flux-hannah-en` | `flux-hao-en` | `flux-harpreet-en` | `flux-harriet-en` | `flux-heather-en` | `flux-hendrik-en` | `flux-hoa-en` | `flux-holly-en` | `flux-ingrid-en` | `flux-jack-en` | `flux-jamila-en` | `flux-jess-en` | `flux-jiayi-en` | `flux-jordan-en` | `flux-kai-en` | `flux-kamran-en` | `flux-karim-en` | `flux-katya-en` | `flux-kelsey-en` | `flux-kit-en` | `flux-klara-en` | `flux-kofi-en` | `flux-krista-en` | `flux-leon-en` | `flux-levan-en` | `flux-lorena-en` | `flux-lucie-en` | `flux-luke-en` | `flux-madhura-en` | `flux-maeve-en` | `flux-malalai-en` | `flux-manzi-en` | `flux-marcelo-en` | `flux-marcus-en` | `flux-margaret-en` | `flux-maya-en` | `flux-mbali-en` | `flux-meena-en` | `flux-meghan-en` | `flux-mikel-en` | `flux-miles-en` | `flux-modou-en` | `flux-nandini-en` | `flux-nasreen-en` | `flux-naveen-en` | `flux-nora-en` | `flux-omar-en` | `flux-paige-en` | `flux-pascal-en` | `flux-priya-en` | `flux-raffaele-en` | `flux-rajesh-en` | `flux-ramon-en` | `flux-ranjit-en` | `flux-ray-en` | `flux-renee-en` | `flux-reza-en` | `flux-ricardo-en` | `flux-rina-en` | `flux-riya-en` | `flux-robbie-en` | `flux-robyn-en` | `flux-rohan-en` | `flux-ross-en` | `flux-roya-en` | `flux-rufus-en` | `flux-rukundo-en` | `flux-russ-en` | `flux-saima-en` | `flux-sandip-en` | `flux-sandy-en` | `flux-sasha-en` | `flux-sean-en` | `flux-selma-en` | `flux-sergei-en` | `flux-sharon-en` | `flux-sienna-en` | `flux-siya-en` | `flux-smriti-en` | `flux-sora-en` | `flux-steph-en` | `flux-steve-en` | `flux-tamara-en` | `flux-tanner-en` | `flux-tara-en` | `flux-tegan-en` | `flux-tekla-en` | `flux-thandi-en` | `flux-tiago-en` | `flux-tobi-en` | `flux-vanessa-en` | `flux-wade-en` | `flux-warren-en` | `flux-werner-en` | `flux-wes-en` | `flux-yared-en` | `flux-yue-en` | `flux-zeynep-en` | `flux-zoe-en` | `flux-zoran-en` | `flux-anouk-nl` | `flux-bram-nl` | `flux-fleur-nl` | `flux-irene-nl` | `flux-luuk-nl` | `flux-monique-nl` | `flux-ruben-nl` | `flux-sanne-nl` | `flux-yvonne-nl` | `flux-dirk-nl` | `flux-lotte-nl` | `flux-niels-nl` | `flux-veerle-nl` | `flux-arnaud-fr` | `flux-benoit-fr` | `flux-brigitte-fr` | `flux-camille-fr` | `flux-chloe-fr` | `flux-florian-fr` | `flux-julien-fr` | `flux-mathieu-fr` | `flux-pierre-fr` | `flux-thierry-fr` | `flux-veronique-fr` | `flux-yasmine-fr` | `flux-benjamin-de` | `flux-christian-de` | `flux-janine-de` | `flux-magdalena-de` | `flux-moritz-de` | `flux-nadine-de` | `flux-rolf-de` | `flux-sonja-de` | `flux-sven-de` | `flux-tobias-de` | `flux-verena-de` | `flux-leonie-de` | `flux-yannick-de` | `flux-ajay-hi` | `flux-anjali-hi` | `flux-arjun-hi` | `flux-divya-hi` | `flux-jyoti-hi` | `flux-nikhil-hi` | `flux-pallavi-hi` | `flux-prachi-hi` | `flux-rahul-hi` | `flux-rajesh-hi` | `flux-ritu-hi` | `flux-shreya-hi` | `flux-sunita-hi` | `flux-vikram-hi` | `flux-angela-it` | `flux-chiara-it` | `flux-federico-it` | `flux-giorgio-it` | `flux-matteo-it` | `flux-paola-it` | `flux-rocco-it` | `flux-sofia-it` | `flux-stefano-it` | `flux-vincenzo-it` | `flux-vito-it` | `flux-ayumi-ja` | `flux-hayato-ja` | `flux-nozomi-ja` | `flux-sayaka-ja` | `flux-bianca-pt` | `flux-bruno-pt` | `flux-claudia-pt` | `flux-leandro-pt` | `flux-marcia-pt` | `flux-mariana-pt` | `flux-marta-pt` | `flux-mateus-pt` | `flux-miguel-pt` | `flux-renato-pt` | `flux-roberto-pt` | `flux-rodrigo-pt` | `flux-artur-pt` | `flux-benedita-pt` | `flux-catarina-pt` | `flux-hugo-pt` | `flux-pedro-pt` | `flux-ricardo-pt` | `flux-andrei-ru` | `flux-kirill-ru` | `flux-maxim-ru` | `flux-mikhail-ru` | `flux-natalia-ru` | `flux-nikolai-ru` | `flux-olga-ru` | `flux-polina-ru` | `flux-vladimir-ru` | `flux-aina-es` | `flux-alfredo-es` | `flux-carmen-es` | `flux-cecilia-es` | `flux-duvan-es` | `flux-eduardo-es` | `flux-ernesto-es` | `flux-fernanda-es` | `flux-fiorella-es` | `flux-gustavo-es` | `flux-jaime-es` | `flux-martin-es` | `flux-mauricio-es` | `flux-patricia-es` | `flux-pilar-es` | `flux-rafael-es` | `flux-tomas-es` | `flux-valentina-es` | `flux-ysabel-es` | `flux-afsana-bn` | `flux-ishrat-bn` | `flux-mamun-bn` | `flux-sabbir-bn` | `flux-shuvo-bn` | `flux-sumaiya-bn` | `flux-desislava-bg` | `flux-gergana-bg` | `flux-jordi-ca` | `flux-judit-ca` | `flux-bo-zh` | `flux-haoran-zh` | `flux-jian-zh` | `flux-jie-zh` | `flux-lijuan-zh` | `flux-shufen-zh` | `flux-wenbo-zh` | `flux-wenjing-zh` | `flux-zhen-zh` | `flux-chiaying-zh` | `flux-kuanyu-zh` | `flux-yawen-zh` | `flux-yuting-zh` | `flux-manlok-zh` | `flux-dalibor-hr` | `flux-danijela-hr` | `flux-domagoj-hr` | `flux-jasna-hr` | `flux-josipa-hr` | `flux-mihaela-hr` | `flux-vedran-hr` | `flux-jakub-cs` | `flux-pernille-da` | `flux-rasmus-da` | `flux-rikke-da` | `flux-triin-et` | `flux-kirsi-fi` | `flux-teemu-fi` | `flux-kostas-el` | `flux-bhavna-gu` | `flux-hetal-gu` | `flux-jignesh-gu` | `flux-bence-hu` | `flux-eszter-hu` | `flux-kinga-hu` | `flux-tibor-hu` | `flux-dewi-id` | `flux-fajar-id` | `flux-fitri-id` | `flux-rizky-id` | `flux-teguh-id` | `flux-manjunath-kn` | `flux-eunji-ko` | `flux-hyunwoo-ko` | `flux-mikyung-ko` | `flux-minjun-ko` | `flux-soojin-ko` | `flux-sungmin-ko` | `flux-agnese-lv` | `flux-edgars-lv` | `flux-goda-lt` | `flux-neringa-lt` | `flux-haziq-ms` | `flux-izzah-ms` | `flux-pooja-mr` | `flux-pratik-mr` | `flux-sneha-mr` | `flux-erlend-no` | `flux-espen-no` | `flux-ida-no` | `flux-signe-no` | `flux-silje-no` | `flux-vegard-no` | `flux-bartosz-pl` | `flux-ewa-pl` | `flux-justyna-pl` | `flux-kacper-pl` | `flux-konrad-pl` | `flux-zuzanna-pl` | `flux-cosmin-ro` | `flux-ioana-ro` | `flux-dominika-sk` | `flux-juraj-sk` | `flux-gregor-sl` | `flux-katja-sl` | `flux-axel-sv` | `flux-charlotta-sv` | `flux-frida-sv` | `flux-ludvig-sv` | `flux-oskar-sv` | `flux-pontus-sv` | `flux-wilma-sv` | `flux-jerome-tl` | `flux-jomar-tl` | `flux-liezel-tl` | `flux-noel-tl` | `flux-trisha-tl` | `flux-gokul-ta` | `flux-kavya-ta` | `flux-sowmya-ta` | `flux-vinoth-ta` | `flux-pavan-te` | `flux-ravi-te` | `flux-sravani-te` | `flux-dilek-tr` | `flux-ecem-tr` | `flux-emre-tr` | `flux-gizem-tr` | `flux-mehmet-tr` | `flux-serkan-tr` | `flux-zeynep-tr` | `flux-denys-uk` | `flux-solomiya-uk` | `flux-ambreen-ur` | `flux-usman-ur` | `flux-hoa-vi` | `flux-minh-vi`, speed: number, expressivity: `-2` | `-1` | `0` | `1` | `2` } | { type: `eleven_labs`, version: `v1`, model_id: `eleven_turbo_v2_5` | `eleven_monolingual_v1` | `eleven_multilingual_v2`, language: string, language_code: string } | { type: `cartesia`, version: `2025-03-17`, model_id: `sonic-2` | `sonic-multilingual`, voice: object, language: string, volume: number } | { type: `open_ai`, version: `v1`, model: `tts-1` | `tts-1-hd`, voice: `alloy` | `echo` | `fable` | `onyx` | `nova` | `shimmer` } | { type: `aws_polly`, voice: `Matthew` | `Joanna` | `Amy` | `Emma` | `Brian` | `Arthur` | `Aria` | `Ayanda`, language: string, language_code: string, engine: `generative` | `long-form` | `standard` | `neural`, credentials: object }, endpoint: { url: string, headers: object } } | { provider: { type: `deepgram`, version: string, model: `aura-asteria-en` | `aura-luna-en` | `aura-stella-en` | `aura-athena-en` | `aura-hera-en` | `aura-orion-en` | `aura-arcas-en` | `aura-perseus-en` | `aura-angus-en` | `aura-orpheus-en` | `aura-helios-en` | `aura-zeus-en` | `aura-2-amalthea-en` | `aura-2-andromeda-en` | `aura-2-apollo-en` | `aura-2-arcas-en` | `aura-2-aries-en` | `aura-2-asteria-en` | `aura-2-athena-en` | `aura-2-atlas-en` | `aura-2-aurora-en` | `aura-2-callista-en` | `aura-2-cora-en` | `aura-2-cordelia-en` | `aura-2-delia-en` | `aura-2-draco-en` | `aura-2-electra-en` | `aura-2-harmonia-en` | `aura-2-helena-en` | `aura-2-hera-en` | `aura-2-hermes-en` | `aura-2-hyperion-en` | `aura-2-iris-en` | `aura-2-janus-en` | `aura-2-juno-en` | `aura-2-jupiter-en` | `aura-2-luna-en` | `aura-2-mars-en` | `aura-2-minerva-en` | `aura-2-neptune-en` | `aura-2-odysseus-en` | `aura-2-ophelia-en` | `aura-2-orion-en` | `aura-2-orpheus-en` | `aura-2-pandora-en` | `aura-2-phoebe-en` | `aura-2-pluto-en` | `aura-2-saturn-en` | `aura-2-selene-en` | `aura-2-thalia-en` | `aura-2-theia-en` | `aura-2-vesta-en` | `aura-2-zeus-en` | `aura-2-sirio-es` | `aura-2-nestor-es` | `aura-2-carina-es` | `aura-2-celeste-es` | `aura-2-alvaro-es` | `aura-2-diana-es` | `aura-2-aquila-es` | `aura-2-selena-es` | `aura-2-estrella-es` | `aura-2-javier-es` | `flux-aisha-en` | `flux-alexis-en` | `flux-alicia-en` | `flux-alma-en` | `flux-ama-en` | `flux-aruzhan-en` | `flux-ayana-en` | `flux-bree-en` | `flux-brittany-en` | `flux-brooke-en` | `flux-bruce-en` | `flux-bukola-en` | `flux-ciara-en` | `flux-claire-en` | `flux-clark-en` | `flux-cliff-en` | `flux-cole-en` | `flux-colin-en` | `flux-conor-en` | `flux-dawit-en` | `flux-declan-en` | `flux-deepa-en` | `flux-deepak-en` | `flux-denise-en` | `flux-dennis-en` | `flux-devon-en` | `flux-diane-en` | `flux-donovan-en` | `flux-douglas-en` | `flux-drew-en` | `flux-drita-en` | `flux-elijah-en` | `flux-elise-en` | `flux-elmarie-en` | `flux-farah-en` | `flux-florence-en` | `flux-gemma-en` | `flux-gina-en` | `flux-giorgio-en` | `flux-gunel-en` | `flux-hal-en` | `flux-haley-en` | `flux-hannah-en` | `flux-hao-en` | `flux-harpreet-en` | `flux-harriet-en` | `flux-heather-en` | `flux-hendrik-en` | `flux-hoa-en` | `flux-holly-en` | `flux-ingrid-en` | `flux-jack-en` | `flux-jamila-en` | `flux-jess-en` | `flux-jiayi-en` | `flux-jordan-en` | `flux-kai-en` | `flux-kamran-en` | `flux-karim-en` | `flux-katya-en` | `flux-kelsey-en` | `flux-kit-en` | `flux-klara-en` | `flux-kofi-en` | `flux-krista-en` | `flux-leon-en` | `flux-levan-en` | `flux-lorena-en` | `flux-lucie-en` | `flux-luke-en` | `flux-madhura-en` | `flux-maeve-en` | `flux-malalai-en` | `flux-manzi-en` | `flux-marcelo-en` | `flux-marcus-en` | `flux-margaret-en` | `flux-maya-en` | `flux-mbali-en` | `flux-meena-en` | `flux-meghan-en` | `flux-mikel-en` | `flux-miles-en` | `flux-modou-en` | `flux-nandini-en` | `flux-nasreen-en` | `flux-naveen-en` | `flux-nora-en` | `flux-omar-en` | `flux-paige-en` | `flux-pascal-en` | `flux-priya-en` | `flux-raffaele-en` | `flux-rajesh-en` | `flux-ramon-en` | `flux-ranjit-en` | `flux-ray-en` | `flux-renee-en` | `flux-reza-en` | `flux-ricardo-en` | `flux-rina-en` | `flux-riya-en` | `flux-robbie-en` | `flux-robyn-en` | `flux-rohan-en` | `flux-ross-en` | `flux-roya-en` | `flux-rufus-en` | `flux-rukundo-en` | `flux-russ-en` | `flux-saima-en` | `flux-sandip-en` | `flux-sandy-en` | `flux-sasha-en` | `flux-sean-en` | `flux-selma-en` | `flux-sergei-en` | `flux-sharon-en` | `flux-sienna-en` | `flux-siya-en` | `flux-smriti-en` | `flux-sora-en` | `flux-steph-en` | `flux-steve-en` | `flux-tamara-en` | `flux-tanner-en` | `flux-tara-en` | `flux-tegan-en` | `flux-tekla-en` | `flux-thandi-en` | `flux-tiago-en` | `flux-tobi-en` | `flux-vanessa-en` | `flux-wade-en` | `flux-warren-en` | `flux-werner-en` | `flux-wes-en` | `flux-yared-en` | `flux-yue-en` | `flux-zeynep-en` | `flux-zoe-en` | `flux-zoran-en` | `flux-anouk-nl` | `flux-bram-nl` | `flux-fleur-nl` | `flux-irene-nl` | `flux-luuk-nl` | `flux-monique-nl` | `flux-ruben-nl` | `flux-sanne-nl` | `flux-yvonne-nl` | `flux-dirk-nl` | `flux-lotte-nl` | `flux-niels-nl` | `flux-veerle-nl` | `flux-arnaud-fr` | `flux-benoit-fr` | `flux-brigitte-fr` | `flux-camille-fr` | `flux-chloe-fr` | `flux-florian-fr` | `flux-julien-fr` | `flux-mathieu-fr` | `flux-pierre-fr` | `flux-thierry-fr` | `flux-veronique-fr` | `flux-yasmine-fr` | `flux-benjamin-de` | `flux-christian-de` | `flux-janine-de` | `flux-magdalena-de` | `flux-moritz-de` | `flux-nadine-de` | `flux-rolf-de` | `flux-sonja-de` | `flux-sven-de` | `flux-tobias-de` | `flux-verena-de` | `flux-leonie-de` | `flux-yannick-de` | `flux-ajay-hi` | `flux-anjali-hi` | `flux-arjun-hi` | `flux-divya-hi` | `flux-jyoti-hi` | `flux-nikhil-hi` | `flux-pallavi-hi` | `flux-prachi-hi` | `flux-rahul-hi` | `flux-rajesh-hi` | `flux-ritu-hi` | `flux-shreya-hi` | `flux-sunita-hi` | `flux-vikram-hi` | `flux-angela-it` | `flux-chiara-it` | `flux-federico-it` | `flux-giorgio-it` | `flux-matteo-it` | `flux-paola-it` | `flux-rocco-it` | `flux-sofia-it` | `flux-stefano-it` | `flux-vincenzo-it` | `flux-vito-it` | `flux-ayumi-ja` | `flux-hayato-ja` | `flux-nozomi-ja` | `flux-sayaka-ja` | `flux-bianca-pt` | `flux-bruno-pt` | `flux-claudia-pt` | `flux-leandro-pt` | `flux-marcia-pt` | `flux-mariana-pt` | `flux-marta-pt` | `flux-mateus-pt` | `flux-miguel-pt` | `flux-renato-pt` | `flux-roberto-pt` | `flux-rodrigo-pt` | `flux-artur-pt` | `flux-benedita-pt` | `flux-catarina-pt` | `flux-hugo-pt` | `flux-pedro-pt` | `flux-ricardo-pt` | `flux-andrei-ru` | `flux-kirill-ru` | `flux-maxim-ru` | `flux-mikhail-ru` | `flux-natalia-ru` | `flux-nikolai-ru` | `flux-olga-ru` | `flux-polina-ru` | `flux-vladimir-ru` | `flux-aina-es` | `flux-alfredo-es` | `flux-carmen-es` | `flux-cecilia-es` | `flux-duvan-es` | `flux-eduardo-es` | `flux-ernesto-es` | `flux-fernanda-es` | `flux-fiorella-es` | `flux-gustavo-es` | `flux-jaime-es` | `flux-martin-es` | `flux-mauricio-es` | `flux-patricia-es` | `flux-pilar-es` | `flux-rafael-es` | `flux-tomas-es` | `flux-valentina-es` | `flux-ysabel-es` | `flux-afsana-bn` | `flux-ishrat-bn` | `flux-mamun-bn` | `flux-sabbir-bn` | `flux-shuvo-bn` | `flux-sumaiya-bn` | `flux-desislava-bg` | `flux-gergana-bg` | `flux-jordi-ca` | `flux-judit-ca` | `flux-bo-zh` | `flux-haoran-zh` | `flux-jian-zh` | `flux-jie-zh` | `flux-lijuan-zh` | `flux-shufen-zh` | `flux-wenbo-zh` | `flux-wenjing-zh` | `flux-zhen-zh` | `flux-chiaying-zh` | `flux-kuanyu-zh` | `flux-yawen-zh` | `flux-yuting-zh` | `flux-manlok-zh` | `flux-dalibor-hr` | `flux-danijela-hr` | `flux-domagoj-hr` | `flux-jasna-hr` | `flux-josipa-hr` | `flux-mihaela-hr` | `flux-vedran-hr` | `flux-jakub-cs` | `flux-pernille-da` | `flux-rasmus-da` | `flux-rikke-da` | `flux-triin-et` | `flux-kirsi-fi` | `flux-teemu-fi` | `flux-kostas-el` | `flux-bhavna-gu` | `flux-hetal-gu` | `flux-jignesh-gu` | `flux-bence-hu` | `flux-eszter-hu` | `flux-kinga-hu` | `flux-tibor-hu` | `flux-dewi-id` | `flux-fajar-id` | `flux-fitri-id` | `flux-rizky-id` | `flux-teguh-id` | `flux-manjunath-kn` | `flux-eunji-ko` | `flux-hyunwoo-ko` | `flux-mikyung-ko` | `flux-minjun-ko` | `flux-soojin-ko` | `flux-sungmin-ko` | `flux-agnese-lv` | `flux-edgars-lv` | `flux-goda-lt` | `flux-neringa-lt` | `flux-haziq-ms` | `flux-izzah-ms` | `flux-pooja-mr` | `flux-pratik-mr` | `flux-sneha-mr` | `flux-erlend-no` | `flux-espen-no` | `flux-ida-no` | `flux-signe-no` | `flux-silje-no` | `flux-vegard-no` | `flux-bartosz-pl` | `flux-ewa-pl` | `flux-justyna-pl` | `flux-kacper-pl` | `flux-konrad-pl` | `flux-zuzanna-pl` | `flux-cosmin-ro` | `flux-ioana-ro` | `flux-dominika-sk` | `flux-juraj-sk` | `flux-gregor-sl` | `flux-katja-sl` | `flux-axel-sv` | `flux-charlotta-sv` | `flux-frida-sv` | `flux-ludvig-sv` | `flux-oskar-sv` | `flux-pontus-sv` | `flux-wilma-sv` | `flux-jerome-tl` | `flux-jomar-tl` | `flux-liezel-tl` | `flux-noel-tl` | `flux-trisha-tl` | `flux-gokul-ta` | `flux-kavya-ta` | `flux-sowmya-ta` | `flux-vinoth-ta` | `flux-pavan-te` | `flux-ravi-te` | `flux-sravani-te` | `flux-dilek-tr` | `flux-ecem-tr` | `flux-emre-tr` | `flux-gizem-tr` | `flux-mehmet-tr` | `flux-serkan-tr` | `flux-zeynep-tr` | `flux-denys-uk` | `flux-solomiya-uk` | `flux-ambreen-ur` | `flux-usman-ur` | `flux-hoa-vi` | `flux-minh-vi`, speed: number, expressivity: `-2` | `-1` | `0` | `1` | `2` } | { type: `eleven_labs`, version: `v1`, model_id: `eleven_turbo_v2_5` | `eleven_monolingual_v1` | `eleven_multilingual_v2`, language: string, language_code: string } | { type: `cartesia`, version: `2025-03-17`, model_id: `sonic-2` | `sonic-multilingual`, voice: object, language: string, volume: number } | { type: `open_ai`, version: `v1`, model: `tts-1` | `tts-1-hd`, voice: `alloy` | `echo` | `fable` | `onyx` | `nova` | `shimmer` } | { type: `aws_polly`, voice: `Matthew` | `Joanna` | `Amy` | `Emma` | `Brian` | `Arthur` | `Aria` | `Ayanda`, language: string, language_code: string, engine: `generative` | `long-form` | `standard` | `neural`, credentials: object }, endpoint: { url: string, headers: object } }[] **(required)**

**AgentV1InjectUserMessage** — Send a text based message to the agent

  - `type` `InjectUserMessage` **(required)** — Message type identifier for injecting a user message
  - `content` string **(required)** — The specific phrase or statement the agent should respond to

**AgentV1InjectAgentMessage** — Immediately trigger an agent response during a conversation

  - `type` `InjectAgentMessage` **(required)** — Message type identifier for injecting an agent message
  - `message` string **(required)** — The statement that the agent should say
  - `behavior` `default` | `queue` | `interrupt` (default: `default`) — Controls how the injection interacts with any in-progress user or agent turn.

    * `default` — The agent speaks only if neither the user nor the agent is mid-turn. If a turn is in progress, the server replies with `InjectionRefused`.
    * `queue` — The message is appended after any already-queued `ConversationText` without interrupting the current agent turn or think response. If nothing is queued, the message plays immediately.
    * `interrupt` — The agent immediately speaks. If the agent was already speaking, it interrupts the current speech and replaces it with the new message. If the user is speaking, the agent interrupts with the new message, but the user's continued speech triggers `UserStartedSpeaking`, which quickly interrupts the agent.

**AgentV1InjectDynamicAgentMessage** — Requires `agent.think_live`. Ask the Think Live model to generate a short filler line instead of speaking a fixed message. Each request produces one filler; another request during the same wait escalates the wording. If filler cannot be generated, nothing is spoken and the server sends a `DYNAMIC_FILLER_UNAVAILABLE` warning

  - `type` `InjectAgentMessage` **(required)** — Message type identifier for injecting an agent message
  - `is_dynamic` `true` **(required)** — Must be `true`. The Think Live model generates the line, so no `message` is sent
  - `behavior` `default` | `queue` | `interrupt` (default: `default`) — Controls how the injection interacts with any in-progress user or agent turn.

    * `default` — The agent speaks only if neither the user nor the agent is mid-turn. If a turn is in progress, the server replies with `InjectionRefused`.
    * `queue` — The message is appended after any already-queued `ConversationText` without interrupting the current agent turn or think response. If nothing is queued, the message plays immediately.
    * `interrupt` — The agent immediately speaks. If the agent was already speaking, it interrupts the current speech and replaces it with the new message. If the user is speaking, the agent interrupts with the new message, but the user's continued speech triggers `UserStartedSpeaking`, which quickly interrupts the agent.

**AgentV1SendFunctionCallResponse** — Send a function call response from the client to the server after
  executing a client-side function call. This is used when the server
  requests execution of a function marked with `client_side: true`.

  - `type` `FunctionCallResponse` **(required)** — Message type identifier for function call responses
  - `id` string — The unique identifier for the function call.

    • **Required for client responses**: Should match the id from
      the corresponding `FunctionCallRequest`
    • **Optional for server responses**: Server may omit when responding
      to internal function executions
  - `name` string **(required)** — The name of the function being called
  - `content` string **(required)** — The content or result of the function call

**AgentV1KeepAlive** — Send a control message to the agent

  - `type` `KeepAlive` **(required)** — Message type identifier

**AgentV1UpdatePrompt** — Send a message to update the system prompt of the agent

  - `type` `UpdatePrompt` **(required)** — Message type identifier for prompt update request
  - `prompt` string **(required)** — Text appended to the current system prompt

**AgentV1ForceEndTurn** — End the current user turn immediately, without waiting for end-of-turn detection. Requires a Deepgram V2 (Flux) listen provider; with any other listen provider the server sends a FORCE_END_TURN_UNSUPPORTED warning and the turn does not end.

  - `type` `ForceEndTurn` **(required)** — Message type identifier for forcing the end of the current turn

**AgentV1CustomToThinkProvider** — Experimental. Send an arbitrary JSON payload to your custom think provider. Deepgram does not validate the content and forwards it to the provider unchanged. Requires a `wss://` custom Think endpoint in `agent.think.endpoint.url`. The provider's response arrives as a __customFromThinkProvider message.

  - `type` `__customToThinkProvider` **(required)** — Message type identifier for sending a custom payload to the think provider
  - `content` any **(required)** — Any valid JSON value (object, array, string, number, boolean, or null). Deepgram forwards it to the think provider without validation

**AgentV1Media** — Raw binary audio data sent to the Voice Agent for processing

#### Server → Client Messages

**AgentV1ListenUpdated** — Confirms that an UpdateListen message from the client has been applied

  - `type` `ListenUpdated` **(required)** — Message type identifier for listen update confirmation

**AgentV1ThinkUpdated** — Confirms that an UpdateThink message from the client has been applied

  - `type` `ThinkUpdated` **(required)** — Message type identifier for think update confirmation

**AgentV1ThinkLiveUpdated** — Confirms that an UpdateThink_Live message from the client has been applied

  - `type` `ThinkLiveUpdated` **(required)** — Message type identifier for Think Live model update confirmation

**AgentV1FrustrationDetected** — Sent when the Think Live model detects frustration in a user turn (negative valence, high arousal, or frustrated intent). Treat `escalated: true` as the trigger for your own escalation workflow; Deepgram does not transfer the call. Not sent when `agent.think_live.provider.frustration_max_count` is 0

  - `type` `FrustrationDetected` **(required)** — Message type identifier for frustration detection
  - `count` integer **(required)** — Cumulative number of FrustrationDetected events in this session, starting at 1
  - `escalated` boolean **(required)** — True once `count` reaches `agent.think_live.provider.frustration_max_count`

**AgentV1ReceiveFunctionCallResponse** — Receive a function call response from the server after the server
  has executed a server-side function call internally. This occurs
  when functions are marked with `client_side: false`.

  - `type` `FunctionCallResponse` **(required)** — Message type identifier for function call responses
  - `id` string — The unique identifier for the function call.

    • **Required for client responses**: Should match the id from
      the corresponding `FunctionCallRequest`
    • **Optional for server responses**: Server may omit when responding
      to internal function executions
  - `name` string **(required)** — The name of the function being called
  - `content` string **(required)** — The content or result of the function call

**AgentV1PromptUpdated** — Confirms that an UpdatePrompt message from the client has been applied

  - `type` `PromptUpdated` **(required)** — Message type identifier for prompt update confirmation

**AgentV1SpeakUpdated** — Confirms that an UpdateSpeak message from the client has been applied

  - `type` `SpeakUpdated` **(required)** — Message type identifier for speak update confirmation

**AgentV1InjectionRefused** — Receive injection refused message

  - `type` `InjectionRefused` **(required)** — Message type identifier for injection refused
  - `message` string **(required)** — Details about why the injection was refused

**AgentV1Welcome** — Confirms that the WebSocket connection has been successfully opened

  - `type` `Welcome` **(required)** — Message type identifier for welcome message
  - `request_id` string **(required)** — Unique identifier for the request

**AgentV1SettingsApplied** — Confirm the server has successfully received and applied the Settings message

  - `type` `SettingsApplied` **(required)** — Message type identifier for settings applied confirmation

**AgentV1ConversationText** — Facilitate real-time communication by relaying spoken statements from both the user and the assistant

  - `type` `ConversationText` **(required)** — Message type identifier for conversation text
  - `role` `user` | `assistant` **(required)** — Identifies who spoke the statement
  - `content` string **(required)** — The actual statement that was spoken
  - `conversational_behavior` `default` | `backchannel` | `presence_check` | `filler` **(required)** — Annotates what kind of utterance the message represents: `default` (a standard turn), `backchannel` (a short acknowledgement while the user held the floor), `presence_check` (a prompt after extended silence), or `filler` (a line covering a wait on a function call or a dynamic InjectAgentMessage). Always sent; it is `default` for every message while Think Live is off
  - `languages_hinted` string[] — The language hints that were active at the time of the turn. Only present on user-role messages when the listen model is flux-general-multi.
  - `languages` string[] — Languages detected in the user's speech, sorted by word count (descending). Only present on user-role messages when the listen model is flux-general-multi.

**AgentV1UserStartedSpeaking** — Notify the client that the user has begun speaking

  - `type` `UserStartedSpeaking` **(required)** — Message type identifier indicating that the user has begun speaking

**AgentV1AgentThinking** — Inform the client when the agent is processing information

  - `type` `AgentThinking` **(required)** — Message type identifier for agent thinking
  - `content` string **(required)** — The text of the agent's thought process

**AgentV1LatencyReport** — Detailed latency breakdown across the STT, LLM, and TTS pipeline, emitted by the server after a turn. All latency fields are floats in seconds and are optional, so they are omitted when not applicable to that turn.

  - `type` `LatencyReport` **(required)** — Message type identifier for the latency report
  - `stt_latency` string — Speech-to-text: time from audio received to transcript produced, in seconds
  - `ttt_token_latency` string — Time to first token of any type (text, tool call, or thinking), in seconds
  - `ttt_text_latency` string — Time to first text token from the LLM, in seconds
  - `ttt_tool_latency` string — Time to first tool-call token from the LLM, in seconds
  - `ttt_thinking_latency` string — Time to first thinking token from the LLM, in seconds
  - `tts_latency` string — Text-to-speech: time from first text token to first audio byte, in seconds
  - `total_latency` string — End-to-end: time from user utterance end to first audio byte, in seconds

**AgentV1FunctionCallRequest** — Client-side or server-side function call request sent by the server

  - `type` `FunctionCallRequest` **(required)** — Message type identifier for function call requests
  - `functions` { id: string, name: string, arguments: string, client_side: boolean, thought_signature: string }[] **(required)** — Array of functions to be called

**AgentV1FunctionCallCancelled** — Sent when a client-side function call the server already sent you is cancelled because the user started speaking again, either inside the speculative window (the turn resumed) or after the turn was confirmed (barge-in). Only calls the client already received are announced

  - `type` `FunctionCallCancelled` **(required)** — Message type identifier for cancelled function calls
  - `functions` { id: string, name: string }[] **(required)** — The function calls that are no longer valid

**AgentV1AgentStartedSpeaking** — Get notified when the server begins streaming an agent's audio response for playback. This message is only sent when the experimental flag is enabled

  - `type` `AgentStartedSpeaking` **(required)** — Message type identifier for agent started speaking
  - `total_latency` string **(required)** — Seconds from receiving the user's utterance to producing the agent's reply
  - `tts_latency` string **(required)** — The portion of total latency attributable to text-to-speech
  - `ttt_latency` string **(required)** — The portion of total latency attributable to text-to-text (usually an LLM)

**AgentV1AgentAudioDone** — Get signals that the server has finished sending the final audio segment to the client

  - `type` `AgentAudioDone` **(required)** — Message type identifier indicating the agent has finished sending audio

**AgentV1CustomFromThinkProvider** — Experimental. Receive the response body from your custom think provider after sending a __customToThinkProvider message. Deepgram passes the response through unchanged. Requires a `wss://` custom Think endpoint in `agent.think.endpoint.url`.

  - `type` `__customFromThinkProvider` **(required)** — Message type identifier for a custom payload returned by the think provider
  - `content` any **(required)** — The think provider's response body, passed through unchanged. If the provider's response is not valid JSON, it arrives as a JSON string

**AgentV1Error** — Receive an error message from the server when an error occurs

  - `type` `Error` **(required)** — Message type identifier for error responses
  - `description` string **(required)** — A description of what went wrong
  - `code` string **(required)** — Error code identifying the type of error

**AgentV1Warning** — Notifies the client of non-fatal errors or warnings

  - `type` `Warning` **(required)** — Message type identifier for warnings
  - `description` string **(required)** — Description of the warning
  - `code` string **(required)** — Warning code identifier

**AgentV1History** — Conversation history message emitted by the server during a session. Each message is either a conversation text message or a function call message. These messages can be supplied in settings of a subsequent Voice Agent session (via the agent.context.messages field) to allow the agent to maintain awareness of prior interactions.

**AgentV1Audio** — Raw binary audio data generated by the Voice Agent and sent to the client
