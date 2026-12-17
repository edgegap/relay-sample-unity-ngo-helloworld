# unity-ngo-relay-sample

![Relay Transport for Netcode for GameObjects](docs/images/card.jpg)

Sample using Edgegap's relay transport with Netcode for GameObjects (NGO) on Unity.

## Tutorial
You can see the [full documentation here](https://docs.edgegap.com/docs/relay-transports-samples).

## Relay sessions with the API
The sample creates its relay sessions through the Edgegap API (see `Assets/RelayScript.cs`), so no dashboard step is needed. Set `EDGEGAP_API_TOKEN` to your API token (the value starts with `token `), then:

```bash
# Your public IP (the session only accepts the IPs of its players)
MYIP=$(curl -s https://api.edgegap.com/v1/ip -H "Authorization: $EDGEGAP_API_TOKEN" | python -c "import sys,json;print(json.load(sys.stdin)['public_ip'])")

# Create a relay session for two players
curl -s -X POST https://api.edgegap.com/v1/relays/sessions \
  -H "Authorization: $EDGEGAP_API_TOKEN" -H "Content-Type: application/json" \
  -d "{\"users\":[{\"ip\":\"$MYIP\"},{\"ip\":\"$MYIP\"}]}"

# Poll until ready: the response has the relay IP, the client and server ports, and the session_id
curl -s https://api.edgegap.com/v1/relays/sessions/<session_id> -H "Authorization: $EDGEGAP_API_TOKEN"

# Delete the session when the match ends
curl -s -X DELETE https://api.edgegap.com/v1/relays/sessions/<session_id> -H "Authorization: $EDGEGAP_API_TOKEN"
```

The dashboard shows the same sessions if you prefer to inspect them there.
