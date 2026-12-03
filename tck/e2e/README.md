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
| `tests/credentials_open_the_contract.yaml` | `credentials-open-the-contract` | journey, positive | provider |
| `tests/offer_for_another_company_is_hidden.yaml` | `offer-for-another-company-is-hidden` | negative | provider |
| `tests/offer_for_the_partner_is_visible.yaml` | `offer-for-the-partner-is-visible` | positive, contract | provider |
| `tests/missing_credential_blocks_the_contract.yaml` | `missing-credential-blocks-the-contract` | negative | provider |
| `tests/product_wallet_opens_partner_offer.yaml` | `product-wallet-opens-partner-offer` | journey, positive | consumer |

## Running the tests

- **Pull request:** [`.github/workflows/e2e-test.yml`](../../.github/workflows/e2e-test.yml)
  calls the reusable workflow `eclipse-tractusx/tutorial-resources/.github/workflows/e2e-test.yml`.
  That workflow runs `testlab validate` and `testlab compile`. It then runs the
  package in the developer toolbox, which provides two connectors, two
  IdentityHubs, BDRS and IssuerService. The workflow takes
  `other_company_bpnl` from [`ci/run-config.yaml`](ci/run-config.yaml). The
  toolbox fills in every other value.
- **Locally:** run `tx-toolbox testlab run tck/e2e/index.yaml`.
- **Workshop IDE:** open the project and enter the inputs when the run asks for
  them:
  - `product_internal_url`: the product address as your connector reaches it.
  - `engine_bpnl`: the partner's BPN.
  - `other_company_bpnl`: a made-up BPN.

  Do not commit workshop addresses, BPNs or credentials.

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
