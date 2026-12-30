# Workflows, triggers and schedules

Three ways to automate, from simplest to richest:

| Need | Use |
|---|---|
| Run an agent when a record is created, updated or deleted | a trigger (`adl_create_trigger`) |
| Run an agent or a workflow on a cron | a schedule (outside: `sb_automation` `schedule_*`) |
| Several steps, branches, approvals, transforms | a workflow (`adl_create_workflow`) |

Check what exists first (`adl_list_triggers`, `adl_list_workflows`):
duplicates fire duplicate actions.

## The workflow graph contract

A workflow is `nodes` plus `edges`. Get these right or the workflow saves,
deploys, fires and does nothing.

1. **Edges reference node `id`, never `label`.** Give every node an `id`
   (or let the server assign `node_1`, `node_2`). A label in an edge matches
   nothing.
2. **Every `agent_action` needs `agent_id` and `prompt_template`.** The
   label is a caption for people. Without a prompt the agent runs a
   placeholder.
3. **`source_handle` names the outcome an edge follows.** An edge without one
   runs on every outcome except a failure.

   | Source step | `source_handle` values |
   |---|---|
   | `condition` | `true`, `false` |
   | `escalation` | `approved`, `denied`, `expired` |
   | `switch` | `case-0`, `case-1` and so on, `fallback` |
   | `loop_over_items` | `loop` (each batch), `done` (after the last) |
   | `agent_action` with `decision` | one of its outcomes |
   | any work step | `error` (runs only when that step fails; one per step) |
4. **Every workflow needs a trigger node.**
5. Give nodes distinct `position` values, or omit them and the server lays
   them out top to bottom.

The graph is validated when you save it. If the call fails, the message names
each problem: fix them and call again.

Minimum shape that runs:

```json
{
  "nodes": [
    {"id": "trigger", "type": "schedule_trigger", "label": "Monthly on the 1st",
     "config": {"cron": "0 9 1 * *"}},
    {"id": "write", "type": "agent_action", "label": "Draft the recap",
     "config": {"agent_id": "blog-writer",
                "prompt_template": "Summarise last month's published posts in 200 words."}}
  ],
  "edges": [{"source": "trigger", "target": "write"}]
}
```

## Node types

- **Triggers**: `schedule_trigger` (`cron`), `data_trigger` (`entity_type`,
  `event_type`), `webhook_trigger`, `pipeline_source` (only a person deploys a
  workflow that has one).
- **Agent and model steps**: `agent_action`, `llm_prompt`, `code_job`.
- **Tool call, no model**: `mcp_tool` (see below).
- **Control flow**: `condition` (`expression`, such as
  `_current.found == true`), `switch` (`rules`: a list of `expression` and
  `label`, first match wins; `fallback`), `loop_over_items` (`itemsFrom`,
  `batchSize`; the last body step has an edge back to it), `stop_error`
  (`message`), `for_each`, `sub_workflow`, `merge`, `delay` (`delay_seconds`; it only waits time), `escalation` (the
  approval checkpoint: the run pauses until a person responds; `targetMode`
  supervisor, position or domain).
- **Data steps**: `upsert_record`, `delete_record`, `http_request`,
  `send_notification`, `webhook_response`, `javascript`, `html_extract`.
- **Transforms**: `transform_map`, `transform_filter`, `transform_mask`,
  `transform_enrich`, `transform_script`, `transform_lookup`,
  `transform_sort`, `transform_dedupe`, `transform_split`,
  `transform_aggregate`, `transform_limit`.

An `agent_action` may carry `modelOverride` (`provider`, `preferred`,
`thinkLevel`, `maxTokensPerCall`, `maxTokenBudget`; blank fields inherit) to
run that one step on a different model.

## Approval checkpoints (`escalation`)

An `escalation` node pauses the run and puts a card in the Inbox. The person
answers there; the run continues on the `approved`, `denied` or `expired`
edge (a bare edge runs on every outcome). Config: `targetMode` (`supervisor`,
`position` with `targetPositionId`, or `domain` with `targetDomain`),
`escalationType` (`approval`, `decision`, `info`, `directive`), `urgency`,
`summaryTemplate`, `notifyTarget`, and optionally `reviewSteps`. An
escalation always expires, and `urgency` sets when: critical 1 hour, high
4 hours, normal 24 hours (the default), low 72 hours. `expiresInMinutes` is
saved with the node but the runtime does not read it, so 0 does not mean
"never". Wire the `expired` edge to a fallback: without one the run fails
when the escalation expires.

