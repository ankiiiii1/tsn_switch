# 2. AIST TSN architecture and Verilog module connections

**Important scope note:** the current `ankiiiii1/tsn_switch` checkout is README-only. The diagrams below describe the *separate* `CCIRT/aist-tsn-switch` source at commit `58fd4da3259dabef3b3cfcc829189388ef058414`, which the local README links to. They are based on that repository's specifications, design notes, RTL, and Vivado integration files. They are logical architecture diagrams—not a claim that a matching portable top-level Verilog file exists in the local repository.

## 1. Where this repository sits in the AIST-TSN project

```mermaid
flowchart TD
    local["Current checkout: ankiiiii1/tsn_switch"] --> readme["README.md only<br/>AIST-TSN project overview"]
    readme --> sw["CCIRT/aist-tsn-switch<br/>Separate FPGA Layer-2 switch<br/>CBS and ATS variants"]
    readme --> efcc["CCIRT/aist-tsn-efcc<br/>Separate Ethernet frame crafter/capture<br/>Useful for traffic generation and measurement"]
    readme --> endpoint["CCIRT/aist-tsn-atsep<br/>Separate ATS endpoint software/evaluation<br/>No Verilog in audited snapshot"]
```

The first branch is the relevant starting point for switch RTL. EFCC is useful as an external test/measurement platform, while the endpoint repository can help exercise ATS traffic from a host. None of these external sources is included in the current checkout.

## 2. CBS switch: end-to-end data path

The CBS design is a Layer-2 switch. Each physical port has a MAC-side receive/transmit path; Ethernet frames are carried internally as AXI4-Stream. The FDB determines output ports, and the egress side classifies frames into traffic classes and shapes TC6/TC7 with CBS. Other traffic classes use strict-priority scheduling.

```mermaid
flowchart LR
    subgraph ingress[Ingress ports x4]
        phy["PHY / board interface"] --> macrx["Ethernet MAC RX<br/>remove preamble/SFD/PCS"]
        macrx --> rxbuf["AXI-Stream FIFO +<br/>whole-frame drop helper"]
    end

    rxbuf --> fdb["Layer-2 switch + FDB<br/>learn source MAC; look up destination"]
    fdb --> pcp["PCP-to-TC mapping<br/>add_tdest_from_vlan_tag"]
    pcp --> matrix["Destination-port / TC demux<br/>per-port / per-priority streams"]

    subgraph egress[Per egress physical port (replicated)]
        matrix --> queues["TC0..TC7 frame queues"]
        queues --> hi["TC7 and TC6<br/>credit_based_shaper"]
        queues --> lo["TC0..TC5<br/>no CBS shaper"]
        hi --> arb["8-input fixed-priority<br/>frame arbiter (7 highest)"]
        lo --> arb
        arb --> txfifo["Optional FIFO / clock conversion"]
        txfifo --> mactx["Ethernet MAC TX<br/>add preamble/SFD/PCS"]
        mactx --> txphy["PHY / link"]
    end

    csr["AXI4-Lite configuration<br/>CBS slopes/credits, PCP map"] -.-> hi
    csr -.-> pcp
    fdbsvc["FDB service / lookup table<br/>external switch IP"] -.-> fdb
```

### CBS data/decision flow

1. The MAC-side logic converts the PHY-facing interface to AXI4-Stream, strips/reattaches Ethernet line framing, and uses FIFO/drop logic for buffering and clock conversion.
2. The L2 switch learns source MAC addresses and consults the FDB for destination-port selection. Its switcher path then maps VLAN PCP to a 3-bit `TDEST` class and demultiplexes traffic into per-port/per-priority streams. Broadcast/replication and ordinary forwarding are handled by the switch input/fan-out logic.
3. Per-egress queues hold traffic classes 0–7. The documented CBS switch applies the credit-based shaper to TC6 and TC7; the other classes use strict priority.
4. `credit_based_shaper` updates credit using configured idle/send slopes and limits. It gates a queued stream and keeps a started frame intact. The egress `ethernet_frame_arbiter` chooses the highest-priority eligible class and locks the choice until the frame ends; therefore it is non-preemptive.
5. The selected stream traverses any configured FIFO/clock conversion and the MAC transmit path.

