# Implementation Status

This document lists where the RTL of the I3C IP block does not implement the capabilities that the specification documents describe yet.
It also links the issues that track the incomplete features, bugs and deviations from the I3C specifications.
Features that the specification documents list as unsupported or undecided are not listed here.

For the integration of the IP block in Earl Grey, see the [I3C section of the Earl Grey chip specification](../../../top_earlgrey/doc/design/README.md#i3c).

## Controller

### HCI and TCRI features

The following [HCI and TCRI features](theory_of_operation.md#supported-hci-and-tcri-features) are not implemented or only partially implemented:

| Feature                                                        | Status          | Notes                                                                                                                                                                                                                                                                                         | Issue                                                       |
|----------------------------------------------------------------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|
| Address Assignment Command (ENTDAA, SETDASA)                   | Partial         | The ENTDAA sequence is incomplete.                                                                                                                                                                                                                                                            | [#31304](https://github.com/lowRISC/opentitan/issues/31304) |
| Internal Control Commands                                      | Partial         | Broadcast Address Enable; Target Reset Pattern only without RSTACT but presently may fail with `NOT_SUPPORTED`; Controller SDA Recovery and Bus Reset (MIPI_CMD 0x5) are rejected with `NOT_SUPPORTED` and not declared in `INT_CTRL_CMDS_EN.MIPI_CMDS_SUPPORTED`, which HCI 7.4.16 requires. | [#31304](https://github.com/lowRISC/opentitan/issues/31304) |
| In-Band Interrupts                                             | Partial         | No DISEC is issued after an IBI is rejected.                                                                                                                                                                                                                                                  | [#31304](https://github.com/lowRISC/opentitan/issues/31304) |
| ENDXFER negotiation in HDR-DDR mode                            | Not implemented | The Internal Control Command is accepted without effect.                                                                                                                                                                                                                                      | [#31304](https://github.com/lowRISC/opentitan/issues/31304) |
| Periodic bus traffic for passive Hot-Join and IBI Targets      | Not implemented | A convenience for passive Targets, not a requirement.                                                                                                                                                                                                                                         | [#31304](https://github.com/lowRISC/opentitan/issues/31304) |
| Auto-Command support                                           | Not implemented | Optional feature of the HCI, to fetch Private Read data automatically after accepting an IBI.                                                                                                                                                                                                 | [#31304](https://github.com/lowRISC/opentitan/issues/31304) |
| Abort, suspend and resume of command processing; halt on error | Partial         | `PIO_CONTROL.ABORT` stops the dispatch of commands, but `HC_CONTROL.ABORT` does not; the Controller never suspends on an error, see [Controller error reporting](#controller-error-reporting).                                                                                                | [#31304](https://github.com/lowRISC/opentitan/issues/31304) |
| Error detection and reporting                                  | Partial         | See [Controller error reporting](#controller-error-reporting).                                                                                                                                                                                                                                | [#31305](https://github.com/lowRISC/opentitan/issues/31305) |
| Debug Specific Extended Capability (0x0C)                      | Partial         |                                                                                                                                                                                                                                                                                               | [#31307](https://github.com/lowRISC/opentitan/issues/31307) |

### Other Controller features

- [Address blocking](theory_of_operation.md#address-blocking): [`BLOCKED_ADDR`](registers.md#blocked_addr) is present but not yet pervasively enforced ([#31307](https://github.com/lowRISC/opentitan/issues/31307)).

### Controller error reporting

The [error detection and reporting](theory_of_operation.md#error-detection-and-reporting) of the Controller is incomplete ([#31304](https://github.com/lowRISC/opentitan/issues/31304), [#31305](https://github.com/lowRISC/opentitan/issues/31305)):

- The Controller reports only the error status codes `SUCCESS`, `CRC`, `PARITY`, `NACK` and `NOT_SUPPORTED`.
- The Controller does not detect the Controller Error Types CE0 and CE1.
- The Controller does not raise the transfer error interrupt and does not halt command processing on an error.

## Target

### CCCs

The following [CCCs](tti.md#supported-cccs) are not implemented or only partially implemented:

| CCC                                        | Status          | Notes                                                                                                                                                      | Issue                                                                                                                    |
|--------------------------------------------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| ENTAS0-3 (Direct)                          | Not implemented | The Target does not acknowledge the Direct forms.                                                                                                          | [#31128](https://github.com/lowRISC/opentitan/issues/31128)                                                              |
| ENTDAA                                     | Not implemented |                                                                                                                                                            | [#31128](https://github.com/lowRISC/opentitan/issues/31128)                                                              |
| ENDXFER                                    | Partial         | The HDR-DDR transfer-ending options are incomplete.                                                                                                        | [#31065](https://github.com/lowRISC/opentitan/issues/31065)                                                              |
| RSTACT                                     | Partial         | The Target records the reset action; the GET form and most actions are incomplete, and enabling the Target does not switch to the ResetPeripheral default. | [#31128](https://github.com/lowRISC/opentitan/issues/31128), [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| SETDASA                                    | Partial         |                                                                                                                                                            | [#31128](https://github.com/lowRISC/opentitan/issues/31128)                                                              |
| GETSTATUS                                  | Partial         | The pending interrupt field reads as zero.                                                                                                                 | [#31128](https://github.com/lowRISC/opentitan/issues/31128)                                                              |
| GETACCCR                                   | Deviation       | The Target acknowledges GETACCCR, although it cannot assume the Controller role.                                                                           | [#31128](https://github.com/lowRISC/opentitan/issues/31128)                                                              |
| GETCAPS                                    | Partial         | `GETCAP2` and `GETCAP3` declare HDR-DDR Abort CRC, Write Abort and Pending Read Notification support.                                                      | [#31065](https://github.com/lowRISC/opentitan/issues/31065), [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| Direct SET CCCs to a Group Address         | Partial         | The Virtual Targets do not respect their group membership.                                                                                                 | [#31128](https://github.com/lowRISC/opentitan/issues/31128)                                                              |
| Broadcast and multi-target Direct SET CCCs | Partial         | They take no effect when terminated by a Repeated START.                                                                                                   | [#31128](https://github.com/lowRISC/opentitan/issues/31128)                                                              |

### Other Target features

- [Hot-Join](tti.md#hot-join-feature): the Target does not act on `TARG_CONTROL.HJ_REQUEST` ([#31337](https://github.com/lowRISC/opentitan/issues/31337)).
- [HDR Restart Pattern](theory_of_operation.md#hdr-exit-and-hdr-restart-detection): the Target does not act on it ([#31035](https://github.com/lowRISC/opentitan/issues/31035)).

## Primary partition

- [Separated Enables output driver style](integration_notes.md#separated-enables-rtlio_sepi3c_io_pkgsv): the primary partition does not map its signals onto the CIO pins, so this style cannot be used ([#31762](https://github.com/lowRISC/opentitan/issues/31762)).
- [Virtual Open Drain output driver style](integration_notes.md#virtual-open-drain-rtlio_vodi3c_io_pkgsv): the logic between the last flip-flops and `cio_sda_en_o` has not been checked yet for glitches, which could appear as START or STOP conditions while SCL is high ([#31762](https://github.com/lowRISC/opentitan/issues/31762)).
- [`ctrl_scl_pu_en_o`](integration_notes.md#pullups-and-high-keepers) is always deasserted.

## Target Reset Detector

The [Target Reset Detector](integration_notes.md#target-reset-detector) in the secondary partition is incomplete:

- The primary partition does not maintain the detector enable and configuration while it is in a sleep state, and the activation and deactivation of the detector with the slow AON clock have not been checked yet ([#31337](https://github.com/lowRISC/opentitan/issues/31337)).
- The secondary partition ties the scan inputs of the detector off, so its flip-flops are not scanned ([#31335](https://github.com/lowRISC/opentitan/issues/31335)).

# Target - Detailed List and RTL TODOs

RTL snapshot: [`alees24/i3c-ctrl-fsm` @ `fa98ddc0fe`](https://github.com/alees24/opentitan/tree/fa98ddc0fe4c953b821869931b364c970a9a1cf4). Includes PR #32198 (rebased) and the pre-DV environment of PR #32804. Planned features: upstream master `47b8fb6549` (`hw/ip/i3c/README.md`, `doc/tti.md`, `doc/theory_of_operation.md`).

"master" / "PRs" give the status without / with the open PRs. Tick an item by changing `[ ]` to `[x]`. Line numbers refer to the snapshot above.

Covers all 130 TODOs in Target-side and shared RTL. 71 Controller-only TODOs (`i3c_controller*.sv`, `i3c_cmd_decode.sv`, `i3c_ctrl_req_gen.sv`, and Controller/HC/PIO/Standby-Controller items in `i3c_core.sv`) are not included. Rows marked *no TODO in RTL* are gaps found by reading the code that have no TODO comment; the issue given for them is a suggestion.

**Issues:**

- [#31035](https://github.com/lowRISC/opentitan/issues/31035) Target top level
- [#31065](https://github.com/lowRISC/opentitan/issues/31065) Target transceiver
- [#31128](https://github.com/lowRISC/opentitan/issues/31128) Target CCC handling
- [#31307](https://github.com/lowRISC/opentitan/issues/31307) Debug functionality
- [#31308](https://github.com/lowRISC/opentitan/issues/31308) Standby Controller
- [#31333](https://github.com/lowRISC/opentitan/issues/31333) Target error handling
- [#31334](https://github.com/lowRISC/opentitan/issues/31334) Interrupt behaviour
- [#31335](https://github.com/lowRISC/opentitan/issues/31335) Misc. implementation
- [#31337](https://github.com/lowRISC/opentitan/issues/31337) Target incompleteness
- [#31762](https://github.com/lowRISC/opentitan/issues/31762) IP top level

## Overview

| Item | master | PRs | TODOs | Untracked gaps |
|---|---|---|---:|---:|
| Virtual Targets (enable, DCR/BCR/PID, up to 4) | Done | Done | 1 | 0 |
| Private Read (one queue per Virtual Target, start threshold, maximum read length check) | Done | Done | 2 | 0 |
| Private Write, receive descriptors | Partial | Partial | 11 | 1 |
| HDR-DDR transfers | Partial | Partial | 10 | 0 |
| HDR Restart / HDR Exit | Missing | Partial | 7 | 0 |
| IBI with MDB and payload | Missing | Partial | 5 | 1 |
| Pending Read Notifications | Missing | Partial | 0 | 2 |
| Hot-Join | Missing | Partial | 2 | 0 |
| Start Request on an idle bus | Missing | Missing | 4 | 0 |
| Transmit outcome events (type 1), WROC, TID, bytes left | Missing | Missing | 4 | 1 |
| IBI outcome events (type 2) | Missing | Partial | 0 | 1 |
| Suspend / abort | Partial | Partial | 2 | 2 |
| Buffer clear and data sink | Done | Done | 0 | 0 |
| Async events: CCC reporting (type 0) | Partial | Partial | 4 | 0 |
| Async events: bus events (type 5) | Partial | Partial | 5 | 2 |
| Interrupts, thresholds, heartbeat | Partial | Partial | 3 | 2 |
| Target error detection (TE0–TE6, DBR) | Partial | Partial | 9 | 0 |
| Group addressing (SETGRPA, RSTGRPA, RSTDAA) | Done | Done | 0 | 0 |
| Bus monitoring (group address 0) | Missing | Missing | 1 | 1 |
| Target Reset Detector, deepest sleep | Partial | Partial | 5 | 0 |
| Debug (`TARG_STATE_DEBUG`) | Done | Done | 1 | 0 |
| CCC: ENTDAA | Missing | Missing | 4 | 0 |
| CCC: Direct ENTAS0–3 | Missing | Missing | 0 | 1 |
| CCC: RSTACT | Partial | Partial | 6 | 0 |
| CCC: GETSTATUS | Partial | Partial | 2 | 0 |
| CCC: GETACCCR | Deviation | Deviation | 2 | 0 |
| CCC: GETCAPS | Partial | Partial | 1 | 0 |
| CCC: ENDXFER | Partial | Partial | 0 | 1 |
| CCC: Direct SET to a group address | Partial | Partial | 1 | 0 |
| CCC: Broadcast / multi-target SET ended by Repeated START | Partial | Partial | 1 | 0 |
| CCC: Defining Byte validation / CCC NACK generation | Missing | Missing | 1 | 2 |
| Other: CCC framing and handshake infrastructure | — | — | 15 | 0 |
| Other: Unused ports and signals | — | — | 2 | 0 |
| Other: Standby Controller (not supported in this version) | — | — | 2 | 0 |
| Other: Code structure and clean-up | — | — | 7 | 0 |
| Other: CDC, DFT and scan | — | — | 7 | 0 |
| Other: Debug and development aids | — | — | 2 | 0 |
| Other: Primary partition I/O | — | — | 1 | 0 |
| **Total** | | | **130** | **17** |

## Features

### Virtual Targets (enable, DCR/BCR/PID, up to 4)

**Status:** master **Done** · PRs **Done**  
Working.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_fsm.sv:560](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L560) | Idle may imply that the VT has become enabled and shall respond to queues? | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |

### Private Read (one queue per Virtual Target, start threshold, maximum read length check)

**Status:** master **Done** · PRs **Done**  
Working; invalid descriptors suspend transmission.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_fsm.sv:483](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L483) | I guess we don't have a verdict until there's a reply from the transceiver, so keep tx_active asserted? | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:500](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L500) | We must receive some kind of verdict from the transceiver, not just wait until accepted | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |

### Private Write, receive descriptors

**Status:** master **Partial** · PRs **Partial**  
One descriptor per transfer only; long transfers aren't split (`RX_SEGMENT_SIZE` unused). Writes are always ACKed, even with no room. Repeated-START segments to different Targets end up in one descriptor.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_trx.sv:627](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L627) | We need an indication here of whether a Virtual Target may commence a a _Private Write_ transfer, so that we may ACK/NACK appropriately. This is distinct from CCC traffic and shall reflect _certainty_ that a Rx Descriptor and at least one DWORD may be written (zero length Private Write transfers are not permitted). The Target _Core_ is responsible for dropping any excess of write data. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:598](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L598) | we should still be detecting and reporting any data loss here, e.g. unresponsive Rx data buffer. Buffer may be full, in particular. | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_target_fsm.sv:619](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L619) | Want to define here what happens w.r.t. Sr? Important e.g., for the legal combination of S \| Addr+W \| RegAddr \| Sr \| Addr+R \| ReadData \| P <br>`PrivXfer: proceed = stop_det_i;` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:873](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L873) | Adjust the i3c_dword_collector for a better fit. <br>`logic rxbuf_wvalid;` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:901](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L901) | Provide up-front indication to the transceiver of max DDR length transmission? | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:906](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L906) | trx_rready_o is currently OR-wired to prv_rvalid <br>`wire rx_data_beat = prv_rvalid & dtype_data & trx_rready_o;` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:919](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L919) | The TTI was extended _after_ this logic was built. It was realized that support for transfers longer than the allocated space will be required, in which case we must construct multiple connected descriptors, see `i3c_tti_pkg` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:955](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L955) | For SDR, flush is currently only triggered on a per-frame basis on a P. This means that frames which contain segments to multiple targets (separated via Sr), all traffic ends up in the rx buffer with the address in the descriptor set to the target that the first block of data was meant for. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:125](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L125) | wused/wfull below currently unused. <br>`input [FIFODepthW:0] rx_desc_wused_i,` | — |
| [ ] | [i3c_target_fsm.sv:178](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L178) | Currently unused. <br>`input [FIFODepthW:0] rxbuf_wavail_i,` | — |
| [ ] | [i3c_target.sv:190](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target.sv#L190) | Unused, possibly not needed <br>`input [FIFODepthW:0] rxbuf_wused_i,` | — |
| [ ] | *no TODO in RTL* | Receive status code 4 ("Transfer aborted") is never produced. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) (suggested) |

### HDR-DDR transfers

**Status:** master **Partial** · PRs **Partial**  
Read/write, parity and CRC5 work. Missing: NACK of a read command, Controller abort of a read, preamble check.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_trx.sv:422](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L422) | Implement this state; send `11`. <br>`State_TxNACKDDR,` | [#31065](https://github.com/lowRISC/opentitan/issues/31065) |
| [ ] | [i3c_target_trx.sv:425](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L425) | ACK/NACK of command (first data word). <br>`State_RxCmdDDR,` | [#31065](https://github.com/lowRISC/opentitan/issues/31065) |
| [ ] | [i3c_target_trx.sv:426](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L426) | Must respond to Controller abort of read Data Word. <br>`State_RxCmdDDR,` | [#31065](https://github.com/lowRISC/opentitan/issues/31065) |
| [ ] | [i3c_target_trx.sv:613](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L613) | Needs qualifying with knowledge of whether this is the first data word in the HDR-DDR transmission because PRE0 has the opposite sense for the first word, in order to support an ACK/NACK response from the Target. | [#31065](https://github.com/lowRISC/opentitan/issues/31065) |
| [ ] | [i3c_target_trx.sv:704](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L704) | Check the expected 2'b01 preamble; what do we do if we get something else? I think this is a case of waiting for HDR Restart/Exit. | [#31065](https://github.com/lowRISC/opentitan/issues/31065) |
| [ ] | [i3c_target_trx.sv:710](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L710) | State_TxNACKDDR is not implemented yet and causes unintended partial transfers. | [#31065](https://github.com/lowRISC/opentitan/issues/31065) |
| [ ] | [i3c_target_trx.sv:727](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L727) | We have the option here of transmitting the CRC following the Controller's Abort. | [#31065](https://github.com/lowRISC/opentitan/issues/31065) |
| [ ] | [i3c_target_trx.sv:733](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L733) | Implement the transmission of the NACK. <br>`State_TxNACKDDR: state_d = State_Idle;` | [#31065](https://github.com/lowRISC/opentitan/issues/31065) |
| [ ] | [i3c_target_trx.sv:975](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L975) | Can we defer the parity checking slightly, to avoid the combinational signal `parity_error_ddr` briefly becoming asserted and causing confusion? | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_trx.sv:995](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L995) | We shall also need to respond to an explict 'last datum' indicator. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |

### HDR Restart / HDR Exit

**Status:** master **Missing** · PRs **Partial**  
The transceiver acts on HDR Restart on the branch, but the core never acknowledges it (`hdr_restart_done = 0`), so only the first restart per HDR-DDR session would be seen.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_core.sv:366](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L366) | Target-side logic does not yet use `hdr_restart_det`; once it does, it shall acknowledge each detection here, through a registered pulse in the `clk_i` domain. Until then, the detection remains set until the HDR Restart detector is disabled. | [#31035](https://github.com/lowRISC/opentitan/issues/31035) |
| [ ] | [i3c_core.sv:810](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L810) | This driver should be in `i3c_target`. <br>`assign hdr_restart_det_en = targ_ddr_mode;` | [#31035](https://github.com/lowRISC/opentitan/issues/31035) |
| [ ] | [i3c_core.sv:854](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L854) | .hdr_restart_det_en_o (hdr_restart_det_en), <br>`.scl_i (targ_scl_sync),` | [#31035](https://github.com/lowRISC/opentitan/issues/31035) |
| [ ] | [i3c_target.sv:37](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target.sv#L37) | These two signals are currently unused <br>`input hdr_exit_det_i,` | — |
| [ ] | [i3c_target.sv:707](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target.sv#L707) | HDR Exit and HDR Restart are not handled yet. <br>`logic unused_targ_inputs;` | [#31035](https://github.com/lowRISC/opentitan/issues/31035) |
| [ ] | [i3c_target_trx.sv:661](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L661) | HDR Exit detection must be responsive at all times, but it is perhaps the Target core that needs to respond. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_trx.sv:1292](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L1292) | HDR Restart is not handled yet. <br>`logic unused_trx_signals;` | [#31035](https://github.com/lowRISC/opentitan/issues/31035) |

### IBI with MDB and payload

**Status:** master **Missing** · PRs **Partial**  
Sent by arbitration only. Status hard-wired to SUCCESS, `ibi_nacked_o = 0`. A NACKed IBI seems to be re-tried at every later START; DISEC doesn't withdraw it.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_fsm.sv:1253](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L1253) | We must accept transceiver responses too to catch all completion events. If the transceiver indicates a NACK then we start the retry timer, to be used in the event that a Controller does not disable the IBI. If it does get disabled, post the outcome immediately. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:1264](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L1264) | Consider whether we shall ever need/want to re-prioritize IBIs. Retraction is certainly required, to handle abort/software reset etc. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:1145](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L1145) | Presently the rejection of an IBI transfer occurs in place of arbitration; this is appropriate for auto-suspend behavior, but if instead we wish to provide a notification of the failure and then continue with IBI processing, perhaps we should arbitrate and pass through a 'transmit/drop' indication. Then the regular IBI payload fetching mechanism may retrieve and discard the payload data. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:1055](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L1055) | must handle IBI Data Buffer underrun here. <br>`wire ibi_txbuf_valid = &{ibi_src_valid, ~\|ibi_src, ibi_rvalid_i};` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:147](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L147) | rused currently unused <br>`input [FIFODepthW:0] ibi_rused_i,` | — |
| [ ] | *no TODO in RTL* | `TARG_CONTROL.IBI_NACK_RETRY_CNT` is not consumed by the RTL. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) (suggested) |

### Pending Read Notifications

**Status:** master **Missing** · PRs **Partial**  
Implemented; waits for a following descriptor. PR #32198 says "not yet tested" (`cfg_prn_autocmd` exists in pre-DV).

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | *no TODO in RTL* | PRN descriptor `WROC` and `TID` are ignored; no outcome event is posted for PRNs. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) (suggested) |
| [ ] | *no TODO in RTL* | PRN path needs test coverage (stated untested in #32198). | — (untracked) |

### Hot-Join

**Status:** master **Missing** · PRs **Partial**  
Arbitration only, no Start Request. `HJ_REQUEST` never cleared; `HJ_REQ_STATUS`/`ACKED` tied to 0. Without Target-side ENTDAA, a Hot-Joined Target can only get an address via SETDASA/SETAASA.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_core.sv:238](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L238) | Target Hot-Join request status and response; dummy drivers. <br>`assign hw2reg_o.targ_status.hj_req_status.d = 1'b0;` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target.sv:695](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target.sv#L695) | We do not yet receive any form of acknowledgement? <br>`assign hj_request_clear_o = 1'b0;` | — |

### Start Request on an idle bus

**Status:** master **Missing** · PRs **Missing**  
`i3c_targ_start_req.start_i` is tied to `1'b0`.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_fsm.sv:1323](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L1323) | This was ibi_dispatch just for initial testing. <br>`.start_i (1'b0),` | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_target.sv:111](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target.sv#L111) | Handoff of the address arbitration to the transceiver logic. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_trx.sv:1113](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L1113) | Handover not yet implemented: `arb_starting` is a single pulse at the first SCL falling edge, which is before `trx_avalid_i` can have crossed the CDC, and the transceiver's contribution to the wired-AND is not forced high while it is not driving (`sda_nq` still holds data from the previous frame). | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_targ_start_req.sv:57](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_targ_start_req.sv#L57) | We may need to introduce delays but the non-initial address bits may be sent in push-pull mode by some Active Controllers, with Pure Bus timing. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |

### Transmit outcome events (type 1), WROC, TID, bytes left

**Status:** master **Missing** · PRs **Missing**  
`txd_result = 0`, target ID fixed at 0, bytes left `16'hffff`.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_fsm.sv:824](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L824) | FSM Tracks target. <br>`assign tx_targ_id = 'b0;` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:828](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L828) | Status outcomes. <br>`i3c_err_status_e txd_status;` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:832](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L832) | Remaining byte count; this is multiplexed from the various transmission paths. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:1347](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L1347) | We want a response from the transceiver to indicate the outcome of the transmission. We then have a question what we should do if the transfer did not complete successfully; leave software to purge the Tx and Tx Desc FIFOs? Does it even have the means to do that yet? | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | *no TODO in RTL* | Tx descriptor `WROC` is not honoured. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) (suggested) |

### IBI outcome events (type 2)

**Status:** master **Missing** · PRs **Partial**  
Posted only on success with WROC set. See also `i3c_target_fsm.sv:1253` under IBI.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | *no TODO in RTL* | `ibi_status` hard-wired to `ErrStatus_SUCCESS`; failures are never posted. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) (suggested) |

### Suspend / abort

**Status:** master **Partial** · PRs **Partial**  
Suspend only for invalid descriptors. `TX_ABORT` and `IBI_ABORT` unused.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_fsm.sv:388](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L388) | Aborting is not yet implemented. <br>`assign tx_suspended = reg2hw_i.targ_pio_control.tx_suspended.q[t];` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:509](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L509) | This covers only invalid descriptors at present; transmission failures shall also lead to suspension. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | *no TODO in RTL* | IBI abort (`TARG_PIO_CONTROL.IBI_ABORT`) not implemented. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) (suggested) |
| [ ] | *no TODO in RTL* | Check: `tx_desc_consumed` includes `tx_suspended`, so descriptors may be consumed while suspended and get out of step with the data buffer. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) (suggested) |

### Buffer clear and data sink

**Status:** master **Done** · PRs **Done**  
Covered by `cfg_data_sink` and `swbuf_clear`.

*No open TODOs or known gaps.*

### Async events: CCC reporting (type 0)

**Status:** master **Partial** · PRs **Partial**  
No Has Data / Has Length / data fields and no trailing data words.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_targ_async_events.sv:139](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_targ_async_events.sv#L139) | Reporting of CCC activity incompletely specified. <br>`ccc_address <= '0;` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_targ_async_events.sv:275](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_targ_async_events.sv#L275) | Implement `has_length` and `data_length` fields <br>`default: '0` | [#31065](https://github.com/lowRISC/opentitan/issues/31065) |
| [ ] | [i3c_targ_async_events.sv:346](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_targ_async_events.sv#L346) | reporting of CCC activity is not specified completely yet. <br>`logic unused_async_inputs;` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target.sv:667](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target.sv#L667) | reporting of CCC data requires multiple DWORDs in the async event queue. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |

### Async events: bus events (type 5)

**Status:** master **Partial** · PRs **Partial**  
Only Idle and TargetRst are generated.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_async_event_pkg.sv:39](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_async_event_pkg.sv#L39) | For CCC failures perhaps we want the _ccc_t information in some form? | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_core.sv:342](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L342) | Timing implemented but not yet routed to the core logic. <br>`logic rst_read_stalled;` | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_core.sv:1636](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L1636) | Placeholder timer signals on the Target side. <br>`logic dead_targ;` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_core.sv:2476](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L2476) | timers whose outputs are not yet routed to the core logic. <br>`logic unused_timers;` | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_core.sv:2479](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L2479) | these timers need associated interrupts to inform software drivers. | [#31307](https://github.com/lowRISC/opentitan/issues/31307) |
| [ ] | *no TODO in RTL* | ParityCCC, ChksumCCC, UnknownCCC and UnknownDEFB bus events are never generated. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) (suggested) |
| [ ] | *no TODO in RTL* | DeadBus bus event never generated (depends on Start Request). | [#31337](https://github.com/lowRISC/opentitan/issues/31337) (suggested) |

### Interrupts, thresholds, heartbeat

**Status:** master **Partial** · PRs **Partial**  
Tx buffer/descriptor, Rx descriptor and IBI status thresholds work.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_core.sv:1995](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L1995) | Check interrupt types. <br>`i3c_intr #(.Width($bits(i3c_targ_intr_t)), .EventType('0)) u_targ_i...` | [#31334](https://github.com/lowRISC/opentitan/issues/31334) |
| [ ] | [i3c_target_fsm.sv:1577](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L1577) | Dummy drivers for now. <br>`assign transfer_err_o = 1'b0;` | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_target_fsm.sv:1582](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L1582) | So this is obviously temporary. <br>`assign heart_beat_o = ~enable_i;` | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | *no TODO in RTL* | `TARG_BUF_THLD_CTRL.RX_START_THLD` unused; no Rx data threshold interrupt. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) (suggested) |
| [ ] | *no TODO in RTL* | `TARG_INTR_FORCE` fields unused. | [#31334](https://github.com/lowRISC/opentitan/issues/31334) (suggested) |

### Target error detection (TE0–TE6, DBR)

**Status:** master **Partial** · PRs **Partial**  
Only TE0 detected; dead-bus timer counts into `TARG_ERROR.DBR`; no error recovery.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_trx.sv:645](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L645) | TE1-TE6 are not yet detected. <br>`assign te_o[6:1] = '0;` | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_target_trx.sv:655](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L655) | Currently unused <br>`wire sda_mismatch = sda_pq_mismatch \| sda_diff;` | — |
| [ ] | [i3c_target_fsm.sv:321](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L321) | Protocol errors are not yet detected/set; only the GETSTATUS-triggered clear (Table 27) is connected so far (from the Target CCC handling below). | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_target_fsm.sv:602](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L602) | May need to handle buffer full conditions here; async event queue, perhaps rx buffer for some very specific CCCs with large payloads such as DEFTGTS? | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_target_fsm.sv:622](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L622) | Shall likely want error-handling. <br>`CCC: proceed = ccc_tx_start \| stop_det_i \| rep_start_det_i;` | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_core.sv:272](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L272) | Error conditions requiring a reset shall be received and handled here. | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_core.sv:795](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L795) | Recovery from TE0. <br>`logic te0_recov;` | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_target.sv:690](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target.sv#L690) | When we have logic for detecting TE0/TE1 we are required to enable the HDR Exit Pattern Detector then too. This may need to come from the transceiver. | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_pkg.sv:241](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_pkg.sv#L241) | Target-side logic checking using this function also needs to catch 7'h7e/R except when handling ENTDAA (4.3.8.1.1). | [#31035](https://github.com/lowRISC/opentitan/issues/31035) |

### Group addressing (SETGRPA, RSTGRPA, RSTDAA)

**Status:** master **Done** · PRs **Done**  
Working. Group-related CCC gap is listed under CCCs.

*No open TODOs or known gaps.*

### Bus monitoring (group address 0)

**Status:** master **Missing** · PRs **Missing**  
`capture_all` is unused.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_trx.sv:265](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L265) | presently unused. <br>`logic capture_all;` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | *no TODO in RTL* | From code reading: a monitor group would ACK writes to any address and NACK reads from our own Virtual Targets (group match overrides the VT match). | [#31337](https://github.com/lowRISC/opentitan/issues/31337) (suggested) |

### Target Reset Detector, deepest sleep

**Status:** master **Partial** · PRs **Partial**  
Unchanged from master's notes (#31337, #31335). RSTACT-specific items are under CCCs.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target.sv:339](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target.sv#L339) | Note: `RESET_DET_CONTROL` register is in the AON clock domain, whereas `enable_i` and `rstact_i` are on the IP clock. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target.sv:708](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target.sv#L708) | Most of `rstdet_rsp_sync`, and `rxbuf_wused_i`, are not used yet (see above). | — |
| [ ] | [i3c_reset_detector.sv:14](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_reset_detector.sv#L14) | The signaling to/from the IP register interface, and particularly the signal `rsp_o.pattern_det`, should probably not involve the AON clock because this may miss an event, as well as adding significant latency to correct operation. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_reset_detector.sv:113](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_reset_detector.sv#L113) | need to check that, even with the slow AON clock (5us period), we can activate and deactivate this detector logic. Similarly, we need to be sure that we can enable/disable the input buffers at appropriate times (e.g., the I3C bus is inactive) to avoid causing issues in the detector logic. Also, the `activate` signal is on the AON clock but the configuration is accepted after SDA transitions; check that this is okay. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_core.sv:329](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L329) | When the IP block is in a sleep state, the `enable` assertion will need to be maintained. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |

### Debug (`TARG_STATE_DEBUG`)

**Status:** master **Done** · PRs **Done**  
Working.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_core.sv:252](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L252) | Narrow the state variable. <br>`prim_flop_2sync #(.Width(12)) u_reg_sync (` | [#31307](https://github.com/lowRISC/opentitan/issues/31307) |

## CCCs

### ENTDAA

**Status:** master **Missing** · PRs **Missing**  
Only VT arbitration and data steering exist; the transceiver NACKs `7E/R` and no address is assigned from ENTDAA. `cfg_entdaa` is not in the OT regression.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_ccc.sv:21](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L21) | Determines ACK/NACK to ENTDAA IBA. <br>`input daa_valid_i,` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_ccc.sv:516](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L516) | ENTDAA <br>`assign dynaddr_valid_d_o = (ccc != RSTDAA);` | [#31128](https://github.com/lowRISC/opentitan/issues/31128) |
| [ ] | [i3c_target_fsm.sv:642](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L642) | ENTDAA perhaps requires a transmission back to CCC? <br>`CCC_Tx: state_d = stop_det_i ? CCC_P :` | [#31333](https://github.com/lowRISC/opentitan/issues/31333) |
| [ ] | [i3c_target_pkg.sv:115](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_pkg.sv#L115) | Proposal for consideration: <br>`} i3c_targ_trx_txc_t;` | — |

### Direct ENTAS0–3

**Status:** master **Missing** · PRs **Missing**  
Not in `supported_direct_ccc`.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | *no TODO in RTL* | Add the Direct ENTAS0–3 forms to `supported_direct_ccc` (`i3c_pkg.sv`). | [#31128](https://github.com/lowRISC/opentitan/issues/31128) (suggested) |

### RSTACT

**Status:** master **Partial** · PRs **Partial**  
GET returns the Standby Controller `rst_action`; Virtual Target Detect read is a dummy 0. Enabling the Target doesn't switch to the ResetPeripheral default.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_ccc.sv:552](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L552) | This only implements a small part of what RSTACT is supposed to do. Write only on Broadcast or if any of our Virtual Targets has been addressed. Write only if the defining byte has the MSB cleared, otherwise it is a GET RSTACT. | [#31128](https://github.com/lowRISC/opentitan/issues/31128) |
| [ ] | [i3c_target_ccc.sv:378](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L378) | Dummy data for now! <br>`RData_RSTVTDET: rdata[t] = 8'h00;` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:289](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L289) | Other conditions can modify the programmed Reset Action. <br>`else if (rstact_de_o && rstact_d_o inside {RstAct_VirtualTargDet, R...` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:44](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L44) | Currently unused <br>`input i3c_rstact_e rstact_i,` | — |
| [ ] | [i3c_target.sv:337](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target.sv#L337) | Needs to interact with the RSTACT CCC handling when that exists; this logic is enough to provide a basic initial configuration for the detector. | [#31128](https://github.com/lowRISC/opentitan/issues/31128) |
| [ ] | [i3c_stby_cr_regs.sv:112](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_stby_cr_regs.sv#L112) | The reset value comes from the HCI Standby Controller specification, but when I3C becomes enabled, the default response to a Target Reset pattern is supposed to be a Peripheral Reset (Table 38 and Figure 66). | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |

### GETSTATUS

**Status:** master **Partial** · PRs **Partial**  
Pending-interrupt field is 0.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_ccc.sv:170](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L170) | Check support for NASTAT SCMSTAT (Table 28). <br>`GETSTATUS:` | [#31128](https://github.com/lowRISC/opentitan/issues/31128) |
| [ ] | [i3c_target_ccc.sv:269](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L269) | GETSTATUS (TGTSTAT1). <br>`logic [3:0] pend_interrupt;` | [#31128](https://github.com/lowRISC/opentitan/issues/31128) |

### GETACCCR

**Status:** master **Deviation** · PRs **Deviation**  
Acknowledged, although the Target can't take the Controller role.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_ccc.sv:188](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L188) | We have to respond conditionally with 'Not Accepted through a NACK.' | [#31128](https://github.com/lowRISC/opentitan/issues/31128) |
| [ ] | [i3c_target_ccc.sv:346](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L346) | This must be handled in the transceiver. The 0-data here does not hurt, but the incapacity must be signaled through a NACK. | [#31128](https://github.com/lowRISC/opentitan/issues/31128) |

### GETCAPS

**Status:** master **Partial** · PRs **Partial**  
GETCAP2/3 declare features that aren't implemented.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_ccc.sv:309](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L309) | This is quite likely to need revision. <br>`RData_GETCAP2: rdata[t] = 8'hf2;` | [#31128](https://github.com/lowRISC/opentitan/issues/31128) |

### ENDXFER

**Status:** master **Partial** · PRs **Partial**  
Registers updated, but the HDR-DDR behaviour they control isn't implemented (see HDR-DDR TODOs).

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | *no TODO in RTL* | Implement the HDR-DDR transfer-ending options selected via ENDXFER. | [#31065](https://github.com/lowRISC/opentitan/issues/31065) (suggested) |

### Direct SET to a group address

**Status:** master **Partial** · PRs **Partial**  
Applies to all Virtual Targets, not just the group members.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_ccc.sv:471](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L471) | This overwrites all targets if a group address is used, even if some or all targets are not part of the group at hand. | [#31128](https://github.com/lowRISC/opentitan/issues/31128) |

### Broadcast / multi-target SET ended by Repeated START

**Status:** master **Partial** · PRs **Partial**  
Has no effect; the commit path is unreachable.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_ccc.sv:503](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L503) | TargCRsn_Sr is currently unreachable. <br>`TargCRsn_Sr: wr_commit = ccc_req_i.sr;` | [#31128](https://github.com/lowRISC/opentitan/issues/31128) |

### Defining Byte validation / CCC NACK generation

**Status:** master **Missing** · PRs **Missing**  
PR #31987's stub `i3c_target_trx_ccc` is intended to cover this.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_trx.sv:649](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L649) | The NACK 'generation'. There are also some rules about Defining Bytes and payload bytes to be implemented here. nack = ~{broadcast_ccc(ccc_req_i.rdata), supported_direct_ccc(ccc_req_i.rdata)}; | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | *no TODO in RTL* | GETSTATUS Format 2 (DEFB `0xD7`/`0xD8`) is ACKed and answers `0xBD` instead of NACKing. | [#31128](https://github.com/lowRISC/opentitan/issues/31128) (suggested) |
| [ ] | *no TODO in RTL* | GETCAPS / GETMXDS with an unknown Defining Byte are ACKed (GETCAPS returns VTCAP bytes). | [#31128](https://github.com/lowRISC/opentitan/issues/31128) (suggested) |

## Other Target TODOs (not mapped to a feature)

### CCC framing and handshake infrastructure

Internal structure of CCC tracking between transceiver, FSM and CCC module.

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_trx.sv:760](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L760) | This logic may become complex enough that it should be migrated into a submodule. | [#31128](https://github.com/lowRISC/opentitan/issues/31128) |
| [ ] | [i3c_target_trx.sv:768](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L768) | Need to check that these conditions become appropriately deasserted. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_trx.sv:1180](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L1180) | Request/response interface is incomplete at present; just capture the received word here for checking. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_trx.sv:1185](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L1185) | Re Direct GET read data: Note: we consume data from all targets rather than the specific one that is transmitting because this is easier than trying to retract the data later. Also, the target count is low. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_trx.sv:1195](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L1195) | Rename, and give more thought to the introduction of a suitable state encoding. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_trx.sv:1202](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L1202) | It seems quite likely that we want a simplified encoding here: setup, sr, segaddr, segread, segwrite. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_trx.sv:1208](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L1208) | At the point of trying to capture the phase/segment address/targ_id/targ_set `trans` has not yet been updated in CCC_SegAddr state. Sort out timing here...perhaps everything needs to be captured during the final bit, re-timing now-stale data if necessary? | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_trx.sv:1236](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L1236) | Very much need to nail down what gets passed to the FSM. Perhaps the FSM should have the responsibility, we just tell it the extra state above. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:667](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L667) | Once basically working, I think we need to re-express this - perhaps with the cooperation of the _trx logic - as additional states to indicate whether we're in a read-prefetching segment, a write segment or a setup segment. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:686](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L686) | We could action the P a cycle earlier and drop the additional states? Is there potential for the P to leapfrog the final byte, in which case we perhaps use _P to retain that information and treat `trx_rvalid_i` the same in each state? | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_fsm.sv:699](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L699) | Presently the Sr and P processing relies on - for example - the idx being stable, we may need to capture it, to be certain of the segment/phase length. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_ccc.sv:19](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L19) | May be factored into write strobes? <br>`input enable_i,` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_ccc.sv:385](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_ccc.sv#L385) | rlast must be per-VT too, because in some cases it is configuration-dependent. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_targ_ccc_pkg.sv:18](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_targ_ccc_pkg.sv#L18) | The following is not yet used... <br>`TargStat_ReadSeg` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_targ_ccc_pkg.sv:56](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_targ_ccc_pkg.sv#L56) | Possibly becomes a status flag (`i3c_targ_ccc_flags_e`). <br>`logic rnw;` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |

### Unused ports and signals

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_fsm.sv:86](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L86) | bus_avail_i currently unused <br>`input bus_avail_i,` | — |
| [ ] | [i3c_targ_async_events.sv:32](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_targ_async_events.sv#L32) | Currently unused. <br>`input enable_i,` | — |

### Standby Controller (not supported in this version)

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_fsm.sv:896](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L896) | This must be further qualified. <br>`assign stby_bcst_wvalid_o = rxbuf_wvalid_q;` | [#31308](https://github.com/lowRISC/opentitan/issues/31308) |
| [ ] | [i3c_target_fsm.sv:192](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L192) | Currently unused. <br>`input stby_bcst_wready_i,` | — |

### Code structure and clean-up

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_fsm.sv:255](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L255) | This should perhaps be a function instead; some tools are unhappy with tasks. If re-expressed, handle `rdata_first` externally, since it is not required for CCC/IBI traffic. function automatic logic [19:0] fmt_data_out(); | — |
| [ ] | [i3c_target_fsm.sv:965](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_fsm.sv#L965) | tx downcounting and rx upcounting could probably be combined if careful, certainly the adder and perhaps the storage too? We'd have to accommodate the prefetching, probably by keeping the descriptor available, but we may want that for 'wroc' et al anyway. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_pkg.sv:144](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_pkg.sv#L144) | This is a bit heavy-handed; obvious application for a union. | — |
| [ ] | [i3c_target_pkg.sv:153](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_pkg.sv#L153) | Fold 'sr' into 'dtype'...see above. <br>`logic sr;` | — |
| [ ] | [i3c_async_event_pkg.sv:74](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_async_event_pkg.sv#L74) | This structure is identical to the txd structure above. <br>`typedef struct packed {` | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_rst.sv:41](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_rst.sv#L41) | This logic is temporary and it is anticipated that the global state of the Target logic will be controlled by a simple FSM within `i3c_target`, in a manner similar to that employed by the Controller. | [#31337](https://github.com/lowRISC/opentitan/issues/31337) |
| [ ] | [i3c_target_trx.sv:593](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L593) | Decide whether we can save some power here, gating on transmit/receive activity for SDR traffic. For HDR-DDR I guess we just have to clock both on every clock edge. There are `tx_supply` and `rx_sample` signals available already; these may be useful. Perhaps we can also disable the shifter if we're ignoring traffic, e.g. communication with other targets or HDR modes that we don't understand. | — |

### CDC, DFT and scan

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_trx.sv:39](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L39) | Decide upon multi-cycle path/CDC/waiver here. <br>`input i3c_targ_dev_t targ_dev_i[NumTargets],` | [#31065](https://github.com/lowRISC/opentitan/issues/31065) |
| [ ] | [i3c_core.sv:147](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L147) | sync? <br>`wire scanmode = prim_mubi_pkg::mubi4_test_true_strict(scanmode_i);` | [#31335](https://github.com/lowRISC/opentitan/issues/31335) |
| [ ] | [i3c_core.sv:286](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_core.sv#L286) | scan mode will need to be able to issue a reset too. <br>`logic targ_trx_prst_n;` | [#31335](https://github.com/lowRISC/opentitan/issues/31335) |
| [ ] | [i3c_patt_detector.sv:67](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_patt_detector.sv#L67) | scan mode will need to be able to issue a reset and scan these flops too. | [#31335](https://github.com/lowRISC/opentitan/issues/31335) |
| [ ] | [i3c_reset_detector.sv:112](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_reset_detector.sv#L112) | scan mode will need to be able to issue a reset and scan these flops too. | [#31335](https://github.com/lowRISC/opentitan/issues/31335) |
| [ ] | [i3c_part_secondary.sv:51](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_part_secondary.sv#L51) | scan support; scan/DFT signals are only available in the primary partition. | [#31335](https://github.com/lowRISC/opentitan/issues/31335) |
| [ ] | [i3c_input_buffers.sv:90](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_input_buffers.sv#L90) | Ensure that this addresses skew, or resort to employing clock buffers here too. | [#31335](https://github.com/lowRISC/opentitan/issues/31335) |

### Debug and development aids

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_target_trx.sv:103](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_target_trx.sv#L103) | Decide whether to keep this functionality. <br>`localparam bit FIParity = 1'b0;` | [#31307](https://github.com/lowRISC/opentitan/issues/31307) |
| [ ] | [i3c_queues.sv:60](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_queues.sv#L60) | This is a development aid; replace with all '1's when it's no longer aiding DV. | [#31307](https://github.com/lowRISC/opentitan/issues/31307) |

### Primary partition I/O

| Done | Location | TODO / gap | Issue |
|---|---|---|---|
| [ ] | [i3c_part_primary.sv:161](https://github.com/alees24/opentitan/blob/fa98ddc0fe4c953b821869931b364c970a9a1cf4/hw/ip/i3c/rtl/i3c_part_primary.sv#L161) | Map the separate push-pull and open-drain SDA enables onto the CIO signals. | [#31762](https://github.com/lowRISC/opentitan/issues/31762) |