What the reviewer reads is what the earlier steps replied. The card opens
with "What you are reviewing": each earlier step's reply as markdown, a link
to the run, and every workspace file the reply links to (a console Files link
with `?file=file_...`), readable in place. Details that decide how you build
the steps before it:

- **End the step before the escalation with the thing to review**: the draft
  text itself, or a link to the saved file. Do not leave it in a tool call or
  in the middle of a long reply.
- **Name steps in plain words.** A step's node `id` is its title on the card
  (`research_and_draft` shows as "Research and draft").
- `reviewSteps` is a list of node ids that picks and orders the steps shown.
  Without it, every earlier step shows, in the order they finished. At most 12
  steps are sent, and each reply is cut at 20,000 characters (the card says
  so). A step that is not an agent step shows its output as JSON.
- The run's other data (earlier context, the trigger payload, an agent's
  conversation) is not copied onto the escalation. Put what the person must
  see in a step's reply or in `summaryTemplate` (`{{_current.field}}`,
  `{{field}}`, `{{trigger.field}}`; an unresolvable reference becomes empty).
- Escalations created before this behaviour keep their raw context and show
  no review section.

## Calling a tool with no model (`mcp_tool`)

`mcp_tool` calls one tool on a connected MCP server with the arguments you
write. No model runs and no tokens are spent. Use it for the publish or send
step after an agent drafts and a person reviews, instead of an `agent_action`
whose prompt only says to call a tool.

Config: `agentId` (the agent whose grants and approval policy the call uses;
the agent is not woken, and the run is unattended so a personal connection is
never used), `server`, `tool` (without the `server__` prefix), and
`arguments`. A string in `arguments` may use `{{node_id.field}}` (any earlier
step), `{{_current.field}}` or `{{trigger.field}}`. A string that is only one
reference keeps its JSON type; one that does not resolve fails the step. An
agent step's reply is its `output` field, so `{{draft.output}}`.

- A tool the agent's approval policy holds, and any publish-class tool, parks
  in Inbox > Actions with the exact arguments and the run waits. Approving
  sends that one call once; the step's result is the tool's own result.
  **Rejecting it fails the run**, so put an `escalation` before the call when a
  person should choose whether to publish.
- A tool error, a missing grant or an unreachable server fails the step.
- A dry run resolves the agent and arguments and sends nothing.
- Deploy blocks on an unknown `agentId` and warns on a server the agent has no
  grant for.

The pattern for anything that goes out: an agent step drafts and ends its reply
with the exact values, an `escalation` for editorial review, then one
`mcp_tool` step per channel.

## Saving a record with no model (`upsert_record`)

Config: `entityType`, `entityId`, and `data`, a list of
`{"targetField": "...", "sourceTemplate": "..."}`. Values are saved as text.
Templates read any earlier step (`{{node_id.field}}`), the previous step
(`{{_current.field}}`) and the trigger (`{{trigger.field}}`). A reference that
does not resolve saves an empty value, so check names against the step that
makes them.

After an `escalation`, `_current` holds only the answer
(`escalationResponse`). Read the draft or the record id from the step that made
it, by its node id.

## Recipe: work a list, a person approves each one

An agent picks the next item and drafts, a person decides, the message goes
out, and the record remembers what happened so the next run moves on.

An `agent_action` with `"expectJson": true` must answer with one JSON object,
and later steps read its fields by name.

