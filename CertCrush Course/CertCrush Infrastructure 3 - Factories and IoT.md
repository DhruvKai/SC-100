---
tags:
  - sc100
type: concept
domain:
  - infrastructure
---

# CertCrush Infrastructure 3 - Factories and IoT

> [!IMPORTANT]
> - **Safety → keeps running → correct data → secrecy.** Office IT usually starts with secrecy.
> - **You can't change the machine. So control what reaches it, and watch what it says.**
> - **Standard answer:** split the network into zones + **Defender for IoT** listening + alerts to Sentinel or Defender XDR.
> - **IoT device:** its own certificate, with the key in a chip (TPM), and only outgoing connections.
> - **Exam trap:** an agent, an active scan or a patch programme on a controller. All three assume you may **touch** the machine.

## Purpose

The video's lesson on factories and IoT in full. Plant, water works, hospital or power station in the question? Switch to this way of thinking.

---

## Four Words

| Word | Plain meaning | Example |
| --- | --- | --- |
| **IoT** | A connected thing that measures or acts, and reports somewhere | Van tracker, shelf camera |
| **Embedded system** | A small computer inside a product, built for one job | The controller in a lift |
| **OT** | Technology that runs a physical process | Production line, water works |
| **ICS** | The control equipment inside OT | PLCs, operator screens |

---

## Why the Office Answers Fail

| Fact about the factory | So this fails |
| --- | --- |
| Machines live about 20 years | "Replace the old systems" |
| A patch may need a shutdown, perhaps twice a year, and can end the vendor's support | "Patch within 30 days" |
| The controller can't run an agent | "Deploy EDR" |
| Old protocols (Modbus, DNP3) mostly have **no sign-in** | "Use stronger passwords". Any well-formed command is obeyed |
| A scan can crash a small controller | "Run a vulnerability scan" |

**Why safety is first:** a leaked tank temperature hurts nobody. A **changed** one can.

**The test for any option:** could its first step stop the process? Then it's wrong, even if it's the most secure.

---

## Step 1: Know What's There

Many plants don't know. There's a contractor's box, an engineer's old laptop, a vendor's mobile modem, and a spreadsheet from 2016.

**If nobody knows what's connected, step one is an inventory.** Get it by **listening**:

- A **[[OT and ICS Security|Defender for IoT]]** sensor gets a **copy** of the traffic from a mirror port. By default it sends nothing to the machines.
- It learns the make, model, firmware, protocol and who talks to whom.
- **Factories are predictable.** So a strange event means more than it does in an office: a new command, a new partner, new firmware with no work order.

---

## Step 2: Split the Network

The **Purdue model** sorts the plant into levels.

| Level | What's there |
| --- | --- |
| **4–5** | Office IT, ERP |
| **3.5** | **Buffer zone** (industrial DMZ) |
| **3** | Running the site: history servers, engineering workstations |
| **2** | Operator screens |
| **1** | Controllers (PLCs) |
| **0** | Sensors, motors, valves |

- **No direct way from level 4 to level 1.** Traffic stops in the buffer zone, for example at a **copy** of the history server.
- **Data only needs to go up?** Make it one-way. The strictest sites use a **data diode**, hardware that can't send back.
- **Split sideways too.** The packing line shouldn't reach the reactor.
- **Only two controls in the budget?** Zones first, then watch between them (course advice).

---

## Step 3: Vendors

**Story:** A machine vendor wants a permanent connection to fix faults quickly. What do you offer?

| Option | Verdict | Why |
| --- | --- | --- |
| A permanent VPN to the controllers | ❌ | Always open, goes deep, and an attacker will use it too |
| A shared vendor account with MFA | ❌ | Nobody knows who did what |
| No remote access at all | ❌ | The line waits while somebody travels |
| **A jump host in the buffer zone: approved, time-limited, recorded** | ✅ | They can help, and you stay in control |

---

## Step 4: Watch, in One Place

Attacks usually start with a **phishing mail in the office**, move to an engineering workstation, and then cross into the plant.

- So send OT alerts to **[[Microsoft Sentinel]]** or **[[Microsoft Defender XDR]]**. With separate screens, nobody sees the whole story.
- **Checking your detection coverage?** Use **MITRE ATT&CK for ICS**, not the Enterprise matrix. → [[Attack Chain Models]]

