# Audit checklist

Apply stages to capabilities the extension actually provides. Record why a material check was skipped. Never require an unrelated feature.

## 1. Understand the project

Inventory all files, including JS, CSS, HTML, JSON, docs, assets, tests, helper modules and build outputs. Record how each was examined. Identify purpose, major and optional features, entry points, initialization order, module graph, dependencies, public and internal APIs, subscriptions, state restoration and limitations. Compare documented behavior with actual behavior. Trace a user action through validation, prompts, requests, parsing, persistence and rendering. Withhold final judgments until the whole target has been mapped.

## 2. Functional logic

Trace branches across functions. Check unreachable paths, incorrect defaults, conversions, empty input, null, undefined, NaN, zero, Unicode, damaged or oversized input, boundary indices and operation ordering. Compare UI state with persisted and in-memory state. Look for duplicated work, interacting settings, failed recovery and inconsistencies between preview and execution.

## 3. SillyTavern compatibility

Check manifest fields against the actual loader, entry paths, ordering, startup, imports, getContext() freshness and API changes. Trace eventSource subscriptions back to event_types declarations and emission sites. Verify event order, arguments, duplicate registration, other extensions, DOM assumptions and disable/re-enable behavior. Inspect actual use of extension_settings, chat_metadata, save functions, Connection Manager, slash commands, macros and different generation sources.

Exercise applicable transitions with before/after state and expected side effects:

- First load, reload, no selection, new chat, character, persona or group switch.
- Rename, branch or delete a chat, then reuse a name. Identify stable storage keys.
- Swipe, regenerate, continue, edit, delete, stop streaming, finish the last group response.
- Switch API or profile, disable and re-enable, reopen the UI after settings restore.
- For automatic work, compare eligible messages with displayed counts. Shift an index by deleting an earlier message, delete the queued message, edit a pending reply and overlap a manual run. Check whether each completed range gets credited once.

## 4. Async operations and state

Map ownership of each request, timer, observer and lock. Check missing awaits, floating promises and rejections, double clicks, stale DOM and context references, concurrent writes, out-of-order results, timeouts, network errors, retry and finally cleanup. Inspect signal support end to end. Delay a read and an answer separately, switch chat, persona or profile, then cancel. Check visible busy state, ignored late replies, cross-chat writes and unrelated host generation. Check multiple tabs and the interval between a final read and write.

## 5. Model interaction

Trace message roles, ordering, system prompts, macro substitution and which chat data is included. Check token estimation, tokenizer destination, context window, completion reserve, truncation, duplicated blocks and request count. Verify effective provider, model, route and parameters at send time. Check restoration of temporary settings and isolation from main generation, including recursive event triggers.

Inspect provider-specific streaming and non-streaming formats. Simulate empty, refused, partial, malformed and valid responses, reasoning blocks, Markdown fences, structured JSON, aborts and retries. Verify which responses count as success, what is displayed and what may be saved.

## 6. Performance and resources

Connect every suspected cost to a trigger, input size and frequency. Inspect repeated processing, full redraws, layout reads, network and persistence cadence, debounce, throttle, cache hit and invalidation behavior. Check retained DOM, listeners, timers, observers, long tasks and memory growth.

Compare 1,000 and 5,000 synthetic messages, large histories, repeated open/close, frequent switches, long sessions and coexistence with other extensions. Record environment, data size, warmup, sample count and observed distribution. Separate function timings from browser rendering. Do not infer a leak from allocation alone.

## 7. Storage and upgrades

Document schema, ownership, global vs per-chat settings, serialization and recovery. Trace account, group, character and persona isolation. Test missing fields, incompatible types, changed defaults, old snapshots, corrupt records, quota failures, partial transactions and competing edits. Verify imports, exports, size growth, migration paths, undo and crash recovery using disposable copies. Check that updates preserve existing histories and settings.

## 8. Defensive privacy and trust review

Map user and model content to rendering and storage sinks. Check escaping, sanitization, macro expansion, file parsing, data minimization, dependencies, permissions, credentials, logs, network destinations and third-party disclosure including previews. Review protections statically and with benign fixtures. Do not perform offensive testing or transmit user data.

## 9. UI, accessibility and CSS

Trace common tasks and action counts. Check grouping, labels, hints, visual hierarchy, consistency, readability, loading, empty and error states, feedback, confirmation and undo. Inspect long words, scrolling, overflow, modal layering, focus restoration, keyboard order, accessible names and touch controls. Review selector scope, host style collisions, !important, z-index and theme variables. When possible inspect actual renders at narrow and wide sizes, light and dark themes and increased zoom. Label simulated mobile testing. Preserve the existing visual concept.

## 10. Architecture and maintainability

Map responsibility, coupling, duplicated logic, unused paths and dependencies, naming, complexity, implicit constants, globals, side effects, cycles and comments. Identify concrete costs to testing, maintenance and extension. Avoid size-only criticism or introducing frameworks, build tools, TypeScript or libraries without demonstrated benefit.

## 11. Errors and diagnostics

Check uncaught exceptions, silent catches, cleanup, notification accuracy, retry safety, console noise and debug gating. Recommend a minimal redacted bug report containing version, phase, reproduction steps and error category. Avoid raw prompts, chat content and secrets.

## 12. Practical verification

Inspect test setup first. Run safe syntax, import, dependency and JSON checks, existing tests, isolated UI flows, console inspection, repeated initialization, local fault simulations, save/reload and regression checks. Record actual commands and results. Distinguish tests run, static evidence, hypotheses and blocked checks. Never mark an unexecuted test passed.

## 13. Product improvements

After technical analysis, identify useful changes to common flows, automation, integration, mobile use, personalization, reliability and token or request costs. Include distinctive ideas only when grounded in real use. For each give name, problem, example, mechanism, benefit, implementation complexity, trade-offs and priority. Call out low-effort wins without adding clutter.

## 14. Recheck findings

Revisit each path for reachability, realistic triggers, intended behavior, upstream semantics, existing safeguards and counterexamples. Prefer the smallest effective remedy. Check its regression risk and verify severity against actual consequences. Remove false positives and merge findings with the same cause.
