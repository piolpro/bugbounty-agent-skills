---
name: embedded-firmware-audit
description: Defensively review C/C++ firmware, embedded protocol stacks, and hardware-wallet code for fixed-width integer wraparound and underflow, FIFO/buffer/DMA bounds errors, state-machine and abort-path flaws, confirmation-screen inconsistencies, and cryptographic misuse. Load when auditing embedded, IoT, NFC/USB/BLE, or hardware-wallet source code you are authorized to review.
---

# Embedded Firmware Audit

Read-only review guidance for embedded C/C++ code: protocol stacks (NFC, USB, BLE, UART), drivers, bootloaders, and hardware wallets. Embedded bugs often come from small counters, tight buffers, and state machines that must stay consistent across interrupts, timeouts, and aborts.

## When to Use

- Reviewing firmware or embedded libraries (vendor SDKs, RTOS components, protocol stacks) for an authorized disclosure or audit.
- Reviewing hardware-wallet or secure-element code where the device must show the user exactly what it signs.
- Following up on a crash, hang, or memory corruption observed on a device or in a local emulator.

Run `scope-and-rules-check` first. Keep verification local (vendor-supported simulators, unit tests, sanitizer builds of the project's own code). Do not interact with other people's devices or live services.

## Workflow / Checklist

### 1. Orient

- [ ] Pin the firmware/SDK version or commit. Note supported chips, boards, and build options.
- [ ] Identify the execution model: bare-metal loop, RTOS tasks, interrupt handlers (ISRs), DMA callbacks.
- [ ] Identify external inputs: radio frames, USB packets, serial commands, host APDU/HID messages, sensor data, flash contents.
- [ ] Note buffer sizes and counter types; embedded code frequently uses 8- or 16-bit counters.

### 2. Fixed-width integer wraparound and underflow

- [ ] Counters and length accumulators: can a `uint8_t`/`uint16_t` counter exceed its maximum and wrap when data arrives in many small chunks?
- [ ] Remaining-length calculations such as `total - consumed` or `capacity - used`: if the subtraction is unsigned and the right side is larger, the result wraps to a large value and later bounds checks pass incorrectly.
- [ ] Check the order of operations: is the subtraction guarded by a comparison that runs first, on every path?
- [ ] Narrowing casts (e.g. `uint32_t` length stored into `uint16_t`) that truncate attacker-influenced values.
- [ ] Length fields from the wire added to header sizes or offsets without overflow checks.
- [ ] Loop bounds computed from input (`len - 1` when `len` can be 0).

Review pattern: for every subtraction or addition on a size/counter, write down the type, the possible range of each operand, and which check guarantees the result stays in range.

### 3. FIFO, buffer, and DMA bounds

- [ ] Every write into a receive FIFO or buffer is bounded by remaining capacity, using the same counter the producer updates.
- [ ] Producer (ISR/DMA) and consumer (main loop) agree on indices; wrap-around ring-buffer index math is correct at the boundary.
- [ ] DMA transfer lengths are validated against the destination buffer, not just the peripheral's maximum.
- [ ] Partial reads, retransmissions, and chained frames cannot accumulate past the buffer.
- [ ] Length reported to callers reflects bytes actually written, not bytes expected.
- [ ] Stack buffers sized for the maximum protocol frame, including optional fields.

### 4. State machines and abort paths

- [ ] Enumerate states and transitions, including timeout, error, cancel, disconnect, and reset.
- [ ] After an abort or error, are counters, lengths, pointers, and flags reset so the next operation starts clean?
- [ ] Can a late ISR or DMA completion fire after abort and write into a buffer that was released or reused?
- [ ] Are transitions validated (rejecting messages that are invalid in the current state) rather than assumed?
- [ ] Re-entrancy: can a callback trigger the same handler again while state is half-updated?
- [ ] Shared state accessed from ISR and main context is updated atomically or with interrupts masked appropriately; `volatile` alone does not make multi-step updates atomic.

### 5. Confirmation-screen consistency (WYSIWYS)

For hardware wallets and devices that ask the user to approve an action:

- [ ] The data displayed for confirmation is exactly the data that is signed or executed, from the same parsed structure, not a separately parsed copy.
- [ ] Re-parsing between display and signing cannot yield different fields (e.g. mutable buffers, streaming inputs, chunked messages).
- [ ] All security-relevant fields are shown or unambiguously summarized: recipient, amount, fees, chain/network, token/contract, derivation path, calldata meaning.
- [ ] Truncation, scrolling, or omitted fields cannot hide a different recipient or amount.
- [ ] Blind-signing modes are clearly labeled and cannot be entered silently.
- [ ] Cancel, timeout, or a new request arriving mid-confirmation cannot swap the pending operation for another.
- [ ] Address and amount formatting cannot be spoofed by look-alike characters, hidden Unicode, or unit confusion.

### 6. Cryptographic misuse

- [ ] Nonces/IVs are never reused with the same key (deterministic schemes are correctly implemented; counters cannot reset on reboot or rollback).
- [ ] Stream-cipher or keystream reuse across messages is impossible.
- [ ] MACs, signatures, and PIN/secret comparisons use constant-time comparison; early-exit `memcmp` on secrets is flagged.
- [ ] Verification results are checked; no path continues on failure.
- [ ] Keys and secrets are wiped from RAM after use where the design requires it, and are not logged over debug interfaces.
- [ ] Randomness comes from a hardware TRNG or properly seeded CSPRNG, not `rand()` or predictable timers.
- [ ] Secure boot, firmware update, and rollback protection verify signatures before use and bind versions correctly.
- [ ] Debug interfaces (JTAG/SWD, UART logs) are disabled or locked in production configurations as documented.

### 7. Confirm reachability

- [ ] Is the affected code compiled for shipped configurations?
- [ ] Can the external input reach the faulty path given protocol state and prior checks?
- [ ] What does failure cause: denial of service, memory corruption, information leak, bypass of user confirmation?

## Pitfalls & False Positives to Avoid

- Assuming a subtraction is safe because operands are "normally" ordered; check abort and error paths where counters may be reset.
- Missing that a counter is reset between frames, which may prevent accumulation, or conversely that it is not.
- Treating compiler warnings or static-analyzer hits as findings without tracing input.
- Ignoring hardware limits (FIFO depth, DMA max length) that bound values in practice, or trusting them when software can reconfigure them.
- Reporting debug-only code paths present in release builds' source but compiled out.
- Claiming key extraction or code execution from a crash without evidence.
- Overlooking that a wallet bug may only matter if it changes what is signed versus what is shown.

## Output Format

```markdown
### <Short title: e.g. uint16_t RX counter underflow in <module>>

- Version/commit: <tag or sha>
- Location: <file>:<line>, <function>
- Affected configurations: <chips / build options>
- Input: <external source and attacker position, e.g. nearby NFC peer>
- Root cause: <type, operation, missing guard>
- State/abort path involved: <if any>
- Impact: <DoS / memory corruption / info leak / confirmation bypass>, stated conservatively
- Local verification: <how it was reasoned about or observed locally, read-only>
- Suggested fix: <e.g. check remaining length before subtraction; widen counter type; reset state on abort>
```
