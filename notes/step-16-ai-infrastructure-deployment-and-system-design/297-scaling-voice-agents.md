# How do you scale a voice AI agent to thousands of concurrent calls?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/scaling-voice-agents)

## TL;DR
Scale by running many small identical workers that each handle a fixed number of calls, sending each new call to a worker with free room (a sticky dispatcher), and autoscaling workers on live calls versus total room. Every dependency in the chain (phone lines, STT, LLM, TTS) must handle the same concurrency, since the smallest limit in the chain is the system's real capacity.

## Key Concepts
- **Concurrent calls** — calls live at the same moment. Daily total drives cost; concurrency drives how big the system must be at peak (e.g. 100,000 calls/day but 3,000 live at 10 AM Monday).
- **Pipeline** — STT (speech to text) -> LLM (decides reply) -> TTS (text to voice).
- **Call state** — what the agent remembers in the call (conversation, details given, current task step).
- **Worker** — process handling the full life of a call: receives audio, runs VAD, talks to STT/LLM/TTS, sends audio back.
- **Horizontal scaling** — add more same-size workers instead of a bigger one.
- **Dispatcher** — service that assigns each new call to a worker with room; call stays sticky to it.
- **Autoscaling / scheduled scaling** — add or remove workers by load / ahead of known busy hours.
- **Warm workers** — already started, zero calls, ready for bursts.
- **Draining** — removing a worker without dropping calls.
- **SIP trunk / channel** — phone-carrier connection and its per-call slots.
- **p95 latency** — time within which 95 of 100 replies arrive.

## How It Works

### Why a call is not a web request
- Long (3, 10+ minutes), real-time (audio chunks ~20 ms; a one-second pause means silence or broken audio), has memory (call state), uses many services at once.
- So a call is a long-running session that must stay on one server from start to end, not a request any server can pick up.

### Worker capacity
- A worker mostly waits on external STT/LLM/TTS, but per call it still does CPU work: decoding/encoding phone audio, VAD on every frame, turn-detection model, optional noise suppression.
- Too many calls -> CPU busy, frames delayed, choppy audio.
- Find the limit by testing: 1, 5, 10, 20 calls; watch CPU/memory and the delay from user stops speaking to agent starts replying. When delay starts to grow, that is the limit; set the real cap a bit below (slows at 25, cap at 20).
- 4 calls per worker -> 1,000 workers = 4,000 calls.

### Dispatcher
- Workers keep reporting active calls. Decision is made once, at call start; all audio then goes to that worker (state lives there). Unlike a web load balancer that spreads every request.
- Logic: keep healthy workers with `active_calls < max_calls`; if none, reject the call (no overload); else pick the least loaded by `active_calls / max_calls` and start the session.
- Example: Worker 1 at 20/20 (full) is skipped; Worker 3 at 5/20 gets the call.

### Autoscaling
- Load swings (few calls at 3 AM, huge at 10 AM). Peak-sized fleet wastes money; too small rejects calls.
- Watch live calls versus total room, not only CPU.
- Example: 100 workers x 20 = 2,000 room. Add above 70% used, remove below 40%. At 1,400 live calls (70%) start adding; the remaining 30% is buffer while new workers start.
- New workers take seconds to minutes (start, load VAD and turn-detection models, open connections). So keep warm workers, and use scheduled scaling before known peaks.

### Draining
- Stopping a worker with 15 live calls drops them. Instead: (1) tell dispatcher to stop sending new calls, (2) let current calls finish, (3) shut down at zero calls.
- Set a max drain wait (e.g. 30 minutes). Same method for deploys: start new-version workers, drain old ones.

### STT, LLM, TTS limits
- 3,000 calls = up to 3,000 STT streams, an LLM request per turn end, TTS for every spoken reply. E.g. STT cap of 500 streams means call 501 gets no transcription whatever the worker count.
- Check: STT max concurrent streams; LLM requests/min and tokens/min; TTS max concurrent generations. Ask for raised limits early; keep a fallback provider (switch the call to a second STT if refused).
- Self-hosted models: limit is GPU capacity. Batching serves many calls together, but bigger batches slow each reply, so keep batches small for low delay and add GPUs.
- These services often break before workers do.

