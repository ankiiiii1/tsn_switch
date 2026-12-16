# 1. Repository contents and Verilog-file review

**Audit date:** 2026-12-16 (UTC)

**Purpose:** establish what is actually in the linked checkout, then document the Verilog in the separate AIST switch repository that the README points to.

## Executive finding: the linked checkout contains no RTL

The repository currently checked out as `ankiiiii1/tsn_switch` at commit `34271eb9fc49ef4b8d2fec4e074460229c48afdd` contains exactly one tracked file: `README.md`. It has **zero `.v`, `.sv`, `.vh`, or `.svh` files**, no build scripts, no tests, no submodules, and no `LICENSE` file. The README describes the AIST-TSN project and links to other repositories; it does not vendor their source.

That means there are no Verilog modules in the *current checkout* to explain or synthesize. To answer the intended design question as usefully as possible, I separately inspected the linked AIST switch source at the immutable snapshot below. It is a **separate upstream repository**, not a directory or submodule in this branch.

| Scope | Snapshot inspected | Contents relevant to this report |
|---|---|---|
| Current checkout | `ankiiiii1/tsn_switch` @ `34271eb9fc49ef4b8d2fec4e074460229c48afdd` | One tracked file (`README.md`); no HDL |
| Linked switch source | [`CCIRT/aist-tsn-switch` @ `58fd4da3259dabef3b3cfcc829189388ef058414`](https://github.com/CCIRT/aist-tsn-switch/tree/58fd4da3259dabef3b3cfcc829189388ef058414), commit dated 2026-09-09 | 4,075 tracked paths; 27 canonical RTL source files, 30 packaged copies under `device/ip`, and 21 HDL test/support files (78 HDL-family files total) |
| Other project linked by README | [`CCIRT/aist-tsn-efcc` @ `62069ba81aa2d524dcb4c69455fc65527329c373`](https://github.com/CCIRT/aist-tsn-efcc/tree/62069ba81aa2d524dcb4c69455fc65527329c373) | Separate FPGA frame-crafter/capture project; useful as a traffic generator and measurement aid, not the switch RTL itself |
| Other project linked by README | [`CCIRT/aist-tsn-atsep` @ `920eeaa064e6be1f16bee9826f7a2f633289f2d3`](https://github.com/CCIRT/aist-tsn-atsep/tree/920eeaa064e6be1f16bee9826f7a2f633289f2d3) | Separate ATS endpoint software/evaluation project; it contains no Verilog/SystemVerilog in that snapshot |

The source file descriptions below are for the `CCIRT/aist-tsn-switch` snapshot, not for files present in `ankiiiii1/tsn_switch`.

## What the one local file contains

### `README.md`

This is an overview page for **AIST-TSN**, a collection of separate AIST research/design projects. It:

- describes TSN and the collection's aim to provide reusable FPGA/ASIC design assets;
- links to **AIST TSN Switch** (the relevant FPGA Layer-2 switch, with CBS and ATS variants), **AIST EFCC** (Ethernet frame generation/capture/measurement), and **AIST TSN Endpoint** (ATS endpoint implementation/software);
- lists publications, contact information, and project acknowledgements; and
- states that the repository is released under MIT and links to `LICENSE`.

**Repository hygiene issue:** the linked checkout has no `LICENSE` file, so that README link is unresolved in this snapshot. The separate switch repository does contain an MIT `LICENSE`; the current checkout does not. Check each external dependency's license separately before reusing or redistributing any code.

## External AIST TSN Switch: design scope and source layout

The separate switch repository is an FPGA Layer-2 switch design with CBS and ATS variants. Its documentation describes 1-GbE designs on KC705/ZedBoard and 10-GbE designs on U45N, with a 72-bit internal time representation for ATS. The RTL datapath is AXI4-Stream: 8-bit in the 1-GbE design and 64-bit in the 10-GbE design. The repository is not a single portable top-level RTL module: custom IP is packaged in `device/ip`, canonical source is under `device/rtl/src`, tests are under `device/rtl/test`, and board integration is assembled with Vivado block-design Tcl/IP and vendor components.

At the audited snapshot, the HDL-family file count is:

- `device/rtl/src`: 27 `.v` files containing 46 Verilog module definitions;
- `device/ip`: 30 `.v` files, byte-for-byte copies of the corresponding canonical source files at this commit;
- `device/rtl/test`: 19 `.v` testbench/helper files, one `.sv` testbench, and one `.vh` include (21 files total).

I describe the function of each canonical RTL file once below, then list all of the packaged copies and test/support files by path. This avoids pretending the duplicate IP copies are independent implementations.

### A. ATS datapath RTL — `device/rtl/src/ats/`

| File | Modules and function | Place in the larger design |
|---|---|---|
| `connect_frame_length.v` | `connect_frame_length` multiplexes a frame-length AXI-Stream token ahead of the Ethernet-frame stream. It waits for the length token handshake, then forwards the complete frame with backpressure and `TLAST` preserved. | Converts a frame plus sideband length into a serialized internal stream for downstream logic that consumes the length before the frame. It is an adapter, not the length calculator. |
| `connect_timestamp.v` | `connect_timestamp` pairs a timestamp token with a frame. A nonzero timestamp is supplied to `set_timestamp` and appended to the frame; a zero timestamp is treated as a discard indication and the frame is drained rather than forwarded. | Joins the timestamp sideband to the data path and provides a drop point for a rejected frame. |
| `detect_flow.v` | Contains six modules: `detect_flow_parse_header` passes the frame while extracting IPv4 source/destination addresses and TCP/UDP source/destination ports; `detect_flow_match_flow` compares that tuple against configured entries in batches controlled by `FLOW_MATCH_RATE`; `detect_flow_core_legacy` is the older inline parser/matcher for 8-bit data; `detect_flow_core` selects the optimized or legacy implementation; `detect_flow_register` exposes the flow table through AXI4-Lite; and `detect_flow` combines core plus registers. Zero-valued tuple fields are wildcards. The documented configuration has flow IDs 0–15, with 0 as the unmatched/default result and configured matches taking IDs 1–15. | Adds the flow ID needed by ATS per-flow state. The parser recognizes untagged or single VLAN-tagged IPv4 TCP/UDP using fixed header offsets; it is not a general IPv6, arbitrary-L2, or IPv4-options parser. |
| `et_arbiter.v` | Contains `et_selector`, `et_reader`, and `et_arbiter`. The selector is a pipelined 8-way minimum-eligibility-time tournament; invalid inputs are treated as the largest timestamp. The reader requests/consumes the selected timestamp. The top arbiter then muxes the selected AXI-Stream frame and holds that selection through the end of the frame. | Implements earliest-eligibility-time selection across active ATS input queues, followed by packet-granular transfer. `NUM_INPUT_PORTS` limits which of the eight ports are active. |
| `et_checker.v` | Accepts an eligibility-time token, compares it with `transmission_selection_timer_with_delay`, and emits the token only after the comparison condition (`ET < timer-with-delay`) is met. | A timestamp-only eligibility check used by the ATS scheduler; it does not carry Ethernet payload. |
| `et_deadline.v` | Accepts a frame and its eligibility-time token, joins them in order, and emits both when the token is nonzero. A zero token causes the frame to be consumed/dropped. It holds output valid/data under backpressure. | Carries the scheduler result alongside the frame and propagates `process_frame`'s zero-means-drop result. Despite the filename, this module itself does not calculate the ATS eligibility time. |
| `et_gate.v` | Stores an eligibility-time token, waits until it is earlier than the supplied transmission-selection timer, then passes the frame until `TLAST`. | A per-queue time gate: it controls when an already-queued frame may leave. It uses a supplied timer; it is not a gPTP/802.1AS synchronizer. |
| `get_frame_length.v` | Transparent AXI-Stream frame forwarder plus a byte counter. It counts valid bytes using `TKEEP`, emits a frame-length token after the final beat, and supports subtracting an appended timestamp footer. The default L1 offset is 24 bytes (FCS, preamble/SFD, and interpacket gap accounting as documented). | Supplies the frame-size input to ATS's rate/burst calculation; it does not buffer/rewrite the frame. |
| `process_frame.v` | Contains `process_frame_core`, `process_frame_register`, and top `process_frame`. The core receives flow ID, arrival time, and L1 frame length; it maintains per-flow bucket-empty state plus a shared group eligibility time; calculates the ATS eligibility time using committed-information-rate inverse and committed-burst-size settings; saturates timestamp arithmetic; and returns zero when the configured maximum-residence constraint is exceeded. The register module exposes per-flow rate/burst values and shared maximum residence time through AXI4-Lite. | This is the main ATS algorithm/state block, documented against IEEE 802.1Q-2022 8.6.11.3 `ProcessFrame(frame)`. It produces the ET token used by the queue/gate/arbiter path. |
| `reference_timer.v` | `reference_timer` is a parameterized unsigned 72-bit free-running counter. It resets to zero and increments by `CLOCK_PERIOD_PS` every clock (default 8,000 ps, matching 125 MHz; the 10-GbE design uses 6,400 ps at 156.25 MHz per its docs). | Provides local time to timestamping and ATS gates. It has no external time-of-day load, rate adjustment, grandmaster input, or clock-synchronization servo. |
| `separate_timestamp.v` | Contains `separate_timestamp_core` and wrapper `separate_timestamp`. It removes a timestamp trailer from the frame and emits it on a sideband AXI-Stream. It handles narrow and wider `TDATA`/`TKEEP` alignment; an optimization option uses two cores in a ping-pong arrangement. | Removes internal ATS metadata before the frame reaches the MAC. The trailer is internal framing metadata, not an Ethernet-standard field. |
| `set_timestamp.v` | `set_timestamp` captures the supplied timer when the first accepted beat of a frame arrives, then appends that timestamp after the frame. It has a byte-wide path and a wider-data path that uses a shift buffer and `TKEEP` to handle the final partial word. | Adds arrival-time metadata to a frame for ATS processing. The timer is local and the module does not synchronize it. |

### B. CBS / switch-support RTL — `device/rtl/src/cbs/`

| File | Modules and function | Place in the larger design |
|---|---|---|
| `add_tdest_from_vlan_tag.v` | Contains `add_tdest_from_vlan_tag_core`, `_register`, and top `add_tdest_from_vlan_tag`. It inspects the early Ethernet bytes for a single VLAN-style tag (the code checks TPID `0x8100`/`0x9100`), maps PCP 0–7 through configurable 3-bit entries, and emits the result on `TDEST`; untagged frames use a configurable default. An AXI4-Lite register bank controls the mapping. | Classifies frames into the switch's traffic-class/priority streams. The mapping is configurable; this parser is not a complete VLAN stack parser. |
| `axis_stream_detector.v` | A combinational AXI4-Stream pass-through that also exposes `streaming` (a valid/ready handshake) and `streaming_with_last` (handshake on a final beat). | Lightweight handshake/event observation for surrounding datapath/control logic. |
| `channel_in_opt.v` | Contains `channel_in_opt`, `channel_in_receiver`, `channel_in_fifo`, `channel_in_regular`, `channel_in_broadcast`, and `channel_in_mux`. The receiver buffers enough header bytes to identify source/destination MAC addresses and requests an external filtering-database lookup. The regular path forwards according to the returned port; the broadcast path stores and replays a frame to all non-ingress ports; the mux serializes the two paths. A small FIFO decouples the parser and lookup latency. Status outputs are tied to zero in this implementation. | Ingress half of the Layer-2 switch. It relies on an external FDB/table service; the full FDB implementation is not this file. It routes frames toward egress-port/priority queues. |
| `credit_based_shaper.v` | Implements one AXI-Stream CBS gate with signed 32-bit credit, `idle_slope`, `send_slope`, `max_credit`, and `min_credit`. Transmission is allowed when credit is nonnegative or a frame is already in progress, so a frame is not interrupted. Credit is clamped at configured limits and reset to zero in the documented idle/gate condition. The default L1 length offset is 24 bytes. | Core CBS rate-shaping datapath, documented against IEEE 802.1Q-2022 8.6.8.2. The switch integration uses it for traffic classes 6 and 7; the module has a gate-status input but does not implement a GCL. |
| `dest_to_user.v` | Combinational AXI-Stream pass-through mapping `TDEST` to `TUSER`. | Adapts metadata conventions between the AIST logic and other IP. |
| `ethernet_frame_arbiter.v` | Selects among eight frame streams with fixed priority 7 down to 0. Once a stream wins, its selection is held until that frame's `TLAST`; optional `FRAME_GAP` inserts a gap. | Non-preemptive egress arbiter after per-traffic-class queues/shapers. Lower-priority traffic can wait behind higher-priority traffic. |
| `ethernet_frame_dropper.v` | Passes a frame normally, but if enabled and the downstream FIFO reports almost-full at the frame's first beat, accepts/drains the entire frame without forwarding any of its beats. | Prevents a partial packet from being written when there is insufficient downstream FIFO space. It is a frame-level backpressure/drop helper, not a TSN policer. |
| `extract_output_side_ready.v` | AXI-Stream pass-through that exposes downstream `TREADY` as `output_side_ready`. | Makes downstream readiness available to shaper/gate control logic. |
| `pulse_generator.v` | Contains `pulse_generator` and `pulse_generator_register`. It delays/filters selected input event bits, maps them to output pulse channels, and generates a programmable-width pulse; AXI4-Lite controls the selector and width. | Ancillary board/control utility, not the CBS/ATS packet scheduler. |
| `register_slice.v` | One-cycle register from `data_in` to `data_out`, parameterized by width; it has no AXI-Stream handshake or reset port. | Simple timing/pipeline helper, not a general elastic AXI register slice. |
| `user_to_dest.v` | Combinational AXI-Stream pass-through mapping `TUSER` to `TDEST`. | Inverse metadata adapter to `dest_to_user`. |

### C. Generic register/support RTL — `device/rtl/src/util/`

| File | Modules and function | Place in the larger design |
|---|---|---|
| `axi4_lite_slave.v` | Generic AXI4-Lite register bank with configurable count/width, reset values, reads, and byte-strobe-masked writes. | Reusable control-plane storage for small register sets. |
| `axi4_lite_slave2.v` | Generic AXI4-Lite bank with separate write-register and read-register vectors. | Used by the GPIO/parameter wrapper where some registers are writable settings and others are read-only status. |
| `axi4_lite_slave_if.v` | AXI4-Lite protocol front end that converts bus transactions to local read/write address, enable, and data signals; it intentionally contains no register memory. | Shared bus adapter used by `detect_flow_register`, `process_frame_register`, and other custom register blocks. Its local interface does not carry `WSTRB`, so those users do not get byte-granular writes through this helper. |
| `axi_gpio_parameters.v` | Contains `axi_gpio_parameters` plus `read_usr_access`. The wrapper exposes a configurable processing-delay maximum through AXI4-Lite and can optionally expose Xilinx `USR_ACCESSE2` build metadata. | Board-oriented configuration/status utility. The `USR_ACCESSE2` primitive is FPGA-vendor-specific and must be isolated or replaced for a portable core. |

## All HDL files under the upstream `device/ip/` packages

These are Vivado IP-source copies, not additional independent algorithms. At commit `58fd4da...`, each file below was byte-for-byte identical to the canonical `device/rtl/src` source with the same basename (the AXI-Lite interface copies map to `device/rtl/src/util/axi4_lite_slave_if.v`). The adjacent `component.xml`, XGUI Tcl, and IP metadata describe packaging and GUI parameters.

**ATS package copies (15):**

- `device/ip/ats/connect_frame_length/connect_frame_length.v`
- `device/ip/ats/connect_timestamp/connect_timestamp.v`
- `device/ip/ats/connect_timestamp/set_timestamp.v`
- `device/ip/ats/detect_flow/axi4_lite_slave_if.v`
- `device/ip/ats/detect_flow/detect_flow.v`
- `device/ip/ats/et_arbiter/et_arbiter.v`
- `device/ip/ats/et_checker/et_checker.v`
- `device/ip/ats/et_deadline/et_deadline.v`
- `device/ip/ats/et_gate/et_gate.v`
- `device/ip/ats/get_frame_length/get_frame_length.v`
- `device/ip/ats/process_frame/axi4_lite_slave_if.v`
- `device/ip/ats/process_frame/process_frame.v`
- `device/ip/ats/reference_timer/reference_timer.v`
- `device/ip/ats/separate_timestamp/separate_timestamp.v`
- `device/ip/ats/set_timestamp/set_timestamp.v`

**CBS package copies (13):**

- `device/ip/cbs/add_tdest_from_vlan_tag/add_tdest_from_vlan_tag.v`
- `device/ip/cbs/add_tdest_from_vlan_tag/axi4_lite_slave_if.v`
- `device/ip/cbs/axis_stream_detector/axis_stream_detector.v`
- `device/ip/cbs/channel_in_opt/channel_in_opt.v`
- `device/ip/cbs/credit_based_shaper/credit_based_shaper.v`
- `device/ip/cbs/dest_to_user/dest_to_user.v`
- `device/ip/cbs/ethernet_frame_arbiter/ethernet_frame_arbiter.v`
- `device/ip/cbs/ethernet_frame_dropper/ethernet_frame_dropper.v`
- `device/ip/cbs/extract_output_side_ready/extract_output_side_ready.v`
- `device/ip/cbs/pulse_generator/axi4_lite_slave_if.v`
- `device/ip/cbs/pulse_generator/pulse_generator.v`
- `device/ip/cbs/register_slice/register_slice.v`
- `device/ip/cbs/user_to_dest/user_to_dest.v`

**Utility package copies (2):**

- `device/ip/util/axi_gpio_parameters/axi4_lite_slave2.v`
- `device/ip/util/axi_gpio_parameters/axi_gpio_parameters.v`

For a maintained derivative, nominate one copy as the source of truth and generate/package the others from it; editing only one of these duplicate locations risks different simulation and Vivado behavior.

## All HDL test/support files in the upstream switch repository

The upstream unit tests use Icarus Verilog and generated PCAPs; the test documentation lists Python/Scapy, Icarus Verilog, and GTKWave. `device/rtl/CMakeLists.txt` creates build/run/display targets and VCD files. These are module-level tests, not a formal conformance suite.

**ATS testbenches (11):**

| File | Test focus |
|---|---|
| `device/rtl/test/ats/tb_connect_frame_length.v` | Ordering/handshake of length token followed by frame |
| `device/rtl/test/ats/tb_connect_timestamp.v` | Timestamp/frame joining and the timestamp adapter, including supported widths |
| `device/rtl/test/ats/tb_detect_flow.v` | Flow classification, VLAN/no-VLAN, TCP/UDP, optimized/legacy paths, and multiple data widths |
| `device/rtl/test/ats/tb_et_arbiter.v` | ET-based port selection and frame transfer |
| `device/rtl/test/ats/tb_et_deadline.v` | ET/frame association and zero-token drop behavior |
| `device/rtl/test/ats/tb_et_gate.v` | Frame gating against an eligibility timer |
| `device/rtl/test/ats/tb_get_frame_length.v` | Byte counting and sideband length generation |
| `device/rtl/test/ats/tb_process_frame.v` | ATS process-frame calculations/configuration |
| `device/rtl/test/ats/tb_reference_timer.v` | Local timer increment/reset behavior |
| `device/rtl/test/ats/tb_separate_timestamp.v` | Timestamp extraction and frame stream behavior |
| `device/rtl/test/ats/tb_set_timestamp.v` | Timestamp capture and trailer insertion |

**CBS/switch testbenches (6):**

| File | Test focus |
|---|---|
| `device/rtl/test/cbs/tb_add_tdest_from_vlan_tag.v` | PCP-to-`TDEST` mapping and register configuration |
| `device/rtl/test/cbs/tb_channel_in_opt.v` | The file contains benches for the input FIFO/receiver/regular forwarding pieces and their table-response behavior |
| `device/rtl/test/cbs/tb_credit_based_shaper.v` | Credit changes and frame transmission under configured slopes/limits |
| `device/rtl/test/cbs/tb_ethernet_frame_arbiter.v` | Fixed-priority arbitration and frame-granular selection |
| `device/rtl/test/cbs/tb_ethernet_frame_dropper.v` | Whole-frame dropping when the downstream FIFO is almost full |
| `device/rtl/test/cbs/tb_pulse_generator.v` | Register-programmed pulse selection/width |

**Shared test/support HDL (4):**

| File | Function |
|---|---|
| `device/rtl/test/util/compare_stream_with_pcap.v` | Compares a generated/output AXI-Stream frame against a PCAP reference |
| `device/rtl/test/util/fatal.vh` | Shared testbench fatal/assert helper include |
| `device/rtl/test/util/pcap_to_stream.v` | Reads PCAP frames and drives an AXI-Stream test input |
| `device/rtl/test/util/tb_axi4_lite_slave_if.sv` | SystemVerilog testbench for the AXI4-Lite local-interface adapter |

## Other important upstream contents and dependencies

- `docs/`: CBS/ATS specifications, block-level design notes, register/configuration guidance, and papers. The docs state CBS follows IEEE 802.1Q-2022 8.6.8.2 and ATS follows the 802.1Q-2022 ATS state machines/ProcessFrame procedure.
- `device/vivado/`: board-level Vivado Tcl designs for CBS/ATS and 1-GbE/10-GbE targets. This is where custom IP is connected to MAC, FDB, clock-domain, FIFO, and board IP; it is not a portable Verilog top module.
- `device/constraints/`, `cmake/`, `build_device.sh`: implementation constraints and build automation.
- `util/`: host-side Python/register configuration helpers for the switch.
- `evaluation/` and `evaluation2/`: experiments, analysis scripts, and stored result files; these are evidence/evaluation assets, not RTL.
- `.gitmodules`: the switch pins three external submodules (`eth_switch`, `plget`, `xg_mac`). Their pinned commit IDs are `5c934c323c8673e2cb905e6631407ad7458ce3cc`, `8bb19531936262d75a442c3d3651cfbcf722d856`, and `24325f218f65284fc0b682603ab5fed15f209502` respectively. Their contents and licenses need separate review; a non-recursive clone does not fetch them.
- The switch repository has an MIT `LICENSE`, but its hardware build also depends on vendor-specific AMD/Xilinx IP and board tooling. The upstream README calls out a TEMAC license for synthesis of the 1-GbE design.

## Accuracy notes / caveats from static review

1. **The local checkout is an index/overview, not the switch source.** A link in a README is not equivalent to vendored or pinned source.
2. **The upstream 10-GbE ATS port count is inconsistent in its docs:** `docs/ats-switch/specification.md` calls it an 8-port switch, while `docs/ats-switch/design_top_10g.md` describes a 4-port design. Verify the actual Vivado block design and intended board before relying on that number.
3. **Arrival-time point differs between docs and RTL.** The 1-GbE `docs/ats-switch/design_top.md` says the arrival timestamp is sampled on the final frame beat, but `set_timestamp.v` samples `ats_scheduler_timer` on the first accepted beat; the 10-GbE design notes also describe first-beat sampling. Resolve this before using AT/ET values for a conformance or latency claim.
4. **Wide datapath needs a real compile/synthesis check.** The non-8-bit branch of upstream `device/rtl/src/ats/set_timestamp.v` contains unusual concatenation/repetition expressions at the timestamp append assignments (lines 176 and 186 in the audited snapshot). Since 64-bit AXI-Stream is the 10-GbE target, compile and simulate that branch with the target toolchain before reuse; this audit did not run Icarus/Vivado.
5. **No build or simulation was run.** The current checkout has no HDL to build. The upstream test inventory was read, but passing results are not claimed here.
6. **Standards alignment is documented, not independently certified by this report.** The upstream specifications identify the relevant IEEE clauses; a project adopting the logic should build a clause-by-clause verification plan and test the exact integrated configuration.

## Related deliverables

- [2. Architecture and module-connection diagrams](TSN_SWITCH_ARCHITECTURE.md)
- [3. TSN IP-core reuse and gap analysis](TSN_IP_CORE_REUSE_AND_GAP_ANALYSIS.md)