**Typical alerts:** an unknown device, a programming command from the wrong workstation, new firmware on a controller, traffic between zones that never talk.

---

## When Something Happens

In the office you isolate the computer. Here, isolating it can stop a process in the middle, and that may be **worse than the attack**. Think of a furnace that loses its control.

**Three things change (course advice):**

1. **Who decides?** A named person who's responsible for safety, such as the site manager. Reachable at 3 a.m.
2. **What's agreed in advance?** Three lists, written with the engineers.
3. **Can it run by hand?** Write down how, and for how long. Running by hand is also a way to contain an attack.

| List | Example |
| --- | --- |
| **Just do it** | Block a strange address at the border, turn off a vendor account |
| **Ask first** | Cut off a zone |
| **Never without the site manager** | Anything at level 1 |

---

## IoT Devices That Talk to the Cloud

| Part | Ask for | Why |
| --- | --- | --- |
| **Identity** | One **X.509 certificate for each device**, key in a **TPM** or secure chip | A stolen device can be blocked alone. The key can't be copied |
| **Joining** | **Device Provisioning Service** | By hand, the last hundred devices get skipped |
| **Connection** | TLS, and **only outgoing** | No open port on the device |
| **Gateway** | [[Azure IoT Edge]] | For devices that can't reach the cloud themselves |
| **Cloud side** | Private access, small roles, managed identity | It's ordinary PaaS |
| **Commands** | Protect them more than measurements | Reading a temperature is harmless. Changing it isn't |

**Why not one shared key?** One device leaks it, all devices are fake-able, and you can't block just one.

**Which gateway?**

| Device | Pattern |
| --- | --- |
| Has its own identity, but no way to the cloud | **Transparent** gateway |
| Speaks an old protocol, or can't have an identity | **Translation** gateway |

→ [[IoT Device Authentication and Transport Security]]

---

## From Purchase to Bin

**Story:** 400 sensors arrive on a pallet, all with the same factory password.

| Stage | What the architect asks for |
| --- | --- |
| **1. Buy** | End date of support, signed updates, a parts list (SBOM), a contact for security problems, and a different password for each device. **The cheapest control is a line in the contract** |
| **2. Set up** | Replace the factory password with the device's own certificate |
| **3. Run** | It may only send its data. Web page and debug port off |
| **4. Update** | Signed, checked by the device, in small groups. **Plan the way back first** |
| **5. Retire** | **Revoke the identity → wipe the keys → throw it away** (course advice) |

**Why revoke first?** It works even after the device has left the building, for example in a warranty swap. Wiping needs the device in your hand.

---

## Test Yourself

1. A water works wants to know its weak points. Option: "Run a scan at night." Right?
2. Management wants production numbers in the office. How does the data travel?
3. The SOC sees a strange command to a controller. May it isolate the controller?
4. An old machine speaks Modbus and must send data to IoT Hub. How?
5. 5,000 devices share one key, and one was stolen. What now?

<details>
<summary><b>Show answers</b></summary>

1. **No.** Listen passively with Defender for IoT.
2. **Up, one way**, through the buffer zone, from a copy of the history server.
3. **Not alone.** It's level 1, so the site manager decides.
4. Through a **translation gateway**, for example IoT Edge.
5. **Change the key on all 5,000.** That's why each device needs its own identity.

</details>

---

## Related

- [[CertCrush Domain 3 - Infrastructure]] — the short version
- [[CertCrush Infrastructure 2 - Servers and Endpoints]]
- [[CertCrush Infrastructure 5 - Network Review]]
- [[OT and ICS Security]]
- [[IoT Device Authentication and Transport Security]]
- [[Trusted Platform Module (TPM)]]
- [[CertCrush Course]]

## References

- [CertCrush: operational technology](https://www.youtube.com/watch?v=QphWoHyxTbU&t=18676s): YouTube
- [Defender for IoT architecture](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/architecture): Microsoft Learn
- [IoT Edge as a gateway](https://learn.microsoft.com/en-us/azure/iot-edge/iot-edge-as-gateway): Microsoft Learn
- [Security best practices for IoT solutions](https://learn.microsoft.com/en-us/azure/iot/iot-overview-security): Microsoft Learn
