# 3. Reuse assessment: AIST repository vs. the proposed TSN IP core

**Assessment date:** 2026-12-16

**Source boundary:** the current `ankiiiii1/tsn_switch` checkout is README-only. The useful RTL discussed here is in the separate `CCIRT/aist-tsn-switch` snapshot `58fd4da3259dabef3b3cfcc829189388ef058414`; it is not currently part of this branch. See [document 1](REPO_CONTENTS_AND_VERILOG_REVIEW.md) for the inventory and [document 2](TSN_SWITCH_ARCHITECTURE.md) for the module diagrams.

## Short answer

The AIST switch repository is a **strong reference for two specific shapers—CBS and ATS—and for the surrounding Layer-2 switch datapath**. It is **not** a complete, drop-in TSN IP core satisfying the full project statement. In particular, its timer is a local free-running counter, not an IEEE 802.1AS/gPTP-synchronized clock; it does not implement a time-aware GCL (802.1Qbv); and it does not by itself provide stream admission/reservation or a formal end-to-end latency guarantee.

The repository actually linked in this branch contains no Verilog to reuse. If AIST is the intended starting point, first pin/import the real switch source (and its dependencies) into the project in a license-compliant way, then reuse selected modules behind a clean, MAC-independent interface.

## Capability and fit matrix

| Project requirement | What the separate AIST switch provides | Fit for this project | What remains |
|---|---|---|---|
| Guaranteed bandwidth | CBS credit logic (`credit_based_shaper`) and ATS per-flow committed rate/burst state (`process_frame`); the switch docs identify IEEE 802.1Q-2022 CBS 8.6.8.2 and ATS 8.6.11. It applies CBS/ATS to the documented high-priority classes (TC6/TC7). | **Partial / good starting point.** It has useful shaping algorithms and configuration registers. | Add a service/admission policy and configuration model that can establish the requested per-stream/per-egress bandwidth. Independently verify rate units, line-rate overhead, credit saturation, parameter limits, and corner cases against the normative requirements. Decide policy for oversubscription and unknown flows. |
| Bounded latency | ATS computes ET, rejects frames whose eligibility delay exceeds a configured MaxResidenceTime, checks eligibility against a supplied timer, and can select the minimum ET. The switch also has non-preemptive strict-priority arbitration. | **Partial.** There are latency-oriented mechanisms, but a configured drop threshold is not proof that every accepted frame meets an end-to-end bound. Strict priority can starve lower classes, and packet serialization/FIFO/MAC delays still count. | Add synchronized time-aware scheduling (for example an 802.1Qbv GCL), guard-band or frame-preemption policy where needed, queue/port admission, and a worst-case latency model across all hops and buffers. Define whether the product drops late frames or guarantees delivery by a deadline. |
| Synchronization | `reference_timer.v` is a 72-bit local counter with a fixed increment per clock, reset to zero. | **Not provided.** | Implement or integrate an IEEE 802.1AS/gPTP-compatible time source/clock interface: set/step/adjust, rate correction, synchronization status/lock, holdover, rollover behavior, and a clear timestamp-domain contract. Feed the synchronized time to ATS/Qbv/CBS-related timing. |
| Traffic shaping | CBS is implemented in Verilog; ATS includes flow classification, rate/burst calculation, ET queues/checks, and selection. | **Good partial coverage.** The most directly reusable parts are the core shapers and their module tests. | Add any required shapers not present in the target scope—especially time-aware gates if bounded latency is required—and make shaping selectable/configurable per traffic class or stream. The CBS module's gate input is not itself a GCL. |
| Modular/reusable RTL | The upstream switch has 27 canonical RTL files, IP-XACT/Vivado wrappers, AXI4-Stream datapaths, and AXI4-Lite configuration. | **Moderate.** Algorithms are separated into modules, but the design is an FPGA switch solution with board/vendor integration, duplicate packaged copies, and fixed assumptions. | Keep one canonical source copy; parameterize port count, number of classes/flows, widths, queue depths, time units, reset/clock behavior, and feature enables. Provide a vendor-neutral integration wrapper and documented module contracts. |
| Existing Ethernet MAC compatibility | Internal packet boundary is AXI4-Stream: 8-bit at the documented 1-GbE targets and 64-bit at the 10-GbE target. Actual board designs use Xilinx/third-party MAC components. | **Partial.** AXI4-Stream is a useful integration point, not universal compatibility by itself. | Define a stable MAC-side AXI-Stream contract including `TKEEP`, `TLAST`, error/FCS treatment, `TUSER`/`TDEST`, reset polarity, clock domain, and backpressure. Provide thin wrappers for the intended MACs and isolate vendor primitives/IP. Compile and test each target width. |
| IEEE alignment | Upstream documents explicitly cite the CBS and ATS clauses in IEEE 802.1Q-2022. | **Useful design reference, not a project conformance certificate.** | Build a clause-to-RTL traceability matrix, golden models, directed corner tests, and interoperability/conformance evidence for the exact parameterized design. Document deviations and assumptions. |

