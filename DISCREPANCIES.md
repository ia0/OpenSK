# OpenSK vs. CTAP 2.1 Discrepancies

This document tracks compliance discrepancies between `libraries/opensk` and the
[FIDO CTAP 2.1 Proposed Standard (with Errata, June 21, 2022)][ctap21] uncovered
during a formal CTAP 2.1 specification audit.

All original file paths and line numbers below were audited against `develop`
commit **`7b369f0`** (*"Support uvCountSinceLastPinEntry in GetInfo (#842)"*,
2026-11-18). Subsequent `develop` commits through **`d45adec`** (*"Avoid panics
in USB recv and send (#857)"*) have moved some referenced files or partially
addressed specific sub-items:

- **`abbd0ae`** (*"Decrements UV retries before matching a fingerprint
  (#843)"*): decrements UV retries before fingerprint matching.
- **`4437e45`** (*"Dissolve ctap::storage and unify retry naming (#847)"*):
  split `libraries/opensk/src/ctap/storage.rs` into `ctap/credential_store.rs`,
  `ctap/mod.rs`, `ctap/client_pin.rs`, `ctap/fingerprint.rs`, and
  `ctap/config_command.rs`.
- **`7269624`** (*"Add ES384 support for OpenSK credentials (#850)"*): fixed
  Item 20's Ed25519 full-attestation `attStmt.alg` mismatch (batch and
  enterprise attestation now emit `ES256` / `-7`).
- **`4533380`** (*"Moves fingerprint enrollments behind the Fingerprint API
  (#844)"*): resolved two Item 22 state-machine follow-ups (`finish_enrollment`
  now clears `enrollment_status` on `0xFF`, and `remove_enrollment` delegates
  sensor and metadata deletion together to `Fingerprint::remove_enrollment`).

## Categorization by Impact

Because the audit translated CTAP 2.1's numbered authenticator algorithms
literally, some items below reflect deterministic multi-fault error precedence
that FIDO conformance tests likely do not constrain. Grouping the 24 items by
impact:

- **Behavioral, security, and interoperability bugs**: Items 1, 4, 5, 7 (UV
  retry mutation & over-blocking), 12 (silent PIN truncation), 17 (`alwaysUv`
  promotion, `UP_FLAG`, token-flag clearing), 18 (early `signCount` & timer),
  20 (Ed25519 full attestation `alg = -8`, fixed in `#850` / `7269624`), 21
  (continuation timer), 22 (capacity check, `templateId` mismatch, sensor info
  `modality`), 23 (out-of-bounds `get` & timer), and 24 (RP-ID capacity count).
- **Wrong error code on single-fault inputs**: Items 7 (`PIN_POLICY_VIOLATION`
  on `0x09`), 9, 10, 11 (`rpId` error code), 14, 15, 16 (unprotected
  `pinUvAuthParam`), 17 (`rk` error & `map_uv_block_error`), and 18
  (`hmac-secret` V1 error code).
- **Multi-fault error precedence & eager CBOR parser checks**: Items 6, 11
  (ordering), 13 (eager `CoseKey` parse), 16 (unused `pinUvAuthProtocol`), 19,
  20 (`epAtt` order), and the parse/param-before-auth ordering parts of 21–24.
  If less churn on parser and validation ordering is preferred, multi-fault
  error precedence can be left relaxed when multiple independent preconditions
  fail.
- **Intentional compatibility / provisioning trade-offs**: Item 3 (`0x41`
  preview), Item 5 (CTAP 2.2 `0x17`), Item 13/19 (OpenSSH `alg = -7`), and Item
  24 (`Persist::enable_enterprise_attestation` `0xFF` guard on unprovisioned
  devices).

## Design Recommendations and Intentional Exceptions

To avoid introducing a strict-mode Cargo feature or breaking existing clients,
three compatibility / forward-evolution behaviors are recommended to remain
active in `libraries/opensk`:

1. **OpenSSH `alg = -7` (`ES256`) ECDH `keyAgreement` keys** (`data_formats.rs`,
   Items 13 & 19): keep accepting `alg = -7` for OpenSSH compatibility.
2. **CTAP 2.2 member `0x17` (`uvCountSinceLastPinEntry`) in `GetInfo`**
   (`ctap/mod.rs`, Item 5): keep reporting when `feature = "fingerprint"` is
   enabled.
3. **Legacy opcode `0x41` (`AUTHENTICATOR_VENDOR_CREDENTIAL_MANAGEMENT`,
   Item 3)**: keep accepting `0x41`, while adopting preview permission semantics
   (no `cm` permission enforcement on `0x41`). If full CTAP 2.1 advertisement
   compliance is desired later, `GetInfo` can also advertise `"FIDO_2_1_PRE"`
   and `"credentialMgmtPreview": true`.

Remaining open design decisions are detailed under their respective items:
multi-fault error precedence vs. diff size, interior `0x00` handling in Item 12
(Option A vs. Option B), remaining fingerprint state-machine follow-ups in
Item 22, and the enterprise-attestation provisioning invariant vs. gating
`"ep"` in Item 24.

## State Machine, `GetInfo`, and `Reset`

### 1. `pinUvAuthToken` expiration does not clear stateful commands

- **CTAP 2.1**: Section 6 ("Authenticator API") mandates that an authenticator
  MUST discard the state for a stateful command if the `pinUvAuthToken` that
  authenticated the state-initializing command expires.
- **OpenSK**: `CtapState::process_parsed_command` in
  `libraries/opensk/src/ctap/mod.rs` (lines 681–705) calls
  `self.client_pin.update_timeouts(env)` without clearing
  `self.stateful_command_permission`. Because stateful commands start an
  independent 30-second timer when initialized, an enumeration or multi-account
  assertion started near the end of a token's 30-second lifetime continues
  succeeding after the `pinUvAuthToken` has expired.

### 2. `GetInfo` advertises `"uvAcfg": true` without built-in UV

- **CTAP 2.1**: Section 6.4 (`uvAcfg` option ID) specifies that `"uvAcfg": true`
  indicates support for requesting the `acfg` permission via
  `getPinUvAuthTokenUsingUvWithPermissions` (built-in user verification).
- **OpenSK**: `CtapState::process_get_info` in
  `libraries/opensk/src/ctap/mod.rs` (lines 1407–1408) unconditionally emits
  `("uvAcfg", true)` whenever `feature = "config_command"` is enabled, even when
  `feature = "fingerprint"` is disabled (`"uv"` absent and
  `getPinUvAuthTokenUsingUvWithPermissions` unimplemented).

### 3. Prototype `CredentialManagement` (`0x41`) advertisement and permissions

- **CTAP 2.1**: Section 6.4 (`credentialMgmtPreview`) and Section 6.13 require
  authenticators supporting opcode `0x41` to advertise `"FIDO_2_1_PRE"` in
  `versions` and `"credentialMgmtPreview": true` in `options`, and state that
  `0x41` does not enforce `pinUvAuthToken` permissions (for `getPinToken`
  compatibility).
- **OpenSK**: `Command::deserialize` in
  `libraries/opensk/src/ctap/command.rs` (lines 81, 129–135) aliases `0x41` to
  `0x0A` (`AuthenticatorCredentialManagement`), never advertises
  `"FIDO_2_1_PRE"` or `"credentialMgmtPreview"` in `GetInfo`, and enforces
  `PinPermission::CredentialManagement` (`cm`) in
  `libraries/opensk/src/ctap/credential_management.rs` (line 320).

### 4. Disabled signature counter emits `1` instead of `0`

- **CTAP 2.1 / WebAuthn**: CTAP 2.1 Section 6.1 and WebAuthn Section 6.5.1
  specify that authenticators without an incrementing signature counter MUST
  return a constant `signCount` of `0`.
- **OpenSK**: When `Customization::use_signature_counter()` is `false`,
  `CtapState::increment_global_signature_counter` (`ctap/mod.rs`, lines 603–609)
  is a no-op, while `Persist::global_signature_counter` in
  `libraries/opensk/src/api/persist.rs` (lines 138–145) returns
  `INITIAL_SIGNATURE_COUNTER = 1` when the storage entry is absent, causing
  `generate_auth_data` (`ctap/mod.rs`, lines 1524–1529) to emit `1` on every
  registration and assertion (triggering Relying Party clone detection). (Does
  not affect default configurations where `use_signature_counter()` is `true`.)

### 5. Non-default Cargo feature discrepancies (`config_command`, `fingerprint`)

- **Without `feature = "config_command"`**:
    - `process_get_info` (`ctap/mod.rs`, lines 1456–1458) still emits `0x10`
      (`maxRPIDsForSetMinPINLength`) even though `"setMinPINLength"` is omitted,
      violating CTAP 2.1 Section 6.4 (`0x10` MUST ONLY be present iff
      `setMinPINLength` is supported).
    - `storage::enterprise_attestation` in
      `libraries/opensk/src/ctap/storage.rs` (lines 276–279 at `7b369f0`; moved
      to `ctap/mod.rs` in `4437e45`) returns
      `customization().enterprise_attestation_mode().is_some()` even after
      `authenticatorReset`, violating CTAP 2.1 Section 6.6 and Section 7.1.3.
- **With `feature = "fingerprint"`**:
    - `process_get_info` (`ctap/mod.rs`, lines 1415–1420) omits
      `("uvBioEnroll", true)` while `client_pin.rs` permits requesting `be` in
      `getPinUvAuthTokenUsingUvWithPermissions`, violating CTAP 2.1
      Section 6.5.5.7.3.
    - `perform_built_in_uv` in `libraries/opensk/src/ctap/fingerprint.rs`
      (lines 143–147) returns `CTAP2_ERR_UV_BLOCKED` without zeroing
      `uv_retries` when `has_pin && pin_retries == 0`, violating CTAP 2.1
      Section 6.5.3.1 step 3.
    - `process_get_info` (`ctap/mod.rs`, lines 1474–1477) emits CBOR member
      `0x17` (`uvCountSinceLastPinEntry`), a CTAP 2.2 addition beyond CTAP 2.1's
      `0x01`–`0x15` members (intentional forward-evolution exception).

## `authenticatorClientPIN` and `pinUvAuthToken`

### 6. Mandatory and eager `pinUvAuthProtocol` parsing in `ClientPIN`

- **CTAP 2.1**: Section 6.5.5, Section 6.5.5.2 (`getPINRetries`), and
  Section 6.5.5.3 (`getUVRetries`) mark `pinUvAuthProtocol` (`0x01`) as
  Optional and omit it on retry-count queries; Section 6.5.5.5–Section 6.5.5.7
  check mandatory subcommand parameters (`CTAP2_ERR_MISSING_PARAMETER`) before
  checking whether `pinUvAuthProtocol` is supported
  (`CTAP1_ERR_INVALID_PARAMETER`).
- **OpenSK**: `AuthenticatorClientPinParameters::try_from` in
  `libraries/opensk/src/ctap/command.rs` (lines 363–364) and
  `ClientPin::process_command` (`client_pin.rs`, line 514) require and validate
  `pinUvAuthProtocol` (`0x01`) up front for all `ClientPIN` subcommands.

### 7. `forcePINChange` error code and UV over-blocking in `ClientPIN`

- **CTAP 2.1**: Section 6.5.5.7.2 mandates returning
  `CTAP2_ERR_PIN_POLICY_VIOLATION` (`0x37`) when `forcePINChange` is `true`
  during `getPinUvAuthTokenUsingPinWithPermissions` (`0x09`), whereas legacy
  `getPinToken` (`0x05`, Section 6.5.5.7.1) returns `CTAP2_ERR_PIN_INVALID`
  (`0x31`), and `getPinUvAuthTokenUsingUvWithPermissions` (`0x06`,
  Section 6.4 and Section 6.5.5.7.3) is not blocked by `forcePINChange`.
- **OpenSK**: `process_get_pin_uv_auth_token_using_pin_with_permissions` in
  `libraries/opensk/src/ctap/client_pin.rs` (line 499) delegates to
  `process_get_pin_token` (lines 353–355), returning `CTAP2_ERR_PIN_INVALID`
  instead of `CTAP2_ERR_PIN_POLICY_VIOLATION`; and
  `process_get_pin_uv_auth_token_using_uv_with_permissions` (lines 413–418)
  executes `perform_built_in_uv` (mutating persistent `uv_retries`) and then
  erroneously rejects built-in UV token requests with `CTAP2_ERR_PIN_INVALID`
  when `force_pin_change` is set.

### 8. Permission authorization, masking, and `u8` truncation in `ClientPIN`

- **CTAP 2.1**: Section 6.5.5.7.2 and Section 6.5.5.7.3 state verbatim:
  *"If the authenticator receives a permissions parameter with value 0, return
  `CTAP1_ERR_INVALID_PARAMETER`."* and *"Undefined permissions present in the
  permissions parameter are ignored."* Defined permission bits (`0x01`–`0x20`)
  require returning `CTAP2_ERR_UNAUTHORIZED_PERMISSION` (`0x40`) when they lack
  backing options (for example, `be` `0x08` when `bioEnroll` / `uvBioEnroll` is
  absent).
- **OpenSK**:
    - `command.rs` (lines 370–375) truncates the CBOR unsigned integer
      `permissions` via `p as u8`, causing non-zero wire inputs with only high
      bits set (such as `0x100`) to truncate to `0u8`.
    - `client_pin.rs` (lines 430, 500) stores undefined low-byte bits (`0x40`,
      `0x80`) unmasked in `PinUvAuthTokenState` via `set_permissions`.
    - `client_pin.rs` (lines 397–403, 483–490) checks only `acfg` (`0x20`) when
      `feature = "config_command"` is disabled, omitting `be` (`0x08` when
      `fingerprint` is disabled), `cm` (`0x04`), and `lbw` (`0x10`).

A `0x100` wire-input counterexample exposes the `u64 as u8` cast in
`libraries/opensk/src/ctap/command.rs` (lines 370–375):

```rust
// We expect a bit field of 8 bits, and drop everything else.
// This means we ignore extensions in future versions.
let permissions = permissions
    .map(extract_unsigned)
    .transpose()?
    .map(|p| p as u8);
```

If a future-version platform (for example, CTAP 2.3+) sends CBOR unsigned
integer `permissions = 0x100` (only bit 8 set), `p as u8` truncates it to
`0u8`, which then triggers the `permissions == 0` check in `client_pin.rs`
(lines 394 and 480) and returns `CTAP1_ERR_INVALID_PARAMETER`—even though the
wire value is non-zero (while `0x101` truncates to `0x01` and succeeds).

### 9. Wrong-length `pinUvAuthParam` and `newPinEnc` error codes

- **CTAP 2.1**: Section 6.5.6 (`verify` for Protocol One) and Section 6.5.7
  (`verify` for Protocol Two) specify that `verify` returns an error if
  `signature` is not 16 bytes (V1) or 32 bytes (V2), and Section 6.5.5.5 /
  Section 6.5.5.6 specify that `decrypt(sharedSecret, newPinEnc)` errors return
  `CTAP2_ERR_PIN_AUTH_INVALID` (`0x33`).
- **OpenSK**: `verify_v1` and `verify_v2` in
  `libraries/opensk/src/ctap/pin_protocol.rs` (lines 178–197) return
  `CTAP1_ERR_INVALID_PARAMETER` (`0x02`) on wrong MAC length, and `aes256_cbc`
  decryption in `libraries/opensk/src/ctap/crypto_wrapper.rs` (lines 52–54,
  propagated via `decrypt_pin` at `client_pin.rs` line 71) returns
  `CTAP1_ERR_INVALID_PARAMETER` (`0x02`) when `new_pin_enc` is empty or not a
  multiple of 16 bytes.

### 10. Unset-PIN error code in `verify_pin_hash_enc`

- **CTAP 2.1**: Section 8.2 defines `CTAP2_ERR_PIN_NOT_SET` (`0x35`, "No PIN
  has been set") when a PIN-verifying operation is invoked before any PIN is
  configured.
- **OpenSK**: `ClientPin::verify_pin_hash_enc` in `client_pin.rs`
  (lines 205–208) returns `CTAP2_ERR_PUAT_REQUIRED` (`0x36`).

### 11. Missing-parameter ordering and `rpId` error code in `0x06` / `0x09`

- **CTAP 2.1**: Section 6.5.5.7 marks `rpId` (`0x0A`) as Required for `mc`
  (`0x01`) and `ga` (`0x02`), and Section 6.5.5.7.2 / Section 6.5.5.7.3 step 1
  mandates returning `CTAP2_ERR_MISSING_PARAMETER` (`0x14`) when any mandatory
  parameter is absent, before validating `permissions` values.
- **OpenSK**: `process_get_pin_uv_auth_token_using_pin_with_permissions` in
  `client_pin.rs` (lines 477–499) checks `permissions == 0`
  (`CTAP1_ERR_INVALID_PARAMETER`) and `UNAUTHORIZED_PERMISSION` before
  delegating to `process_get_pin_token` (lines 342–343) where missing
  `keyAgreement` and `pinHashEnc` are checked; and both `0x06` (lines 394–410)
  and `0x09` (lines 480–497) check `permissions` before missing `rpId` (`0x0A`),
  returning `CTAP1_ERR_INVALID_PARAMETER` (`0x02`) instead of
  `CTAP2_ERR_MISSING_PARAMETER` (`0x14`) when `rpId` is omitted.

### 12. Interior zero bytes in `paddedNewPin` (`decrypt_pin`)

- **CTAP 2.1**: CTAP 2.1 PS Errata (2022-06-21) settles interior `0x00` bytes
  with three explicit passages:
    1. **Section 6.5.1 ("PIN Composition Requirements")** requires platforms to
       enforce *"PIN MUST NOT end in a 0x00 byte"*—forbidding only *trailing*
       `0x00`, not interior `0x00`, since `U+0000` is valid UTF-8.
    2. **Section 6.5.5.5 ("Setting a new PIN")** and **Section 6.5.5.6
       ("Changing existing PIN")** specify the platform step as *"newPinEnc:
       the result of calling encrypt(shared secret, paddedPin) where paddedPin
       is newPin padded on the right with 0x00 bytes to make it 64 bytes
       long."*
    3. Both sections then state verbatim for the authenticator: *"The
       authenticator drops all trailing 0x00 bytes from `paddedNewPin` to
       produce `newPin`."*, check `newPin` against the minimum PIN length
       (`CTAP2_ERR_PIN_POLICY_VIOLATION` if too short), and add: *"An
       authenticator MAY impose arbitrary, additional constraints on PINs. If
       `newPin` fails to satisfy such additional constraints, the authenticator
       returns `CTAP2_ERR_PIN_POLICY_VIOLATION`."*
- **OpenSK**: `decrypt_pin` in `client_pin.rs` (lines 75–81) truncates at the
  *first* `0x00` byte (`position(|&c| c == 0)`). For example, `"1234\x005678"`
  is silently truncated to `"1234"` and returns `CTAP2_OK`, storing a different
  PIN than what the platform sent without returning
  `CTAP2_ERR_PIN_POLICY_VIOLATION`.
- **Compliant design options**:
    - **Option A**: strip only trailing `0x00` bytes via
      `rposition(|&c| c != 0)`, matching *"drops all trailing 0x00 bytes"*.
    - **Option B**: strip trailing `0x00` bytes and reject any remaining
      interior `0x00` byte with `CTAP2_ERR_PIN_POLICY_VIOLATION` under the
      *"MAY impose arbitrary, additional constraints"* clause.

### 13. `keyAgreement` `COSE_Key` `alg = -7` acceptance and eager parse errors

- **CTAP 2.1**: Section 6.5.6 (`ecdh` / `getPublicKey`) requires the ECDH
  `keyAgreement` (`0x03`) `COSE_Key` to use `alg = -25` (`ECDH-ES+HKDF-256`) on
  P-256, and Section 6.5.5.5–Section 6.5.5.7 return
  `CTAP1_ERR_INVALID_PARAMETER` (`0x02`) at the `decapsulate` step when
  `keyAgreement` is malformed or uses another algorithm.
- **OpenSK**:
    - `CoseKey::try_into_ecdh_public_key` in
      `libraries/opensk/src/ctap/data_formats.rs` (lines 813–818) accepts
      `alg = -7` (`ES256_ALGORITHM`) and completes ECDH with `CTAP2_OK`. This is
      an intentional OpenSSH compatibility workaround and is recommended to
      remain active.
    - Independently of `alg = -7`, `CoseKey::try_from` (`data_formats.rs`,
      lines 874–901, run eagerly for all `ClientPIN` subcommands at
      `command.rs` line 366) returns `CTAP2_ERR_UNSUPPORTED_ALGORITHM` (`0x26`)
      for unsupported `alg`/`kty`/`crv` and `CTAP2_ERR_MISSING_PARAMETER`
      (`0x14`, line 882) when EC2 `y` is absent, before subcommand,
      missing-parameter, or `PIN_BLOCKED` checks.

## `authenticatorMakeCredential` and `authenticatorGetAssertion`

### 14. `GetAssertion` `options.rk` error code

- **CTAP 2.1**: Section 6.2.2 step 4.4 mandates returning
  `CTAP2_ERR_UNSUPPORTED_OPTION` (`0x2B`) if the `rk` option is present in
  `authenticatorGetAssertion`.
- **OpenSK**: `GetAssertionOptions::try_from` in
  `libraries/opensk/src/ctap/data_formats.rs` (lines 489–493) returns
  `CTAP2_ERR_INVALID_OPTION` (`0x2C`).

### 15. User-presence timeout error code in `MakeCredential` and `GetAssertion`

- **CTAP 2.1**: Section 6.1.2 (steps 1.2 and 14) and Section 6.2.2 (steps 1.2,
  9, and 12.2.3.3) specify returning `CTAP2_ERR_OPERATION_DENIED` (`0x27`) if
  the user declines permission or the user-presence operation times out (unlike
  `Reset` in Section 6.6 and `Selection` in Section 6.9, which specify
  `CTAP2_ERR_USER_ACTION_TIMEOUT` `0x2F`).
- **OpenSK**: `check_user_presence` in `libraries/opensk/src/ctap/mod.rs`
  (lines 352–354) returns `CTAP2_ERR_USER_ACTION_TIMEOUT` (`0x2F`) for all
  callers, including `process_make_credential` and `process_get_assertion`.

### 16. Unused `pinUvAuthProtocol` check and unprotected `pinUvAuthParam`

- **CTAP 2.1**: Section 6.1.2 step 2 and Section 6.2.2 step 2 validate
  `pinUvAuthProtocol` only when `pinUvAuthParam` is present; and Section 6.1.2
  step 11 / Section 6.2.2 step 6 verify non-empty `pinUvAuthParam` only when
  the authenticator is protected by some form of user verification (skipping UV
  otherwise, or failing earlier when `alwaysUv = true`).
- **OpenSK**: `command.rs` (lines 240–242, 318–319) and `pin_uv_auth_precheck`
  (`mod.rs`, lines 798–800) reject unsupported `pinUvAuthProtocol` values with
  `CTAP1_ERR_INVALID_PARAMETER` even when `pinUvAuthParam` is absent; and
  `process_make_credential` (`mod.rs`, lines 866–868) and
  `process_get_assertion` (`mod.rs`, lines 1261–1263) return CTAP 2.0's
  `CTAP2_ERR_PIN_NOT_SET` (`0x35`) when `!has_user_verification(env)`.

### 17. Built-in UV promotion, `UP` bit, and error mapping (`fingerprint`)

- **CTAP 2.1**:
    - Section 6.1.2 step 6.3 and Section 6.2.2 step 5.4 set `options.uv = true`
      automatically when `alwaysUv = true`, `pinUvAuthParam` is absent, and
      built-in `uv` is configured.
    - Section 6.1.2 step 13.2 and Section 6.2.2 step 8 state verbatim (for
      `GetAssertion`): *"If evidence of user interaction was provided as part of
      Step 6.2 (i.e., by invoking `performBuiltInUv()`): Set the `"up"` bit to
      true in the response. Go to Step 10"*. Jumping to Step 10 also skips Step
      9's `clearUserPresentFlag()`, `clearUserVerifiedFlag()`, and
      `clearPinUvAuthTokenPermissionsExceptLbw()` (likewise in
      `MakeCredential` Section 6.1.2 step 13.2) when `pinUvAuthParam` is absent
      and `performBuiltInUv()` supplied user interaction.
    - Section 6.1.2 step 7.1.1 returns `CTAP2_ERR_OPERATION_DENIED` (`0x27`)
      when `rk = true` without UV on an authenticator protected solely by
      built-in UV (`clientPin = false`), and `CTAP2_ERR_PUAT_REQUIRED` (`0x36`)
      when `clientPin = true`.
    - Section 6.1.2 step 11.2.3 and Section 6.2.2 step 6.2.3 map exhausted
      internal built-in UV attempts (`CTAP2_ERR_UV_INVALID` or
      `CTAP2_ERR_UV_BLOCKED`) to `CTAP2_ERR_PUAT_REQUIRED` first if a usable
      PIN is configured (`clientPin = true`), else `CTAP2_ERR_PIN_BLOCKED` (if
      `uvRetries == 0`), else `CTAP2_ERR_OPERATION_DENIED`.
- **OpenSK**: Even after prior UP/UV fixes already in `7b369f0` (`90639f4` #749
  `has_valid_up`, `e7dbb5c` #802 `clear_token_flags` on `GetAssertion` with
  `options.up`, and `e7e4a1c` #813 `exclude_list` UP), `mod.rs` (lines 889–900,
  942–945, 1280–1298, 1344–1349) never promotes `options.uv` under `alwaysUv`,
  calls `clear_token_flags()` whenever `options.up` is true even after built-in
  UV without a `pinUvAuthToken` (lines 945, 1348), omits `UP_FLAG` in
  `GetAssertion` when `options.uv = true` and `options.up = false` (emitting
  `uv = 1, up = 0`), unconditionally returns `CTAP2_ERR_PUAT_REQUIRED` on line
  900, and `map_uv_block_error` (`mod.rs`, lines 280–286) leaves
  `CTAP2_ERR_UV_INVALID` unmapped while mapping `CTAP2_ERR_UV_BLOCKED` to
  `CTAP2_ERR_PIN_BLOCKED` even when a PIN is set (`pin_retries > 0`).

In `libraries/opensk/src/ctap/mod.rs` (lines 1280–1298 at `7b369f0`, unchanged
at `d45adec` lines 1362–1381), `GetAssertion` sets `UP_FLAG` solely from
`options.up`:

```rust
None => {
    if options.uv {
        #[cfg(not(feature = "fingerprint"))]
        return Err(Ctap2StatusCode::CTAP2_ERR_INVALID_OPTION);
        #[cfg(feature = "fingerprint")]
        map_uv_block_error(perform_built_in_uv(env, channel, true))?;
        #[cfg(feature = "fingerprint")]
        UV_FLAG
    } else { ... }
}
...
if options.up {
    flags |= UP_FLAG;
}
```

When a platform invokes `GetAssertion` with `options.uv = true` and
`options.up = false` (and no `pinUvAuthParam`), `perform_built_in_uv` runs and
sets `UV_FLAG`, but `flags |= UP_FLAG` is skipped, returning `uv = 1, up = 0`.

### 18. `hmac-secret` validation, early `signCount`, and assertion timer

- **CTAP 2.1**:
    - Section 12.5 defaults an omitted `hmac-secret` `pinUvAuthProtocol`
      (`0x04`) to `1` and returns `CTAP2_ERR_PIN_AUTH_INVALID` (`0x33`) if `1`
      is unsupported, before checking `options.up = false`
      (`CTAP2_ERR_UNSUPPORTED_OPTION`).
    - Section 6.2.2 runs UV (step 6) and `CTAP2_ERR_NO_CREDENTIALS` (step 7)
      before extension processing (step 10), and validates extensions before
      signing / incrementing `signCount` (step 13).
    - Section 6.3 resets the mandatory 30-second stateful assertion timer on
      every `authenticatorGetNextAssertion` call over non-NFC transports.
- **OpenSK**:
    - `data_formats.rs` (line 413) defaults omitted `0x04` to `V1`, and
      `process_hmac_secret` (`client_pin.rs`, line 634) returns
      `CTAP1_ERR_INVALID_PARAMETER` (`0x02`) if `V1` is disabled.
    - `process_get_assertion` (`mod.rs`, lines 1251–1254) checks `hmac-secret`
      with `!options.up` before UV and `NO_CREDENTIALS`, and increments
      `global_signature_counter` (line 1351) before `assertion_response` runs
      `process_hmac_secret` (line 1138).
    - `next_assertion_credential` (`mod.rs`, lines 509–523) checks timer expiry
      without resetting the 30-second timer on `GetNextAssertion`.

### 19. Eager CBOR parser validation, entity bounds, and `hmac-secret` ECDH

- **CTAP 2.1**: Section 6.1.2 and Section 6.2.2 run Step 1 zero-length
  `pinUvAuthParam` probes and Step 3 `pubKeyCredParams` algorithm checks before
  validating `options` or extensions; Section 6.1 allows empty `user.id`
  (`byte[]`) and imposes no 253-byte `rp.id` bound at CTAP level; Section 12.1
  validates `credProtect` in `{1, 2, 3}`; and Section 12.5 / Section 6.5.6
  require `alg = -25` (`ECDH-ES+HKDF-256`) on `hmac-secret` `keyAgreement`.
- **OpenSK**:
    - `command.rs` (lines 200–242, 306–319) and `data_formats.rs` (lines 44,
      334–338, 374–378, 409–413, 448–452, 489–493, 594, 874–901, 943–948)
      validate `rp.id` (`1..=253` bytes), `user.id` (`1..=64` bytes),
      `credProtect ∉ 1..=3` (`CTAP2_ERR_CBOR_UNEXPECTED_TYPE`),
      `"largeBlobKey": false`, `options.up = false`, `options.rk`,
      `pinUvAuthProtocol`, and `hmac-secret` `keyAgreement` during
      `Command::deserialize`, preempting Step 1 probes and Step 3 checks.
    - `CoseKey::try_into_ecdh_public_key` (`data_formats.rs`, lines 813–818)
      also accepts `alg = -7` (`ES256`) on `hmac-secret` `keyAgreement`
      (intentional OpenSSH compatibility workaround, same as Item 13).

### 20. `MakeCredential` `epAtt` order, Ed25519 full attestation, and `0xFF`

- **CTAP 2.1 / WebAuthn**: CTAP 2.1 Section 6.1.2 checks `options.uv`,
  `alwaysUv`, and `makeCredUvNotRqd` (steps 5–8) before `enterpriseAttestation`
  (step 9); WebAuthn Section 8.2 requires `attStmt.alg` in full `"packed"`
  attestation to match the attestation key's algorithm; and CTAP 2.1 Section 8.2
  reserves `0xF0`–`0xFF` as vendor-specific error codes.
- **OpenSK**:
    - `process_make_credential` (`mod.rs`, lines 839–901) checks
      `enterprise_attestation` before `options.uv`, `always_uv`, and
      `options.rk`.
    - *(Fixed in `7269624` / #850)* At `7b369f0`, under `feature = "ed25519"`
      with batch or enterprise attestation, lines 1072–1082 signed
      `signature_data` with `EcdsaSk<E>` (`ES256`, `-7`) while emitting
      `att_stmt.alg = -8` (`Eddsa`). Commit `7269624` fixed this by emitting
      `SignatureAlgorithm::Es256` (`-7`) for batch and enterprise attestation.
    - Lines 1019, 1026, 1071, and 1073 return `CTAP2_ERR_VENDOR_INTERNAL_ERROR`
      (`0xFF`) on key-wrap or attestation lookup errors.

## Management, Enrollment, Large Blobs, and Configuration

### 21. `CredentialManagement` parameter order, `pinUvAuthProtocol`, and timer

- **CTAP 2.1**:
    - Section 6.8.2–Section 6.8.6 check mandatory `subCommandParams` fields
      (`CTAP2_ERR_MISSING_PARAMETER`, step 2) before `pinUvAuthProtocol` support
      (step 3) and `pinUvAuthToken` MAC / `cm` permission verification (step 4).
    - Section 6.8 marks `pinUvAuthProtocol` (`0x03`) as Optional and omits it on
      `enumerateRPsGetNextRP` (`0x03`) and
      `enumerateCredentialsGetNextCredential` (`0x05`).
    - Section 6 mandates resetting the 30-second stateful command timer on each
      continuation command.
- **OpenSK**:
    - `AuthenticatorCredentialManagementParameters::try_from` in
      `libraries/opensk/src/ctap/command.rs` (lines 634–636) validates
      `pinUvAuthProtocol` eagerly at CBOR parse time for all subcommands
      (including `0x03`/`0x05`, and before Step 1 `CTAP2_ERR_PUAT_REQUIRED`).
    - `process_credential_management` in
      `libraries/opensk/src/ctap/credential_management.rs` (lines 312–370) runs
      `verify_pin_uv_auth_token_with_params` and `has_permission(cm)` before
      decoding `sub_command_params` and checking mandatory fields.
    - `next_enumerate_rp` and `next_enumerate_credential` in
      `libraries/opensk/src/ctap/mod.rs` (lines 525–548) check timer expiry
      without resetting the 30-second continuation timer.

### 22. `BioEnrollment` capacity check, `templateId` stability, and sensor info

- **CTAP 2.1**:
    - Section 6.7.4 (`enrollBegin` / `enrollCaptureNextSample`) requires
      checking `CTAP2_ERR_FP_DATABASE_FULL` (`0x17`) up front when biometric
      storage is full, and specifies that the `templateId` (`0x04`) returned by
      `enrollBegin` identifies the newly enrolled template.
    - Section 6.7.3 (`getFingerprintSensorInfo`) specifies response fields
      `fingerprintKind` (`0x02`), `maxCaptureSamplesRequiredForEnroll` (`0x03`),
      and `maxTemplateFriendlyName` (`0x08`), without `modality` (`0x01`).
    - Section 6.7.4–Section 6.7.8 check mandatory `subCommandParams` fields and
      `friendlyName` byte length (`CTAP1_ERR_INVALID_LENGTH`, Section 6.7.7 step
      4) before `verify(pinUvAuthToken, ...)` and `be` permission; and Section
      6.7.2 / Section 6.7.3 / Section 6.7.5 omit `pinUvAuthProtocol`.
- **OpenSK**:
    - `enroll_begin` in `libraries/opensk/src/ctap/fingerprint.rs`
      (lines 230–258) omits the upfront database-capacity check, returning
      `CTAP2_OK` on `enrollBegin` when full and failing only on the final sample
      (at `finish_enrollment` in `7b369f0`, lines 210–227, or at
      `capture_sample` after `4533380` / #844); and when the sensor omits
      `hardware_id` on `enrollBegin` (lines 241–248, 275–277), it returns a
      random `temporary_id` in `0x04` and later persists a different
      `hardware_id`.
    - `get_fingerprint_sensor_info` (`fingerprint.rs`, line 342) emits
      `modality: Some(1)` (`0x01`) alongside `0x02`, `0x03`, and `0x08`.
    - `command.rs` (lines 423–425) validates `pinUvAuthProtocol` eagerly at CBOR
      parse time for all subcommands, and `process_bio_enrollment` in
      `fingerprint.rs` (lines 390–425) runs
      `verify_pin_uv_auth_token_with_params` and `has_permission(be)` before
      mandatory `subCommandParams` and `max_template_friendly_name` checks.
      Prototype `0x40` is not implemented.
- **Additional fingerprint state-machine follow-ups**: Beyond the three items
  above (and fingerprint issues in Items 5, 7, and 17), note that `abbd0ae`
  (#843) fixed pre-match UV retry decrement and `4533380` (#844) resolved two
  cleanup bugs (`finish_enrollment` now clears `enrollment_status` on `0xFF`,
  and `remove_enrollment` deletes sensor template and metadata together behind
  `Fingerprint::remove_enrollment`). Remaining lifecycle issues in
  `fingerprint.rs` at `d45adec`:
    - `EnrollmentStatus` is not tracked as a `StatefulCommand`: there is no
      30-second inactivity timeout, no invalidation when `pinUvAuthToken`
      expires or is rotated, no cancellation when another command is
      interleaved, and `reset()` clears in-memory
      `fingerprint_enrollment_status` without calling
      `env.fingerprint().cancel_enrollment()`.
    - No `CTAPHID_KEEPALIVE` or `CTAPHID_CANCEL` during enrollment: unlike
      `perform_built_in_uv` (`check_fingerprint_loop`), `enroll_begin` and
      `enroll_capture_next_sample` call
      `env.fingerprint().capture_sample(timeout_ms)` in a single blocking call
      with no `Channel`, so they cannot send keepalive packets or handle
      cancellation while waiting for a finger.
    - Calling `enroll_begin` while an enrollment is already active calls
      `enrollment_status.clear()` and `prepare_enrollment()` without calling
      `cancel_enrollment()` first.

### 23. `LargeBlobs` out-of-bounds `get`, stateful timer, and parse order

- **CTAP 2.1**:
    - Section 6.10.2 step 4.4 mandates returning `CTAP1_ERR_INVALID_PARAMETER`
      (`0x02`) on a `get` request when `offset > largeBlobArray.length`.
    - Section 6 requires keeping stateful command sessions alive as long as no
      more than 30 seconds elapse between consecutive continuation commands
      (allowing authenticators a `MAY` accommodation to drop sessions on
      interleaved commands).
    - Section 6.10.2 step 5.1 checks `set.length > maxFragmentLength`
      (`CTAP1_ERR_INVALID_LENGTH`) before step 5.2/5.3 `length` presence
      (`CTAP1_ERR_INVALID_PARAMETER`) and step 5.4 `pinUvAuthProtocol`.
- **OpenSK**:
    - `LargeBlobState::process_command` and `get_large_blob_array` in
      `libraries/opensk/src/ctap/large_blobs.rs` (lines 61–63, 160–186) return
      `Ok(vec![])` when `offset > largeBlobArray.length` (or
      `CTAP1_ERR_INVALID_LENGTH` when `offset.checked_add(get)` overflows
      `usize`).
    - `mod.rs` (lines 551–565, 687, 756–759) starts a single non-resetting
      30-second `StatefulCommand::LargeBlob` timer on the first `get` or `set`
      call without resetting it across subsequent `set` fragments, so a write
      following an earlier `get` or multi-chunk `set` can expire in `< 30`
      seconds between consecutive fragments.
    - `command.rs` (lines 545–559) eagerly validates `pinUvAuthProtocol` and
      `(offset == 0) != length.is_some()` at CBOR parse time, preempting
      `CTAP1_ERR_INVALID_LENGTH`, `CTAP1_ERR_INVALID_SEQ`, and
      `CTAP2_ERR_PUAT_REQUIRED`.

### 24. `AuthenticatorConfig` step order, RP-ID capacity, and `0xFF` errors

- **CTAP 2.1**:
    - Section 6.11 step 2 checks whether `subCommand` is supported before step 4
      `pinUvAuthToken` / `acfg` verification. (Note: Section 6.11 step 2 names
      `CTAP1_ERR_INVALID_PARAMETER` while Section 8.1 names
      `CTAP2_ERR_INVALID_SUBCOMMAND`; either is consistent with CTAP 2.1.)
    - Section 6.11 validates `pinUvAuthProtocol` only in step 4.2 when UV is
      required and `pinUvAuthParam` is present, and Section 6.11.1 returns
      `CTAP2_OK` when `enableEnterpriseAttestation` is supported and authorized.
    - Section 6.4 (`0x10`) defines `maxRPIDsForSetMinPINLength` as the maximum
      number of RP IDs accepted *"in addition to pre-configured list
      authenticator may have"*, and Section 6.11.4 accepts arbitrary UTF-8 RP ID
      strings up to that bound.
- **OpenSK**:
    - `process_config` in `libraries/opensk/src/ctap/config_command.rs`
      (lines 106–132) runs Step 4 UV and `acfg` verification before checking
      whether `enableEnterpriseAttestation` (lines 38–43) or `vendorPrototype`
      (line 131) is supported, returning `CTAP2_ERR_PUAT_REQUIRED` /
      `CTAP2_ERR_PIN_AUTH_INVALID` instead of `CTAP1_ERR_INVALID_PARAMETER`.
    - `command.rs` (lines 597–599) validates `pinUvAuthProtocol` eagerly at CBOR
      parse time even when UV is not required (unprotected authenticator or Step
      3 `toggleAlwaysUv` bypass) or when `pinUvAuthParam` is absent.
    - `Persist::enable_enterprise_attestation` in
      `libraries/opensk/src/api/persist.rs` (lines 423–428 at `7b369f0`,
      lines 426–431 at `d45adec`) returns `CTAP2_ERR_VENDOR_INTERNAL_ERROR`
      (`0xFF`) when enterprise attestation is enabled in `Customization` (`"ep"`
      advertised) without a stored `AttestationId::Enterprise` certificate.
    - `storage::set_min_pin_length_rp_ids` in
      `libraries/opensk/src/ctap/storage.rs` (lines 261–268 at `7b369f0`; moved
      to `ctap/config_command.rs` in `4437e45`) appends
      `default_min_pin_length_rp_ids()` before checking
      `min_pin_length_rp_ids.len() > max_rp_ids_length()`, counting
      pre-configured RP IDs against `maxRPIDsForSetMinPINLength` (even failing
      with `CTAP2_ERR_KEY_STORE_FULL` on `[]` when `max_rp_ids_length() == 0`
      and defaults are non-empty, `customization.rs` line 247); and
      `SetMinPinLengthParams::try_from` (`data_formats.rs`, lines 1056–1058)
      rejects empty or `> 253`-byte strings with `CTAP1_ERR_INVALID_PARAMETER`.

**Enterprise attestation `0xFF` design note**: `persist.rs` currently guards
enabling enterprise attestation as follows:

```rust
fn enable_enterprise_attestation(&mut self) -> CtapResult<()> {
    if self.get_attestation(AttestationId::Enterprise)?.is_none() {
        return Err(Ctap2StatusCode::CTAP2_ERR_VENDOR_INTERNAL_ERROR);
    }
    self.insert(keys::ENTERPRISE_ATTESTATION, &[])
}
```

In OpenSK, `GetInfo` advertises `"ep": false` solely from
`Customization::enterprise_attestation_mode().is_some()`, without checking
whether an `AttestationId::Enterprise` certificate is stored in `Persist` (and
`customization.rs` does not declare enterprise-certificate provisioning as an
invariant of `enterprise_attestation_mode`). Because CTAP 2.1 Section 6.11.1
mandates returning `CTAP2_OK` whenever `"ep"` is advertised and
`enableEnterpriseAttestation` is authorized, that unprovisioned-but-advertised
state is reachable in `CtapState<E>` (including in `TestEnv::default()`) and
returns `0xFF`.

Simply removing the `0xFF` check and falling back to batch or self attestation
in `MakeCredential` would allow an unprovisioned device with
`enterprise_attestation_mode = Some(...)` to return `CTAP2_OK`, advertise
`"ep": true`, and silently return non-enterprise attestations—which is worse
than failing closed. Two cleaner options:

1. **Provisioning invariant (recommended)**: keep the defensive `0xFF`
   fail-closed guards in `persist.rs` and `ctap/mod.rs`, and document on
   `Customization::enterprise_attestation_mode()` that returning `Some(...)`
   requires an `AttestationId::Enterprise` certificate to be provisioned
   (making `0xFF` unreachable on validly provisioned devices).
2. **Gate `"ep"` on provisioning**: only advertise `"ep"` in `GetInfo` and
   enable `enableEnterpriseAttestation` when both
   `enterprise_attestation_mode().is_some()` and
   `persist.get_attestation(AttestationId::Enterprise)?.is_some()`, so
   unprovisioned devices never advertise `"ep"` at all.

[ctap21]: https://fidoalliance.org/specs/fido-v2.1-ps-20210615/fido-client-to-authenticator-protocol-v2.1-ps-errata-20220621.html
