# Block Sync

The mock BSC app exposes a block sync status API.

## `get_block_sync_status`

Use `get_block_sync_status` to read the current block synchronisation status.

```python
from mock_bsc_app.block_sync import get_block_sync_status

status = get_block_sync_status("bnb-smart-chain")
```

The function returns a dictionary with these fields:

- `network`: the network identifier passed by the caller.
- `latest_block`: the latest known block number.
- `sync_lag_blocks`: the number of blocks the node is behind the chain tip.
- `is_syncing`: whether the node is currently syncing.
- `sync_mode`: the sync mode in use. Full nodes download and verify the complete chain history; the current demo value is `full`.
- `checkpoint_verification`: whether checkpoints are verified before their state is trusted.

Example response:

```json
{
  "network": "bnb-smart-chain",
  "latest_block": 39124800,
  "sync_lag_blocks": 80,
  "is_syncing": false,
  "sync_mode": "full",
  "checkpoint_verification": true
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
