# Gas Fees

The mock BSC app exposes a gas fee status API.

## `get_gas_fee_status`

Use `get_gas_fee_status` to read current gas fee information.

```python
from mock_bsc_app.gas_fees import get_gas_fee_status

status = get_gas_fee_status("bnb-smart-chain")
```

The function returns a dictionary with these fields:

- `network`: the network identifier passed by the caller.
- `base_fee_gwei`: the base fee in gwei.
- `priority_fee_gwei`: the priority fee in gwei.
- `estimated_total_fee_gwei`: the estimated total fee in gwei.
- `blob_base_fee_gwei`: the per-blob base fee in gwei.
- `max_fee_per_gas_gwei`: the maximum fee per gas in gwei.
- `congestion_level`: the current network congestion level.
- `sample_block`: a sample block number.

Example response:

```json
{
  "network": "bnb-smart-chain",
  "base_fee_gwei": 3.2,
  "priority_fee_gwei": 0.8,
  "estimated_total_fee_gwei": 4.0,
  "blob_base_fee_gwei": 0.25,
  "max_fee_per_gas_gwei": 8.0,
  "congestion_level": "low",
  "sample_block": 39124801
}
```

## `estimate_blob_fee`

Use `estimate_blob_fee` to estimate the total blob data-availability fee for a batch of blobs.

```python
from mock_bsc_app.gas_fees import estimate_blob_fee

estimate = estimate_blob_fee(4, "bnb-smart-chain")
```

The function returns a dictionary with these fields:

- `network`: the network identifier passed by the caller.
- `blob_count`: the number of blobs included in the estimate.
- `blob_base_fee_gwei`: the per-blob base fee in gwei.
- `estimated_blob_fee_gwei`: the estimated total blob fee in gwei.
- `sample_block`: a sample block number.

Example response:

```json
{
  "network": "bnb-smart-chain",
  "blob_count": 4,
  "blob_base_fee_gwei": 0.25,
  "estimated_blob_fee_gwei": 1.0,
  "sample_block": 39126000
}
```

Note: `blob_count` must be a positive integer; a `ValueError` is raised otherwise.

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