## What to reuse, and how

### High-value algorithmic building blocks

1. **CBS core — `device/rtl/src/cbs/credit_based_shaper.v`**
   - Reuse as a reference/initial implementation of one class's credit gate.
   - Wrap it with a per-egress/per-class FIFO and a configuration/validation layer.
   - Verify the signed credit update, idle reset condition, frame-continuation rule, 24-byte L1 offset, integer scaling/units, limits, reset values, and behavior when parameters change while active.
   - Keep the class priority arbiter separate; the shaper decides eligibility, while `ethernet_frame_arbiter.v` chooses between eligible whole frames.

2. **ATS process-frame core — `device/rtl/src/ats/process_frame.v`**
   - Reuse the per-flow bucket-empty and shared group-eligibility state as a study/reference for ATS ProcessFrame.
   - Preserve clear units: the module documents committed-information-rate inverse in ps/byte, burst size in bytes, timestamps in ps, and a shared MaxResidenceTime.
   - Decide whether shared MaxResidenceTime is suitable; the current documentation says it is shared between flows, not per flow.
   - Verify the `ET=0` rejection convention, arithmetic saturation, flow-0 handling, table reset behavior, and frame-size accounting.

3. **ATS support — `detect_flow.v`, `get_frame_length.v`, `reference_timer.v`, `et_checker.v`, `et_gate.v`, `et_arbiter.v`, `set_timestamp.v`, `separate_timestamp.v`, `connect_timestamp.v`, and `et_deadline.v`**
   - These form useful examples of flow-ID generation, byte-count/length input, internal timestamp tagging, eligibility checks, min-ET selection, and metadata removal.
   - Do not take the existing timer as synchronized time; replace/abstract it behind a shared time service.
   - Expand or replace the flow parser if the target needs IPv6, IPv4 options, multiple VLAN tags, non-TCP/UDP flows, or configurable match keys.
   - Compile and simulate both 8-bit and 64-bit paths. The 64-bit append logic in `set_timestamp.v` needs special review in this upstream snapshot (see document 1).

4. **Switch datapath helpers — `channel_in_opt.v`, `ethernet_frame_dropper.v`, `add_tdest_from_vlan_tag.v`, and `ethernet_frame_arbiter.v`**
   - Reuse if the project needs an L2 switch, PCP-based traffic classes, FDB requests, frame-safe drops, and fixed-priority packet arbitration.
   - These blocks are not required for a standalone MAC-attached TSN endpoint/shaper. Keep switch/FDB functions optional so the TSN scheduling core remains reusable.
   - `channel_in_opt` expects an external FDB service; it is not a self-contained learned switch table. Its status outputs are currently zero.

5. **Control-plane/test infrastructure — `axi4_lite_slave.v`, `axi4_lite_slave2.v`, `axi4_lite_slave_if.v`, and upstream testbenches**
   - Use as patterns for a register map and module-level AXI-Stream tests.
   - For a new register interface, propagate byte strobes and define atomic multiword timestamp/rate updates; the `axi4_lite_slave_if` local bus does not expose `WSTRB`.
   - Treat upstream testbenches as a base, not proof of full protocol or IEEE compliance. Add assertions and cases for backpressure, frame boundaries, overflow, reset mid-frame, invalid configuration, concurrent register access, and time rollover.

### Supporting repositories outside this checkout

- **AIST EFCC** is a promising hardware traffic-generation and timestamp-capture tool for measuring rate, burst, loss, and latency. It can support system-level validation, but it is a separate project—not part of the local checkout or a substitute for self-checking RTL tests.
- **AIST ATS Endpoint** can help generate ATS flows and exercise a switch in a host/NIC setup. It is host-side code, not a hardware IP core.
- The actual switch repository has three submodule dependencies (`eth_switch`, `plget`, `xg_mac`) and board/vendor IP. Audit the pinned submodule source and licenses before copying the whole design. The switch repo itself has an MIT `LICENSE`; the current local overview repo does not.

## Gaps that must be closed for the stated project scope

### 1. Synchronized time service

Replace the direct fixed-step counter dependency with a time-service interface shared by all scheduled blocks. At minimum, define:

- time format, width, units, resolution, rollover and wrap-safe comparisons;
- input from an 802.1AS/gPTP synchronization subsystem or an external synchronized clock;
- controlled set/step/rate adjustment and status/lock/holdover behavior;
- a single timestamp domain for arrival times, eligibility times, GCL base times, and measurement points; and
- reset/clock-domain crossing rules so a CDC FIFO is not mistaken for clock synchronization.

