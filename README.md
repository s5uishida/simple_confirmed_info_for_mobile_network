# Simple Confirmed Information for Mobile Network

This is a memo of environment information when briefly confirming the operation of some functions of each open source. Please note that it may not work depending on the environment.
Also, please note that there may be cases where I have not been able to confirm operation due to my settings being incorrect.

---

### [Sample Configurations and Miscellaneous for Mobile Network](https://github.com/s5uishida/sample_config_misc_for_mobile_network)

---

<a id="toc"></a>

## Table of Contents

- [Version and Resource requirements](#version_resource)
- [Ping and iPerf3](#ping_iperf3)
  - [For 5G](#5g)
  - [For 4G](#4g)

---
<a id="version_resource"></a>

## Version and Resource requirements

### [Open5GS](https://github.com/open5gs/open5gs)

| Role | Version | Commit & Date | OS | CPU<br>(Min) | Mem<br>(Min) | HDD<br>(Min) |
| --- | --- | --- | --- | --- | --- | --- |
| C-Plane | 2.8.0+ | `0c6d13601a33dfea05f7f54126ebddf6bf93cef8`<br>2026.12.05 | Ubuntu<br>24.04 | 1 | 2GB | 20GB |
| UPF | 2.8.0+ | `0c6d13601a33dfea05f7f54126ebddf6bf93cef8`<br>2026.12.05 | Ubuntu<br>24.04 | 1 | 1GB | 10GB |

### [free5GC](https://github.com/free5gc/free5gc)

| Role | Version | Commit & Date | OS | CPU<br>(Min) | Mem<br>(Min) | HDD<br>(Min) |
| --- | --- | --- | --- | --- | --- | --- |
| C-Plane | 4.3.0+ | `bd50ae500d0bcd44a39a2424526374a40aa86ccf`<br>2026.12.04<br>**(Latest nightly build on 2026.12.04)** | Ubuntu<br>24.04 | 1 | 2GB | 20GB |
| [UPF](https://github.com/free5gc/go-upf) | 1.3.0+ | `64e063dbf81a6c292199d27428048f549ef69a80`<br>2026.11.30 | Ubuntu<br>24.04 | 1 | 1GB | 10GB |
| [gtp5g](https://github.com/free5gc/gtp5g)<br>(UPF) | 0.10.3 | `248720fb7f18bac51ee3b4dbdffc8e5c97d47e85`<br>2026.10.16 | -- | -- | -- | -- |

### [UPG-VPP](https://github.com/travelping/upg-vpp)

| Role | Version | Commit & Date | OS | CPU<br>(Min) | Mem<br>(Min) | HDD<br>(Min) |
| --- | --- | --- | --- | --- | --- | --- |
| UPF | 1.13.0<br>(+[patch](https://github.com/s5uishida/install_vpp_upf_dpdk#pdu_session_container_qfi)) | `dfdf64000566d35955d7c180720ff66086bd3572`<br>2024.03.25 | Ubuntu<br>24.04 | 2 | 8GB | 20GB |

### [eUPF](https://github.com/edgecomllc/eupf)

| Role | Version | Commit & Date | OS | CPU<br>(Min) | Mem<br>(Min) | HDD<br>(Min) |
| --- | --- | --- | --- | --- | --- | --- |
| UPF | 0.7.2 | `758ad14f6d350dafc2ff24b8bdcef3114415dfe6`<br>2026.10.30 | Ubuntu<br>24.04 | 1 | 2GB | 10GB |

### [OAI-CN5G-UPF](https://github.com/openairinterface/oai-cn5g-upf)

| Role | Version | Commit & Date | OS | CPU<br>(Min) | Mem<br>(Min) | HDD<br>(Min) |
| --- | --- | --- | --- | --- | --- | --- |
| UPF | 2.2.1+<br>(+[patch](https://github.com/s5uishida/install_oai_upf/tree/main#get_patch)) | `617264e3213a8ca1659fd1fb059fad0fb58c1c19`<br>2026.12.01 | Ubuntu<br>24.04 | 1 | 6GB | 20GB |

### [UERANSIM](https://github.com/aligungr/UERANSIM)

| Role | Version | Commit & Date | OS | CPU<br>(Min) | Mem<br>(Min) | HDD<br>(Min) |
| --- | --- | --- | --- | --- | --- | --- |
| RAN & UE | 3.4.0 | `29cfa8914d2db011ae7573fa09d06271928ccb95`<br>2026.12.05 | Ubuntu<br>24.04 | 1 | 1GB | 10GB |

### [OCUDU](https://gitlab.com/ocudu/ocudu) - Successor to srsRAN_Project

| Role | Version | Commit & Date | OS | CPU<br>(Min) | Mem<br>(Min) | HDD<br>(Min) |
| --- | --- | --- | --- | --- | --- | --- |
| RAN | 26.10+ | `9861d780d1fd25ae546739fdcbbb98dbfc4376bd`<br>2026.11.05 | Ubuntu<br>24.04 | 5 | 4GB | 10GB |

**When OCUDU gNodeB is configured with the ZMQ-based RF driver, this constraint regarding the minimum number of CPU cores may be unique to my environment.**

### [srsRAN_4G](https://github.com/srsran/srsRAN_4G)

| Role | Version | Commit & Date | OS | CPU<br>(Min) | Mem<br>(Min) | HDD<br>(Min) |
| --- | --- | --- | --- | --- | --- | --- |
| RAN & UE | 26.10+ | `6edaedb4eba5a8db79ce8e6986458f61be88fdc1`<br>2026.11.06 | Ubuntu<br>24.04 | 1 | 2GB | 10GB |

### [PacketRusher](https://github.com/HewlettPackard/PacketRusher)

| Role | Version | Commit & Date | OS | CPU<br>(Min) | Mem<br>(Min) | HDD<br>(Min) |
| --- | --- | --- | --- | --- | --- | --- |
| RAN & UE | 2.0.0+ | `78360917e6f7a3b21a5e6846d2f794c4dc08b20c`<br>2026.10.07 | Ubuntu<br>24.04 | 1 | 1GB | 10GB |
| [gtp5g](https://github.com/free5gc/gtp5g)<br>(RAN) | 0.10.3 | `248720fb7f18bac51ee3b4dbdffc8e5c97d47e85`<br>2026.10.16 | -- | -- | -- | -- |

<details><summary><h3>Deprecated</h3></summary>

### [srsRAN_Project](https://github.com/srsran/srsRAN_Project)

srsRAN_Project is now OCUDU.

| Role | Version | Commit & Date | OS | CPU<br>(Min) | Mem<br>(Min) | HDD<br>(Min) |
| --- | --- | --- | --- | --- | --- | --- |
| RAN | 25.10+ | `4bf1543936d062686d64c10724d2f27a9854f065`<br>2026.02.16 | Ubuntu<br>24.04 | 5 | 4GB | 10GB |

**When srsRAN_Project gNodeB is configured with the ZMQ-based RF driver, this constraint regarding the minimum number of CPU cores may be unique to my environment.**

</details>

<a id="ping_iperf3"></a>

## Ping and iPerf3

Below are the results of confirming the operation of ping and iperf3 in my environment.

<a id="5g"></a>

### For 5G

| UE | RAN | C-Plane | UPF | N3/N4/N6 | Ping | iPerf3 |
| --- | --- | --- | --- | --- | --- | --- |
| UERANSIM **[4]** | UERANSIM **[10]** | Open5GS | Open5GS | Separate | OK | OK |
| | | | | Same | OK | OK |
| | | | free5GC (go-upf) | Separate | OK | OK |
| | | | | Same | OK | OK |
| | | | UPG-VPP **[2]** | Separate | OK | OK |
| | | | eUPF | Separate | OK | OK |
| | | | OAI-CN5G-UPF **[8][9]** | Separate | OK | OK |
| | | free5GC | free5GC (go-upf) | Separate | OK | OK |
| | | | | Same | OK | OK |
| | | | Open5GS **[11]** | Separate | OK | OK |
| | | | | Same | OK | OK |
| | | | UPG-VPP **[3]** | Separate | OK | OK |
| | | | eUPF | Separate | OK | OK |
| | | | OAI-CN5G-UPF **[8]** | Separate | OK | OK |
| srsRAN_4G **[5]** | OCUDU | Open5GS | Open5GS | Separate | OK | OK |
| | | | | Same | OK | OK |
| | | | free5GC (go-upf) | Separate | OK | OK |
| | | | | Same | OK | OK |
| | | | UPG-VPP **[1][2]** | Separate | OK | OK  |
| | | | eUPF | Separate | OK | OK |
| | | | OAI-CN5G-UPF **[8][9]** | Separate | OK | OK |
| | | free5GC | free5GC (go-upf) | Separate | OK | OK |
| | | | | Same | OK | OK |
| | | | Open5GS **[11]** | Separate | NG **[12]** | NG **[12]** |
| | | | | Same | NG **[12]** | NG **[12]** |
| | | | UPG-VPP **[1][3]** | Separate | OK | OK |
| | | | eUPF | Separate | OK | OK |
| | | | OAI-CN5G-UPF **[8]** | Separate | OK | OK |
| PacketRusher **[6]** | PacketRusher | Open5GS | Open5GS | Separate | OK | OK |
| | | | | Same | OK | OK |
| | | | free5GC (go-upf) | Separate | OK | OK |
| | | | | Same | OK | OK |
| | | | UPG-VPP **[2]** | Separate | OK | OK |
| | | | eUPF | Separate | OK | OK |
| | | | OAI-CN5G-UPF **[8][9]** | Separate | OK | OK |
| | | free5GC | free5GC (go-upf) | Separate | OK | OK |
| | | | | Same | OK | OK |
| | | | Open5GS **[11]** | Separate | OK | OK |
| | | | | Same | OK | OK |
| | | | UPG-VPP **[3]** | Separate | OK | OK |
| | | | eUPF | Separate | OK | OK |
| | | | OAI-CN5G-UPF **[8]** | Separate | OK | OK |

<a id="4g"></a>

### For 4G

| UE | RAN | C-Plane | SGW-U | PGW-U (UPF) | S5u/Sxb/SGi | Ping | iPerf3 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| srsRAN_4G **[7]** | srsRAN_4G | Open5GS | Open5GS | Open5GS | Separate | OK | OK |
| | | | | | Same | OK | OK |
| | | | | free5GC (go-upf) | Separate | OK | OK |
| | | | | | Same | OK | OK |
| | | | | UPG-VPP **[2]** | Separate | OK | OK |
| | | | | eUPF | Separate | OK | OK |
| | | | | OAI-CN5G-UPF<br>**[8][9]** | Separate | OK | OK |

<a id="footnotes"></a>

1. UPG-VPP v1.13.0 does not support `PDU Session container`. Therefore, some gNodeBs such as srsRAN_Project, may not accept GTP traffic from UPG-VPP. In that case, please refer to [this](https://github.com/s5uishida/install_vpp_upf_dpdk/tree/main#build-upg-vpp-v1130) note. In these results, I applied this temporary patch and confirmed that it worked with the gNodeB of srsRAN_Project.
2. To connect Open5GS SMF to UPG-VPP, add the following parameter `use_upg_vpp: true` in `smf.yaml`. See [here](https://github.com/open5gs/open5gs/discussions/3591#discussioncomment-11369302) for the reason.
   
   `smf.yaml`
   ```yaml
   global:
     parameter:
       use_upg_vpp: true
   ```
3. To connect free5GC SMF to UPG-VPP, add the following parameter `nwInstFqdnEncoding: true` in `smfcfg.yaml`. See [here](https://github.com/s5uishida/enable_network_instance_encoding_free5gc_v3_3_0) for the reason.
   
   `smfcfg.yaml`
   ```yaml
   configuration:
     nwInstFqdnEncoding: true
   ```
4. The MTU of the tunnel interface of UERANSIM is fixed at 1400 bytes.
5. The MTU of the tunnel interface of srsRAN_4G NR-UE is 1500 bytes by default. With this value, uplink packets are fragmented at srsRAN_Project gNodeB. So for avoiding IP fragmentation, reduce the MTU of the tunnel interface of srsRAN_4G NR-UE to 1456 bytes. This 1456 bytes is 1500 bytes minus 44 bytes. The 44 bytes is the size of the headers added when srsRAN_Project gNodeB encapsulates the uplink packets into GTP-U, and consists of IP Header (20 bytes), UDP Header (8 bytes) and GTP-U Header (12 bytes + 4 bytes) including one GTP-U Extension Header for QFI. See `3GPP TS 29.281 - 5 GTP-U header`. For example, if the tunnel interface of srsRAN_4G NR-UE is `tun_srsue`, set it as follows.

   ```
   # ip link set tun_srsue mtu 1456
   ```
6. The MTU of the tunnel interface is 1456 on Ethernet. See [here](https://github.com/HewlettPackard/PacketRusher#usage) for details.
7. The MTU of the tunnel interface of srsRAN_4G UE is 1500 bytes by default. With this value, uplink packets are fragmented at srsRAN_4G eNodeB. So for avoiding IP fragmentation, reduce the MTU of the tunnel interface of srsRAN_4G UE to 1464 bytes. This 1464 bytes is 1500 bytes minus 36 bytes. The 36 bytes is the size of the headers added when srsRAN_4G eNodeB encapsulates the uplink packets into GTP-U, and consists of IP Header (20 bytes), UDP Header (8 bytes) and GTP-U Header (8 bytes, No Sequence Number and No GTP-U Extension Header). See `3GPP TS 29.281 - 5 GTP-U header`. For example, if the tunnel interface of srsRAN_4G UE is `tun_srsue`, set it as follows.

   ```
   # ip link set tun_srsue mtu 1464
   ```
8. In my environment, when try to make OAI-CN5G-UPF work with Open5GS or free5GC C-Plane, the results of a simple operation confirmation were as follows. Please refer to [here](https://github.com/s5uishida/install_oai_upf) for the version and detailed build instructions.
   | UPF mode | Generation | Open5GS [9] | free5GC |
   | --- | --- | --- | --- |
   | Simple Switch | 4G | OK | N/A |
   | | 5G | OK | NG |
   | eBPF/XDP **(\*i)** | 5G | OK | OK |
   1. The eBPF/XDP-based OAI-CN5G-UPF requires the QFI in PDU session container within GTP-U extension header for uplink packets. Therefore, it does not support 4G.

9. The Flow Description of the SDF Filter in OAI-CN5G-UPF currently does not support IPv6. Therefore, to interoperate with Open5GS SMF, I built Open5GS with the following temporary workarounds.

<details><summary>change_open5gs_smf_sdf_flow_desc_for_oai_upf.patch</summary>

```diff
diff -ur open5gs.orig/src/smf/gx-handler.c open5gs/src/smf/gx-handler.c
--- open5gs.orig/src/smf/gx-handler.c   2026-09-28 21:35:32.000000000 +0900
+++ open5gs/src/smf/gx-handler.c        2026-10-03 19:04:31.624742704 +0900
@@ -282,7 +282,7 @@
     /* Set UE-to-CP Flow-Description and Outer-Header-Creation */
     up2cp_pdr->flow[up2cp_pdr->num_of_flow].fd = 1;
     up2cp_pdr->flow[up2cp_pdr->num_of_flow].description =
-        (char *)"permit out 58 from ff02::2/128 to assigned";
+        (char *)"permit out 58 from any to assigned";
     up2cp_pdr->num_of_flow++;
 
     ogs_assert(OGS_OK ==
diff -ur open5gs.orig/src/smf/npcf-handler.c open5gs/src/smf/npcf-handler.c
--- open5gs.orig/src/smf/npcf-handler.c 2026-09-28 21:35:32.000000000 +0900
+++ open5gs/src/smf/npcf-handler.c      2026-10-03 19:04:45.699879211 +0900
@@ -728,7 +728,7 @@
     /* Set UE-to-CP Flow-Description and Outer-Header-Creation */
     up2cp_pdr->flow[up2cp_pdr->num_of_flow].fd = 1;
     up2cp_pdr->flow[up2cp_pdr->num_of_flow].description =
-        (char *)"permit out 58 from ff02::2/128 to assigned";
+        (char *)"permit out 58 from any to assigned";
     up2cp_pdr->num_of_flow++;
 
     ogs_assert(OGS_OK ==
```

</details>

10. If `GBR QoS Flow Information` is not included in `PDU SESSION RESOURCE SETUP REQUEST` message from AMF to gNodeB, please set the 5QI value registered for the UE to Non-GBR (e.g., 9) rather than GBR.
11. To interoperate free5GC SMF with Open5GS UPF, I built free5GC SMF with the following temporary workarounds: supporting a 2-byte length for `Apply Action IE` and a 3-byte length for `Reporting Triggers IE`, respectively.

<details><summary>fix_free5gc_smf_pfcp_ie_for_open5gs_upf.patch</summary>

```diff
diff -ur smf.orig/internal/pfcp/message/build_establishment.go smf/internal/pfcp/message/build_establishment.go
--- smf.orig/internal/pfcp/message/build_establishment.go       2026-12-05 21:01:05.202951459 +0900
+++ smf/internal/pfcp/message/build_establishment.go    2026-12-08 02:40:50.519326884 +0900
@@ -389,9 +389,9 @@
                // Table 7.5.2.3-1); they are kept for the activation.
                children = append(children, newApplyActionIE(far.ApplyAction))
        case far.ForwardingParameters == nil:
-               children = append(children, ie.NewApplyAction(0x01)) // DROP
+               children = append(children, ie.NewApplyAction(0x01, 0x00)) // DROP
        default:
-               children = append(children, ie.NewApplyAction(0x02)) // FORW
+               children = append(children, ie.NewApplyAction(0x02, 0x00)) //FORW
        }
        if far.ForwardingParameters != nil {
                forwardingParameters, err := newForwardingParametersIE(far.ForwardingParameters)
diff -ur smf.orig/internal/pfcp/message/build_modification.go smf/internal/pfcp/message/build_modification.go
--- smf.orig/internal/pfcp/message/build_modification.go        2026-12-05 21:01:05.202951459 +0900
+++ smf/internal/pfcp/message/build_modification.go     2026-12-08 02:41:00.119747552 +0900
@@ -243,10 +243,7 @@
                boolMask(action.Ddpn, 0x04) |
                boolMask(action.Fssm, 0x08) |
                boolMask(action.Mbsu, 0x10)
-       if second != 0 {
-               return ie.NewApplyAction(first, second)
-       }
-       return ie.NewApplyAction(first)
+       return ie.NewApplyAction(first, second)
 }
 
 func newUpdateForwardingParametersIE(parameters *context.ForwardingParameters) (*ie.IE, error) {
diff -ur smf.orig/internal/pfcp/pfcptype/objects.go smf/internal/pfcp/pfcptype/objects.go
--- smf.orig/internal/pfcp/pfcptype/objects.go  2026-12-08 02:10:13.825847134 +0900
+++ smf/internal/pfcp/pfcptype/objects.go       2026-12-08 02:40:28.199348872 +0900
@@ -264,12 +264,7 @@
 func (r ReportingTrigger) IE() *ie.IE {
        b := make([]byte, 4)
        binary.LittleEndian.PutUint32(b, r.Flags)
-       if b[2] != 0 {
-               return ie.NewReportingTriggers(b[:3]...)
-       }
-
-       // go-pfcp requires the two-octet form used by the R15 Reporting Triggers IE.
-       return ie.NewReportingTriggers(b[:2]...)
+       return ie.NewReportingTriggers(b[:3]...)
 }
 
 func (r *ReportingTrigger) SetPERIO() { r.Flags |= RPT_TRIG_PERIO }
```

</details>

12. In my environment, it appears that the GTP-U downlink packets in this configuration do not contain a `PDU Session Container`, causing the packets to be dropped at the OCUDU gNodeB.
