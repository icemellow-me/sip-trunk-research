# FreePBX + SIP Trunk Setup Guide

Step-by-step guide for configuring FreePBX with SIP trunk providers for custom Caller ID.

## Prerequisites

- FreePBX running in Docker (see [freepbx-docker](https://github.com/icemellow-me/freepbx-docker))
- SIP trunk provider account (see [README.md](README.md))
- Port forwarding: SIP (2000), RTP (2001-2100), Management (2101)

## 1. FreePBX Initial Setup

1. Access FreePBX web interface: `http://YOUR_SERVER:2101`
2. Create admin account on first login
3. Apply default configuration

## 2. Add SIP Trunk (Chan_SIP)

### Via FreePBX GUI:

1. **Connectivity → Trunks → Add Trunk → Add chan_sip Trunk**
2. **General**:
   - Trunk Name: `provider-name` (e.g., `telnyx`)
   - Outbound CallerID: `Your Custom CID` (e.g., `+1234567890`)
3. **sip.conf** (PEER Details):
   ```
   host=provider.sip.server
   username=your_sip_username
   secret=your_sip_password
   type=peer
   fromuser=your_sip_username
   fromdomain=provider.sip.server
   insecure=port,invite
   dtmfmode=rfc2833
   disallow=all
   allow=ulaw,alaw,g729
   ```
4. **User Details** (Incoming):
   ```
   type=user
   context=from-trunk
   ```

### Registration String:
```
your_sip_username:your_sip_password@provider.sip.server:5060
```

## 3. Provider-Specific Configs

### Telnyx

```
host=sip.telnyx.com
username=YOUR_TELNYX_USERNAME
secret=YOUR_TELNYX_PASSWORD
fromuser=YOUR_TELNYX_USERNAME
fromdomain=sip.telnyx.com
insecure=port,invite
```
Registration: `username:password@sip.telnyx.com`

### VoIP.ms

```
host=atlanta.voip.ms
username=YOUR_VOIPMS_USERNAME
secret=YOUR_VOIPMS_PASSWORD
fromuser=YOUR_VOIPMS_USERNAME
fromdomain=atlanta.voip.ms
insecure=port,invite
```
Registration: `username:password@atlanta.voip.ms`

### Zadarma

```
host=sip.zadarma.com
username=YOUR_ZADARMA_USERNAME
secret=YOUR_ZADARMA_PASSWORD
fromuser=YOUR_ZADARMA_USERNAME
fromdomain=sip.zadarma.com
insecure=port,invite
```
Registration: `username:password@sip.zadarma.com`

### Didlogic

```
host=sip.didlogic.com
username=YOUR_DIDLOGIC_USERNAME
secret=YOUR_DIDLOGIC_PASSWORD
fromuser=YOUR_DIDLOGIC_USERNAME
fromdomain=sip.didlogic.com
insecure=port,invite
```
Registration: `username:password@sip.didlogic.com`

### AAISP

```
host=voiceless.aa.net.uk
username=YOUR_AAISP_USERNAME
secret=YOUR_AAISP_PASSWORD
fromuser=YOUR_AAISP_USERNAME
fromdomain=voiceless.aa.net.uk
insecure=port,invite
```
Registration: `username:password@voiceless.aa.net.uk`

## 4. Set Custom Caller ID

### Global Default:
**Settings → Advanced Settings → Outbound CID** → Set your preferred CID

### Per-Trunk:
**Connectivity → Trunks → [Trunk] → Outbound CallerID** → Set your CID

### Per-Extension:
**Applications → Extensions → [Extension] → Outbound CID** → Override CID for this extension

## 5. Outbound Route

1. **Connectivity → Outbound Routes → Add Route**
2. Route Name: `provider-outbound`
3. Route CID: Your custom CID (e.g., `+1234567890`)
4. Trunk Sequence: Select your SIP trunk
5. Dial Patterns: `.` (match all, or restrict to specific patterns)

## 6. Inbound Route

1. **Connectivity → Inbound Routes → Add Route**
2. DID Number: Your trunk number
3. Destination: Extension, Ring Group, or IVR

## 7. Test Calls

```bash
# From Asterisk CLI
asterisk -rx "core show channels"
asterisk -rx "sip show peers"
asterisk -rx "sip show registry"

# Make a test call via CLI
asterisk -rx "channel originate SIP/provider-name/+1234567890 application Playback hello-world"
```

## Troubleshooting

### No Registration
- Check firewall: port 2000 (SIP) + 2001-2100 (RTP) must be open
- Verify registration string format
- Check SIP debug: `asterisk -rx "sip set debug on"`

### CID Not Showing
- Verify your provider allows custom CID (some require number verification)
- Check STIR/SHAKEN attestation for US numbers
- Try setting CID in trunk + route + extension

### One-Way Audio
- Ensure RTP ports (2001-2100) are open and forwarded
- Set `externip=YOUR_PUBLIC_IP` in sip.conf
- Set `localnet=172.17.0.0/16` for Docker networking
