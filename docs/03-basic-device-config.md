# 03 — Basic Device Configuration

**Status:** Not started.

## Objective

Apply consistent baseline settings before configuring switching, routing, or security policies.

## Baseline Checklist

- [ ] Set a unique hostname on each device.
- [ ] Disable DNS lookup for mistyped CLI commands where appropriate.
- [ ] Configure a domain name for SSH key generation.
- [ ] Configure local administrative authentication using non-default credentials.
- [ ] Enable SSH and disable Telnet for management where supported.
- [ ] Configure a management interface/address.
- [ ] Configure time synchronization after the NTP service is available.
- [ ] Save the configuration and export a sanitized copy.

## Configuration Record

For each device, record:
- Device name and image/version
- Interfaces used
- Management IP
- Baseline commands applied
- Verification commands and observed output
- Any image-specific limitations

## Example Baseline

```text
configure terminal
hostname <DEVICE-NAME>
no ip domain-lookup
end
write memory
```

This is a template only. Confirm command support on the selected appliance before applying it.

## Verification

Record the output or a concise result for:
- `show running-config`
- `show ip interface brief` (on supported Layer 3 devices)
- `show version`
- SSH login test from the approved management workstation
