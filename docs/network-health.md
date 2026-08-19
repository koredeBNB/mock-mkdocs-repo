# Network Health

The mock BSC app exposes a network health API.

## `get_network_health`

Use `get_network_health` to read current network health information.

```python
from mock_bsc_app.network_health import get_network_health

health = get_network_health("bnb-smart-chain")
```

The function returns a dictionary with these fields:

- `network`: the network identifier passed by the caller.
- `status`: the overall health status of the network. The current demo value is `healthy`.
- `peer_count`: the number of peers currently connected to the node.
- `rpc_latency_ms`: the RPC latency in milliseconds.
- `latest_block`: the latest block number seen by the node.
- `finalized_block`: the latest finalized block number seen by the node.

Example response:

```json
{
  "network": "bnb-smart-chain",
  "status": "healthy",
  "peer_count": 64,
  "rpc_latency_ms": 42,
  "latest_block": 39126100,
  "finalized_block": 39126096
}
```

## Try it: interactive playground

Run the API and inspect the response without leaving the docs.

<iframe
  src="https://koredebnb.github.io/techops-docsite-interactive-playground/?network=bnb-smart-chain"
  width="100%"
  height="720"
  style="border: 1px solid #ddd; border-radius: 8px;"
  loading="lazy"
></iframe>

<p>
  <a href="https://koredebnb.github.io/techops-docsite-interactive-playground/" target="_blank">
    Open the playground in a new tab
  </a>
</p>

## Documentation Update Test

For the end-to-end demo, change the source API in `mock-bsc-app`, merge the change into `main`, and confirm the GitHub App opens a pull request against this documentation repo.