The CBS block has a `transmission_gate_is_open` input but does not itself provide a synchronized Gate Control List. That distinction matters if this design is extended to time-aware shaping.

## 3. ATS switch: end-to-end data path

The ATS design uses time and per-flow state to calculate an eligibility time (ET). The exact placement of ET calculation and arbitration differs between board implementations: the design notes describe KC705/U45N-style minimum-ET ordering and a resource-reduced ZedBoard implementation using round-robin selection; the ZedBoard also disables lower traffic classes 0–4. Treat the following as the **logical** path, not a fixed placement of every IP block for every board.

```mermaid
flowchart LR
    subgraph ingress[Ingress: each physical port]
        phy["PHY"] --> mac["MAC RX / AXI-Stream"]
        mac --> cls["PCP / traffic-class split<br/>TC7, TC6 use ATS"]
        cls --> lower["TC5 and below<br/>FIFO scheduler path"]
        cls --> setat["set_timestamp<br/>append arrival-time metadata"]
    end

    timer["reference_timer<br/>72-bit local counter"] --> setat
    setat --> flow["detect_flow<br/>IPv4 TCP/UDP four-tuple"]
    setat --> length["get_frame_length<br/>L1 size including configured offset"]
    setat --> atsep["separate_timestamp<br/>extract AT; pass frame"]
    flow --> proc["process_frame<br/>per-flow CIR/CBS state<br/>shared MaxResidenceTime"]
    length --> proc
    atsep --> at["Arrival-time token"]
    at --> proc
    proc --> et["Eligibility Time token<br/>zero means reject/drop"]

    atsep --> fdb["Layer-2 switch + FDB<br/>learn/lookup/fan-out"]
    lower --> fdb
    fdb --> q["Per-egress, per-TC queues<br/>frame data + ATS metadata"]
    et -.-> q

    subgraph sched[Per-egress scheduler]
        q --> atsq["TC7 / TC6 ATS queues"]
        q --> lowerq["TC5 and below queues"]
        atsq --> check["et_checker / et_gate<br/>compare ET with timer + delay"]
        check --> min["et_arbiter<br/>select minimum ready ET<br/>(KC705/U45N-style) or RR"]
        lowerq --> strict["FIFO / strict-priority<br/>for non-ATS classes"]
        min --> classarb["Traffic-class arbiter<br/>fixed priority"]
        strict --> classarb
        classarb --> strip["separate_timestamp<br/>remove internal trailer"]
    end

    strip --> mactx["MAC TX"] --> phyout["PHY / link"]
    cfg["AXI4-Lite registers<br/>flow table, CIR inverse, CBS,<br/>MaxResidenceTime, delay"] -.-> flow
    cfg -.-> proc
    cfg -.-> check
```

### ATS RTL path and how the files connect

The functional building blocks in `device/rtl/src/ats/` form three related chains. Board-level IP connections are made in the separate Vivado designs.

**1. Arrival time, flow, and length inputs**

```mermaid
flowchart LR
    t["reference_timer"] --> s["set_timestamp"] --> frame["Frame with internal AT trailer"]
    frame --> parse["detect_flow"] --> fid["flow ID token"]
    frame --> flen["get_frame_length"] --> len["L1 length token"]
    frame --> splitat["separate_timestamp"]
    splitat --> cleanframe["Frame without AT trailer"]
    splitat --> at["Arrival-time token"]
    fid --> pf["process_frame"]
    len --> pf
    at --> pf
    pf --> et["ET token<br/>0 = drop"]
    cleanframe --> join["connect_timestamp / et_deadline<br/>frame + ET association"]
    et --> join
```

