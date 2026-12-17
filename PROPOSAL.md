# A local voice interface for headless Linux

[Overview](README.md) · [First experiment](EXPERIMENT.md)

**Design proposal · 0.1**

A Linux distribution could offer a shared model as an optional user-space service. Applications could ship versioned companion packages that teach the service how to inspect, explain and operate them. The first target is a headless server with a microphone on an authenticated client, such as a phone.

The proposal makes two independent bets. Streaming speech and machine events might let a small local model respond usefully before a speaker finishes a request. Separately, application teams might be able to improve that model independently. Either idea would be worth testing even if the other fails.

## 1. Two clocks

A person can change their mind in half a second. A backup can run for hours. Both belong in the same conversation.

```mermaid
flowchart TD
    C["Authenticated voice client"] --> E["Streaming audio encoder"]
    E --> M["Local model"]
    S["Server events"] --> F["Filter and timestamp"]
    F --> M
    M --> V["Speech or text"]
    V --> C
    M --> P["Proposed operation"]
    P --> G{"Policy and current state"}
    G -->|Allowed| X["Scoped executor"]
    G -->|Needs consent| C
    G -->|Rejected| M
    X --> S
    C -->|Cancel| X
```

**Speech.** A causal encoder consumes sound as it arrives. A learned projection maps the audio features into the model's input space. The model can wait, ask a question, speak or emit a structured request while continuing to listen. Speech output is optional. A client can display text or send a notification instead.

**Machine state.** The server already knows the identity of a running job, its owner and whether it has finished. Supply that information directly. A small event service subscribes to relevant changes, assigns timestamps and sequence numbers, and coalesces repetitive updates. A gap in the sequence triggers a fresh snapshot. The model can request details when a summary is insufficient.

**Time.** Keep subscriptions in a durable scheduler. “Tell me when the backup finishes” can become a subscription keyed to the current job ID with an expiry time. It should distinguish success, failure and cancellation. The inference process can sleep while the scheduler waits. A reconnect should deliver a pending notification once.

There is no need to render a terminal window or sample a video feed. A typed tool can return a few fields from a service manager. A constrained command runner can cover gaps where a stable API is missing.

## 2. When is it safe to act?

In the [thumbnail example](README.md), the assistant may inspect authorised counters while listening. Once two jobs are in play, “pause it” leaves the target unclear. The executor receives no pause request. “Leave both running” invalidates any pending proposal and “tell me when” creates a watch.

Each proposed change carries the session, intent revision, target ID, observed state, expiry and a unique operation ID. A correction increments the revision. The executor checks the latest revision, permissions and target state immediately before committing a change. It rejects stale requests and deduplicates retries.

A separate stop control bypasses model inference. It cancels queued work and requests cancellation of active operations where supported. Completed changes may persist. The assistant must report what actually happened and offer a verified recovery option where one exists.

## 3. What the distribution would maintain

The distribution could publish a base checkpoint, the audio interface, a versioned tool protocol and an evaluation suite. Keeping inference in user space lets administrators update or remove it independently of the kernel.

An application team or a community maintainer could publish a companion package separately. Here is an illustrative manifest for a lab build. All names and revisions are examples.

```yaml
schema: 1
package: nginx-assistant
requires:
  application: nginx
  application_build: lab-17
  tool_protocol: 1
documentation: docs/
tools:
  - nginx.inspect_listeners
  - nginx.check_config
tests: tests/
adapter:
  format: lora
  base_revision: linux-base-lab-3
  tokenizer_revision: lab-3
  target_modules: [q_proj, v_proj]
  weights: nginx.safetensors
  evaluated_with: [systemd-assistant-lab-2]
```

A production manifest should pin the model and artefacts by digest and record provenance, licences, evaluation results and resource requirements. The tool names refer to locally approved implementations. Listing a tool grants no permission to invoke it.

| Event | Expected behaviour |
| --- | --- |
| Install | Register compatible tools and documentation. Load weights only when selected. |
| Application update | Check the tested build range. Disable incompatible components without delaying the application update. |
| Model update | Re-evaluate the adapters against the new checkpoint. Keep the prior compatible set available for rollback. |
| Removal | Unload the adapter, invalidate cached context and retire subscriptions tied to the removed component. |

A distribution release could publish a new compatibility report every time. A new checkpoint is worth shipping when measurements justify the training, testing and download costs.

## 4. Can separate teams teach one model?

For a compatible weight matrix, a candidate combination is

$$
W' = W + \sum_{i \in S} \alpha_i B_i A_i
$$

Each adapter contributes a low-rank update. The runtime selects a small set S for the current task. Adding the matrices is straightforward. Predicting how the combined model will behave is the research problem.

A first implementation could select adapters from the installed package inventory and the services named in a request. Keep the selection fixed during each inference segment. When switching, rebuild any cached model state that depends on the previous weights. Keep job IDs, tool results and pending actions outside that cache.

Compare simultaneous activation with letting each specialist answer a bounded question in sequence. If two adapters interfere, fall back to the base model with local documentation. An installation with hundreds of packages should not require hundreds of resident adapters.

## 5. Training and updates

Start from an existing tool-capable language model. One candidate experiment freezes both that model and a streaming audio encoder, then trains the projection on aligned speech and tool traces. If the projection alone fails to learn timing, compare limited fine-tuning with a separate turn-management model.

Generate traces in disposable virtual machines. Vary service names, ports, directory layouts, package versions and the timing of events. Include interrupted requests, ambiguous references, corrections and situations where waiting is the only acceptable outcome. Use consented human recordings for held-out speech tests, including Spanish and English. Keep speakers and scenario families separate across training and evaluation.

Score the resulting machine state and the action history. A model that stops a job and silently restarts it has failed a request to leave it running, even if the final snapshot looks right.

Package teams can contribute reproducible fixtures without training weights themselves. A distribution or independent lab could train from those fixtures, publish failures and rerun the suite on each release. Local paths, credentials and personal preferences stay outside shared weights.

## 6. Trust boundaries

- Bind permissions to an authenticated session. Voice recognition alone cannot authorise administration.
- Run inference without elevated privileges. Give a separate executor only the operations allowed by local policy. Start with read-only inspection.
- Treat logs, filenames, documentation and model outputs as untrusted data. Keep the policy engine independent of model weights.
- Require explicit confirmation on a trusted client for consequential changes. Bind approval to the exact target and operation and expire it after a correction.
- Verify package signatures and digests, review tool implementations, and test adapter behaviour in isolation. A valid signature identifies a source. It cannot certify behaviour.
- Keep raw audio ephemeral by default. Allow an administrator to inspect a redacted action history and disable the service entirely.

## 7. Related work and open questions

- [LoRA](https://arxiv.org/abs/2106.09685) describes the low-rank updates used here. [LoraHub](https://arxiv.org/abs/2307.13269) explores dynamic composition across tasks. How well does composition survive independent release schedules?
- [NemotronLabs VoiceChat](https://arxiv.org/abs/2609.21967) explores full-duplex speech and tool calling. Can a smaller system keep listening under heavy server load?
- [DebGPT](https://salsa.debian.org/deeplearning-team/debgpt) explores language models in the Debian terminal. [Ubuntu Inference Snaps](https://documentation.ubuntu.com/inference-snaps/) address local model distribution. Which existing packaging mechanisms could carry the companion manifest?

The proposed integration has no measured results yet. The [first experiment](EXPERIMENT.md) isolates the question that would most affect the cost of maintaining it.
