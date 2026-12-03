# E2E test: Tractus-X IdentityHub (wallet and IssuerService)

This folder holds the E2E test project (TCK) that the
[E2E test spec `tractusx-identityhub`, spec 1.0](https://eclipse-tractusx.github.io/tutorial-resources/e2e-testing/specs/tractusx-identityhub/)
describes. The spec's status is Draft.

The tests check the wallet by what it makes possible. The connectors agree on a
contract only when the partner presents its credentials and the provider accepts
them. The tests do not call the wallet's own APIs. The developer toolbox issues
the credentials before the run.

| File | Test id | Kind | Product as |
|---|---|---|---|
| `tests/live_dataspace_is_ready.yaml` | `live-dataspace-is-ready` | pre-flight (extra) | both |
| `tests/credentials_open_the_contract.yaml` | `credentials-open-the-contract` | journey, positive | provider |
| `tests/offer_for_another_company_is_hidden.yaml` | `offer-for-another-company-is-hidden` | negative | provider |
| `tests/offer_for_the_partner_is_visible.yaml` | `offer-for-the-partner-is-visible` | positive, contract | provider |
| `tests/missing_credential_blocks_the_contract.yaml` | `missing-credential-blocks-the-contract` | negative | provider |
| `tests/product_wallet_opens_partner_offer.yaml` | `product-wallet-opens-partner-offer` | journey, positive | consumer |
| `tests/partner_exchanges_data_by_bpn.yaml` | `partner-exchanges-data-by-bpn` | journey, positive (extra) | provider |

### The full data exchange (extra test)

`partner-exchanges-data-by-bpn` is not one of the five tests the spec
requires. It runs the whole exchange, starting from nothing but the
provider's BPN:

1. **Discovery.** BDRS resolves `sut_bpnl` to the provider's DID and connector.
   The discovered id must match the provider's participant id.
2. **Catalog.** The partner reads the catalog by BPN. Exactly one dataset comes
   back, and it matches the `dcat_catalog` schema.
3. **Negotiation and transfer.** The partner negotiates at the discovered
   address and starts the transfer. A negotiation id, agreement id, transfer
   id, data plane URL and token all come back.
4. **Both sides agree.**
   - The provider holds the agreement for the asset: `GET /v3/contractagreements/{id}`.
   - The partner's transfer process is `STARTED`: `GET /v3/transferprocesses/{id}/state`.
5. **Data plane.**
   - A GET and a POST both come through with the token. The echo service shows
     the forwarded method, path and query.
   - A call without the token is refused with 401 or 403.

The asset sets `proxyPath`, `proxyQueryParams` and `proxyMethod`, so the
echo shows exactly which call came through.

## Running the tests

- **Pull request:** [`.github/workflows/e2e-test.yml`](../../.github/workflows/e2e-test.yml)
  calls the reusable workflow `eclipse-tractusx/tutorial-resources/.github/workflows/e2e-test.yml`.
  That workflow runs `testlab validate` and `testlab compile`. It then runs the
  package in the developer toolbox, which provides two connectors, two
  IdentityHubs, BDRS and IssuerService. The workflow takes
  `other_company_bpnl` from [`ci/run-config.yaml`](ci/run-config.yaml). The
  toolbox overrides `sut_bpnl`, `engine_bpnl` and `product_internal_url`.
  It does not override the connector variables (`*_management_url`,
  `*_dsp_url`, `*_participant_id`). Until `ci/run-config.yaml` sets them to
  the toolbox's addresses, the toolbox run points at the workshop
  connectors.
- **Locally:** run `tx-toolbox testlab run tck/e2e/index.yaml`.
- **Live dataspace (workshop):** `index.yaml` carries the values of the
  workshop dataspace (team 20 handout, boxes C and D) as variables. Every
  step reads them:

  | Variable | Value | Used by |
  |---|---|---|
  | `sut_management_url` | `https://edc-ai-test-dev-2.test.tractus-x.com/management` | management API calls on your side (tests 0, 5, 6) |
  | `sut_dsp_url` | `https://edc-ai-test-dev-2.test.tractus-x.com/api/v1/dsp/2025-1` | every catalog, discovery and negotiation step |
  | `sut_participant_id` | `did:web:identityhub.test.tractus-x.com:BPNL000000000MQ6` | `counter_party_id`; discovery checks |
  | `sut_bpnl` | `BPNL000000000MQ6` | discovery and catalog by BPN |
  | `product_internal_url` | `https://test-suite-engine-txcd.test.tractus-x.com/hello-service` | `base_url` of every asset; readiness check |
  | `engine_management_url` | `https://edc-ai-test-dev-1.test.tractus-x.com/management` | partner-side provisioning and state (tests 0, 5, 6) |
  | `engine_dsp_url` | `https://edc-ai-test-dev-1.test.tractus-x.com/api/v1/dsp/2025-1` | the product negotiating as consumer (test 5) |
  | `engine_participant_id` | `did:web:identityhub.test.tractus-x.com:BPNL000000000LQV` | test 5; discovery and agreement checks |
  | `engine_bpnl` | `BPNL000000000LQV` | `partner_only_policy`; discovery |
  | `other_company_bpnl` | `BPNL0000000000XX` (made up) | `other_company_policy` |

  The handout says these values stop working after the event and should not
  be committed. Do not push the TCK with them into a shared repository.

  The management API keys are not variables. The Test Suite holds them, and
  steps send them only through the `infrastructure.<side>.connector.api_key`
  handle. That handle works only for the origin of the bound management URL.
  To run from the command line:
  ```bash
  export TESTLAB_SUT_CONNECTOR_API_KEY=...
  export TESTLAB_ENGINE_CONNECTOR_API_KEY=...
  testlab run dist/e2e-test.tck --yes
  ```
  For another dataspace, override the variables with `--config <file>` or
  `--var KEY=VALUE`.

  The first test, `live-dataspace-is-ready`, checks the environment before any
  journey test runs:
  - BDRS resolves both BPNs to the DIDs above.
  - The partner's credentials open the provider's catalog.
  - Both management APIs accept the keys.
  - The product answers.

  If this test is red, the environment is broken, not the product.

## Where this project differs from the spec

- **`missing-credential-blocks-the-contract`**
  - The usage policy requires the framework agreement `Pcf:1.0`. The toolbox
    issues only `DataExchangeGovernance:1.0`.
  - The negotiation step is marked `expects: fail`.
- **`product-wallet-opens-partner-offer`:** `POST /v3/edrs` needs the exact
  offer, so the test does extra work around the steps the spec names:
  - It first asks the SUT for TestLab's catalog (`http/http_request`).
  - It takes the offer out with `util/json_path_extract`.
  - It takes the negotiation id and transfer id out the same way.
  - It looks the EDR up with `POST /v3/edrs/request` and then calls
    `GET /v3/edrs/{id}/dataaddress`.
  - It creates the engine's policies and contract definition with
    `http/http_request` on the engine's management API, and deletes them the
    same way. `create_mock_asset` is the only provider step that targets the
    engine connector.
  - "Exactly one call arrived" is checked by a single
    `mock/wait/dataplane/http_request` that matches on method and path.
- **`credentials-open-the-contract`:** the "echo body" check expects the
  traefik/whoami echo in the toolbox. If the product behind
  `product_internal_url` does not echo the request, change this check.

## Break it on purpose (spec section 5)

Make each change once, check that the test goes red for that reason, and then
undo the change.

1. In `index.yaml`, set the value of `other_company_policy` to
   `${{ env.engine_bpnl }}`.
   `offer-for-another-company-is-hidden` then fails, because the list of
   datasets is no longer empty.
2. In `credentials_open_the_contract.yaml`, change the expected `asset_id`.
   The asset id check then fails.

A red result can also be caused by the connector. If it is, say so in the pull
request.