- `reference_timer` is the time source. `set_timestamp` samples it at frame arrival and appends the value as internal metadata.
- `detect_flow` passes the frame while producing an ID from the IPv4 four-tuple and a programmable flow table. Flow 0 is the default/unmatched result.
- `get_frame_length` counts bytes and includes the configured L1 overhead offset; it can account for an internal timestamp footer.
- `process_frame` consumes flow ID, arrival time, and frame length. It reads committed rate/burst settings, updates per-flow bucket state, computes ET, and emits zero when MaxResidenceTime is violated.
- `connect_frame_length` and `connect_timestamp` are stream adapters for serializing/joining a frame with a token. `et_deadline` forwards an ET/frame pair or drains a rejected frame. They are plumbing blocks, not additional ATS algorithms.

**2. Eligibility, queue selection, and output**

```mermaid
flowchart LR
    etq["Per-queue ET head tokens"] --> eligibility["Eligibility check<br/>et_checker and/or et_gate"]
    timer["reference_timer + configured delay"] --> eligibility
    eligibility --> ready["Eligible queue heads"]
    ready --> sel["et_selector<br/>8-way minimum ET compare<br/>or board-specific RR"]
    sel --> reader["et_reader<br/>consume selected ET / port ID"]
    reader --> arb["et_arbiter<br/>lock data mux to selected port<br/>through frame TLAST"]
    frames["Per-port frame FIFOs"] --> arb
    arb --> split["separate_timestamp<br/>strip internal ET metadata"]
    split --> tx["Traffic-class arbitration -> MAC TX"]
```

The exact combination of `et_checker`, `et_gate`, `et_arbiter`, and FIFO depends on board configuration. In the design notes, the more capable implementation orders across eligible inputs by ET; the ZedBoard variant trades accuracy/resources for round-robin selection. This is why the diagram shows the algorithmic responsibilities without claiming that every block is instantiated in every board build.

## 4. Control, metadata, and timing boundaries

- **Packet stream:** AXI4-Stream `TDATA`, `TKEEP`, `TVALID`, `TREADY`, and `TLAST`; 8-bit for the 1-GbE board design and 64-bit for the 10-GbE design.
- **Classification:** the CBS/VLAN mapper uses `TDEST` for a 3-bit traffic class. Some integrations bridge `TDEST` and `TUSER` with `user_to_dest` / `dest_to_user` to match adjacent IP conventions.
- **ATS sideband:** flow ID, frame length, arrival timestamp, and eligibility timestamp are carried on separate AXI-Stream-like tokens or appended temporarily as internal frame trailers by the adapter modules. The trailer is removed before MAC transmission.
- **Configuration:** AXI4-Lite register blocks configure PCP mappings, flow filters, CIR inverse, committed burst size, MaxResidenceTime, CBS slopes/credit bounds, and processing-delay settings. Host scripts live in the separate switch repository's `util/` directory.
- **Clock domains:** the board designs include FIFO/clock-conversion and vendor MAC/IP logic. Crossing a clock boundary and sharing a time base are different things: a FIFO can safely transfer data between clocks, but it does not synchronize TSN time.
- **Time:** the ATS counter is local and starts at reset. It increments in picoseconds-per-cycle units (8,000 ps at 125 MHz or 6,400 ps at 156.25 MHz in the documented profiles). No 802.1AS/gPTP grandmaster synchronization or servo is present in `reference_timer.v`.

## 5. Architecture implications for the requested IP core

The external AIST design is a useful **switch/traffic-shaper reference**, particularly for CBS credit logic, ATS ProcessFrame state, frame queues, and packet-granular arbitration. It is not yet the complete generic TSN IP core described in the project scope: time synchronization, a time-aware GCL, a portable MAC boundary, admission/control policy, and end-to-end latency proof need separate design. The detailed reuse plan and gap matrix are in [document 3](TSN_IP_CORE_REUSE_AND_GAP_ANALYSIS.md); the source inventory is in [document 1](REPO_CONTENTS_AND_VERILOG_REVIEW.md).