```json
{
  "nodes": [
    {"id": "every_weekday", "type": "schedule_trigger", "label": "Weekdays at 9",
     "config": {"cron": "0 9 * * 1-5"}},
    {"id": "draft_message", "type": "agent_action", "label": "Pick and draft",
     "config": {"agent_id": "outreach", "expectJson": true,
       "prompt_template": "Find one lead whose status is new. If there is none, answer {\"found\": false}. Otherwise answer {\"found\": true, \"lead_id\": ..., \"to\": ..., \"subject\": ..., \"body\": ...}. The body is two or three plain sentences."}},
    {"id": "any_left", "type": "condition", "label": "Found one?",
     "config": {"expression": "_current.found == true"}},
    {"id": "review", "type": "escalation", "label": "Approve the message",
     "config": {"targetMode": "supervisor", "escalationType": "approval", "urgency": "normal",
       "summaryTemplate": "Send this to {{to}}? {{subject}}", "reviewSteps": ["draft_message"]}},
    {"id": "send", "type": "mcp_tool", "label": "Send it",
     "config": {"agentId": "outreach", "server": "mail", "tool": "send_message",
       "arguments": {"to": "{{draft_message.to}}", "subject": "{{draft_message.subject}}",
                     "body": "{{draft_message.body}}"}}},
    {"id": "mark_sent", "type": "upsert_record", "label": "Mark contacted",
     "config": {"entityType": "leads", "entityId": "{{draft_message.lead_id}}",
       "data": [{"targetField": "status", "sourceTemplate": "contacted"}]}},
    {"id": "mark_skipped", "type": "upsert_record", "label": "Mark skipped",
     "config": {"entityType": "leads", "entityId": "{{draft_message.lead_id}}",
       "data": [{"targetField": "status", "sourceTemplate": "skipped"}]}}
  ],
  "edges": [
    {"source": "every_weekday", "target": "draft_message"},
    {"source": "draft_message", "target": "any_left"},
    {"source": "any_left", "target": "review", "source_handle": "true"},
    {"source": "review", "target": "send", "source_handle": "approved"},
    {"source": "send", "target": "mark_sent"},
    {"source": "review", "target": "mark_skipped", "source_handle": "denied"}
  ]
}
```

- `server` and `tool` are placeholders: use the names of a connected tool.
- **A daily limit is the schedule**: one item a run, so five runs a day is at
  most five messages.
- If the send tool also waits for approval, the person sees two cards. The
  first shows the message, the second the exact call.
- This graph has no `expired` edge, so an unanswered card fails the run and the
  lead stays new for the next one.

## Lifecycle

`draft` -> (a person approves the deploy) -> `deployed` -> `paused`.

1. `adl_create_workflow` saves a draft.
2. `adl_get_workflow` to check the structure.
3. `adl_deploy_workflow` requests deployment. **Every deploy waits for a
   person's approval.** Until then the workflow is a draft that has never
   run. Never report it as deployed or live.
4. `adl_trigger_workflow` runs a deployed workflow on demand, also after a
   person approves.
5. `adl_list_workflow_runs`, `adl_get_workflow_run` to check what happened.

Editing a deployed workflow: `adl_update_workflow` with the **full** `nodes`
and `edges` arrays (a partial array deletes what you left out). The edit is
saved as a draft version and the deployed version keeps running until you
deploy again (`has_undeployed_changes`). Do not pause a workflow just to edit
it: pausing removes its schedule. `adl_pause_workflow` is for retracting one
that misbehaves.

## When a run fails

Do not ask anyone for logs. In order:

1. `adl_get_workflow` for the definition.
2. `adl_list_workflow_runs` to find the failed run.
3. `adl_get_workflow_run`: each failed step carries `failure` with `class`,
   `code`, `message` and `fix`. Diagnose from `failure.code` first.
4. Fix with `adl_update_workflow`, then `adl_deploy_workflow` (and say it is
   waiting for approval).

Common codes:

- `model_not_priced`: the agent's model has no price on file. Set
  `modelOverride` on the step, or propose a model change for the agent with
  `adl_propose_agent_model`. Read the agent first with `adl_get_agent_model`.
- `provider_out_of_credits`: that provider's key hit its cap. Override the
  step to a provider the workspace has another key for.
- `provider_error`: retry once; if it repeats, override the step's model and
  report it.
- `unresolved_tool_error`: the step result names the tool; fix the prompt's
  arguments against that tool's schema.

## Triggers

`adl_create_trigger` runs an agent with a prompt template when an entity
event matches a condition. Creating, updating (`adl_update_trigger`) and
deleting (`adl_delete_trigger`) all wait for a person's approval, and you can
change only triggers you created. Prefer `enabled: false` over deleting when
the pause is temporary.

## Outside

`sb_automation`: `workflow_*` (create, update, deploy, undeploy, trigger,
runs, cancel, retry), `workflow_import_analyze` / `workflow_import` (convert
an exported n8n workflow into a draft; credentials are stripped and listed as
connections to add), `schedule_*` (cron schedules that run a workflow or chat
with an agent), and `llm_*` (provider keys and models).