The AIST 72-bit counter is useful as a local simulation/bring-up time source, but it cannot satisfy the synchronization requirement as-is.

### 2. Deterministic schedule for bounded latency

If the core must provide a hard deterministic latency bound, add a synchronized time-aware scheduler (for example an IEEE 802.1Qbv-style GCL) or another explicitly justified schedule. Define a gate list/base time/cycle policy, queue association, gate transitions, guard bands, and behavior at cycle boundaries. Evaluate whether frame preemption is needed to reduce blocking from a lower-priority frame. Include the MAC pipeline, CDCs, queues, arbitration, serialization, and every hop in the worst-case delay budget.

ATS MaxResidenceTime is a useful per-frame policing/drop limit; it does not make the design deliver every frame within that limit. The current fixed-priority arbiters are non-preemptive and can starve lower-priority traffic under sustained high-priority load, so a latency guarantee needs explicit admission and scheduling assumptions.

### 3. Bandwidth admission and enforcement

CBS and ATS can shape configured traffic, but the current repository does not supply a network admission controller that proves all requested rates are feasible on every egress link. Add a management/control policy that:

- validates configured idle slopes/CIRs against link rate and overhead;
- rejects oversubscribed stream/class configurations or documents the resulting service guarantees;
- defines how unknown/unmatched flows are treated;
- monitors queue occupancy, credit, drops, and rate; and
- prevents unsafe live reconfiguration or applies changes atomically at a defined time.

### 4. Portable MAC/RTL packaging

Create a stable, vendor-neutral interface around the shapers and time service. Avoid putting PHY/MAC implementation, FDB, transceiver, and board-specific constraints inside the core. Provide explicit wrappers for target MACs and keep optional features (`CBS`, `ATS`, `Qbv`, L2 switch/FDB) as separable modules. Choose a single source-of-truth location rather than maintaining the current duplicate `device/rtl/src` and `device/ip` Verilog copies by hand.

### 5. Verification and evidence

Extend the existing module tests with:

- protocol assertions for AXI4-Stream stability under backpressure and correct `TKEEP`/`TLAST` handling;
- reference-model comparisons for CBS credit and ATS ProcessFrame state;
- multi-flow/multi-class contention and priority starvation tests;
- time sync offset/frequency/rollover tests and simultaneous schedule-boundary tests;
- worst-case queue/CDC/MAC latency calculations and hardware measurement using EFCC; and
- synthesis/resource/timing checks at each supported data width, port count, and FPGA target.

The upstream project documents IEEE clause alignment and contains Icarus/PCAP testbenches, but no test execution or independent conformance result is claimed in this audit.

## Recommended staged implementation plan

1. **Fix the repository boundary first.** Decide whether to add the actual AIST switch source as a pinned submodule or selectively vendor the modules. Preserve upstream MIT notices and audit each submodule/vendor IP. Do not treat the README-only checkout as an RTL baseline.
2. **Freeze the target contract.** Specify port count, line rates, MAC AXI-Stream widths, traffic classes, supported frame formats, timestamp resolution, maximum MTU, latency objective, and which IEEE functions are in scope.
3. **Build a vendor-neutral datapath shell.** Define ingress/egress AXI-Stream contracts, configuration/status buses, resets/clocks, and a single authoritative register map. Test the shell with a simple MAC/traffic-source model.
4. **Port and verify one shaper at a time.** Start with CBS if the goal is rate shaping; add ATS where per-flow asynchronous shaping is required. Add the same reference-model tests for each; do not assume a module's IEEE claim automatically proves the new integration.
5. **Add synchronized time and deterministic scheduling.** Integrate 802.1AS/gPTP time, then add the GCL/time-aware scheduler if hard latency bounds are part of the deliverable. Define and test the complete end-to-end delay budget.
6. **Validate under contention and on hardware.** Run simulation, lint, synthesis, timing closure, and board-level tests. Use EFCC for independent frame-rate/timestamp measurements and the ATS endpoint tooling where useful.

## Bottom line

Use the separate AIST switch as a **reference implementation and possible donor for CBS/ATS datapath modules**, not as the complete project deliverable. The current linked repository itself has no Verilog. To meet the stated goal, the largest new design work is synchronized time, deterministic scheduling/latency proof, admission/control policy, generic MAC integration, and a reproducible verification/conformance plan.

## Related deliverables

- [1. Repository contents and Verilog-file review](REPO_CONTENTS_AND_VERILOG_REVIEW.md)
- [2. Architecture and module-connection diagrams](TSN_SWITCH_ARCHITECTURE.md)