### Phone lines
- Real calls come via carrier over a SIP trunk; each trunk has limited channels. With 1,000 channels, call 1,001 is rejected (busy tone) even with ample workers and AI capacity.
- Buy enough channels for peak plus extra; many teams use more than one carrier.
- Capacity = smallest limit in the chain, so grow all together.

### State outside the worker
- Crash mid-20 calls loses in-memory state. Save important state (conversation, details, task step) to a fast shared store like Redis after every turn.
- Dispatcher moves a reconnectable call to another worker, which loads state ("Sorry, we got disconnected... you were telling me your account number"). Also helps human transfer, who can read what happened.

### Multiple regions
- Distance adds delay to every reply (India caller, US workers). Run workers in several regions; dispatcher sends to nearest region with room; co-locate STT/LLM/TTS with workers. Also protects against a regional outage.

### Load testing
- Fake callers: start a call, play a recorded line ("I want to check my account balance"), measure reply time.
- Ramp 100 -> 500 -> 1,000 -> 3,000 -> a bit above target. Watch reply delay, failed/rejected calls, worker CPU/memory, provider errors.
- Look at tails, not averages: average 800 ms but 5 in 100 replies at 4 s is a bad experience, hence p95.
- Test bursts (1,000 calls in one minute) to check warm workers and autoscaling.
- Find which limit breaks first, fix, retest until target is met.

## Diagram(s)

### Dispatcher with sticky calls
```mermaid
flowchart TD
    A["New call"] --> B["Dispatcher"]
    B --> C{"Healthy worker<br/>with free room?"}
    C -->|"no"| D["Reject call"]
    C -->|"yes"| E["Pick least loaded worker"]
    E --> F["Worker runs call<br/>until it ends"]
    F --> G["STT, LLM, TTS services"]
    F --> H["Save call state<br/>to Redis each turn"]
```

### Chain of limits and draining
```mermaid
flowchart TD
    A["Phone carrier channels"] --> B["Dispatcher"]
    B --> C["Workers: calls per worker x workers"]
    C --> D["STT, LLM, TTS provider limits"]
    E["Worker marked draining"] --> F["No new calls"]
    F --> G["Live calls end"]
    G --> H["Zero calls: shut down"]
```

## Trade-offs & Pitfalls
- Too many calls per worker -> choppy audio; set the cap below the measured limit.
- Peak-sized fleet wastes money; undersized fleet rejects calls; new workers are slow to start (use warm workers and scheduled scaling).
- Stopping workers abruptly drops live calls; drain instead.
- Provider limits (STT streams, LLM tokens/min, TTS concurrency) and SIP channels can cap you before workers do.
- Bigger GPU batches raise throughput but slow each reply.
- State only in worker memory is lost on crash.
- Far-away regions add delay to every reply.
- Averages hide slow calls; track p95.

## FAQ
- **Why one worker per call?** State lives there; dispatcher picks once and keeps the call sticky.
- **What are warm workers?** Started, idle workers that absorb bursts while autoscaling starts more.
- **All workers full?** Reject the new call rather than overload; autoscale early (e.g. above 70% used).
- **STT refuses a stream?** Switch that call to a second provider; get limits raised in advance.
- **Why p95 over average?** Average hides slow replies; p95 shows them.

## Key Takeaways
- Calls are long, real-time, stateful sessions, so scale with many small identical workers (horizontal), not one big server.
- Find per-worker capacity by testing and set the cap below the point where reply delay grows.
- The dispatcher assigns once and keeps calls sticky; rejects when nothing has room.
- Autoscale on live calls versus total room (e.g. add above 70%, remove below 40%), with warm workers and scheduled scaling.
- Drain workers (stop new calls, wait for zero) for scale-down and deploys.
- Capacity equals the smallest limit across carrier, workers, STT, LLM, TTS; grow them together and keep fallbacks.
- Save call state in Redis after every turn and run multiple regions for resilience and low latency.
- Load test with fake callers and bursts, judging by p95.
