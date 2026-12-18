## Pi-Setup Optimization

These instructions are intended to be used sometimes in an
iterative loop, where improvements from this iteration
accelerate the the next iteration. This will require deploying
locally the changes and restarting pi agent.

- Analyze telemetry traces and the pi-setup environment to
  determine the highest benefit change that can improve harness
  performance.
- Performance is measured as a balance of:
  - Model cost and token overhead
  - Latency
  - Solution velocity
  - Unneeded user prompts pausing work

Consider the simplest solutions first with highest benefit. Removal
or simpliciation is better than adding complexity to the implementation.
As improvements are made, less telemetry evidence may be available.
But, I still think it will be possible to find improvements,
accouting for things obviated by recent changes.

Keep in mind this is a project that defines the harness environment
that is also used to develop the project. It is imporant to keep that
distinction clear.
