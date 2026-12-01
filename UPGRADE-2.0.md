# Upgrading from 1.x to 2.0

Version 2.x of this plugin is built on [`setono/payum-quickpay`](https://github.com/Setono/payum-quickpay) 2.x,
which replaces its hand-rolled API client with [`setono/quickpay-php-sdk`](https://github.com/Setono/quickpay-php-sdk)
(PSR-18/PSR-17). Read the gateway library's own
[`docs/UPGRADE-2.0.md`](https://github.com/Setono/payum-quickpay/blob/2.x/docs/UPGRADE-2.0.md) for the
gateway-level background; this document covers what a **Sylius shop upgrading this plugin** has to do.

Already on a 2.0 pre-release? Read the sections from your version on:
[Upgrading from an earlier 2.0 alpha](#upgrading-from-an-earlier-20-alpha) lists what changed from `v2.0.0-alpha.2` to
`v2.0.0-beta.1`, [Upgrading from v2.0.0-beta.1](#upgrading-from-v200-beta1) what changed in `v2.0.0-beta.2`, and
[Upgrading from v2.0.0-beta.2](#upgrading-from-v200-beta2) what changed in `v2.0.0-beta.3`.

## Requirements

- **Sylius 1.13 or later on Symfony 6.4.** 1.x also ran on Symfony 5.4; 2.x uses Sylius' state machine abstraction,
  which Sylius 1.13 introduced, and is tested on Sylius 1.14. PHP stays at 8.1 or higher.
- Your project needs PSR-17 factories discoverable by `php-http/discovery` (e.g. `composer require nyholm/psr7`). The
  plugin brings `symfony/http-client` as its PSR-18 client.
- Until the plugin's 2.x line and the gateway library have stable releases, allow the pre-release
  versions in your **root** `composer.json`:

  ```bash
  composer require setono/sylius-quickpay-plugin:^2.0@beta setono/payum-quickpay:^2.0@RC setono/quickpay-php-sdk:^1.4
  ```

## Gateway configuration stored in the database

Your `GatewayConfig` rows carry values written by the 1.x admin form. After upgrading:

- **`merchant` is gone — and was never used.** Quickpay API v10 authenticates with the API key alone,
  so the value was inert even on 1.x (where the form required it). Stale `merchant` keys in existing
  configs are harmless: nothing reads them, and re-saving the payment method keeps them as stored.
- **`apikey`/`privatekey` are now `api_key`/`private_key`.** The old spellings keep working as
  deprecated aliases in the gateway library, so stored configs survive the upgrade untouched — and the
  admin form migrates them: editing an existing Quickpay payment method shows the stored credentials,
  and saving writes the new keys. Re-save each Quickpay payment method once to migrate.
- **`agreement` is now `agreement_id` — and optional.** It maps to the payment window's agreement id.
  The old name keeps working as a deprecated alias in the gateway library, and the admin form migrates
  it on re-save like the credentials. Update it before 3.0: unlike the credentials it is optional, so
  after the alias removal a stale name fails *silently* — the payment link is created without an
  agreement id and Quickpay falls back to the account default.
- **New optional options**: `synchronized` (run capture/refund/cancel synchronously instead of relying
  on the Quickpay callback) and `branding_id` (payment window branding).
- **`auto_capture` is gone from the form and is no longer written; the capture mode is now a visible
  choice backed by `use_authorize`.** payum-quickpay 2.0 follows Payum's convention: executing `Capture`
  at checkout opens the payment window with auto capture on the link, executing `Authorize` opens an
  auth-only window that is settled later — so "capture immediately" is expressed by the flow Sylius
  runs, not by the (now deprecated) `auto_capture` gateway option. Sylius core picks the flow from
  `use_authorize`, which the form therefore exposes as **Capture mode**:

  | Capture mode | Stored | Checkout | Money |
  |---|---|---|---|
  | On completion (default) | `use_authorize: true` | `Authorize` | held; captured on the payment's `complete` transition |
  | Immediately | `use_authorize: false` | `Capture` | captured by Quickpay at authorization |

  Stored configurations migrate on the first re-save: `auto_capture: 1` becomes `use_authorize: false`,
  `auto_capture: 0` (the 1.x default) becomes `use_authorize: true`, and the `auto_capture` key is
  dropped. **Behaviour does not change** for an unsaved configuration either — the gateway library still
  honours a stored `auto_capture` on the authorize flow until 3.0 — so re-save at your convenience.

## Plugin configuration

- **Remove the `app/config.yaml` import.** The state machine callback is now registered automatically
  by the bundle extension; the file no longer exists, so a kept import breaks the container build:

  ```diff
  # config/packages/setono_sylius_quickpay.yaml
  -imports:
  -    - { resource: "@SetonoSyliusQuickpayPlugin/Resources/config/app/config.yaml" }
  ```

- **The `disable_*` flags became positively-named flags nested under `operations`:**

  ```diff
  setono_sylius_quickpay:
  -    disable_capture: true
  +    operations:
  +        capture: false
  ```

  All three (`capture`, `refund`, `cancel`) default to enabled; `config:dump-reference` documents them.

## Routing

The routes file was renamed — update your import:

```diff
# config/routes/setono_sylius_quickpay.yaml
setono_sylius_quickpay:
-    resource: "@SetonoSyliusQuickpayPlugin/Resources/config/routing.yaml"
+    resource: "@SetonoSyliusQuickpayPlugin/Resources/config/routes.yaml"
```

## Environment variables

- **`QUICKPAY_ORDER_PREFIX` is no longer required** for the container to compile. Notify callbacks
  resolve the order against the *Order prefix* configured on each Quickpay payment method, so the env
  var only remains relevant if your fixtures or gateway configuration reference it.
- **`QUICKPAY_MERCHANT_ID` is obsolete** (see the `merchant` removal above) and can be deleted.

## Klarna support was removed

Everything Klarna-specific is gone: the street eligibility checker and validator constraint, the DE/NL
street splitting, the country/currency matcher, and the Klarna fixtures.

- **Remove the validator mapping** your app registered for it (typically `config/validator/Address.xml`
  referencing `Setono\SyliusQuickpayPlugin\Validator\Constraints\AddressStreetEligibility`) — the class
  no longer exists and the container will fail to build with the mapping in place.
- Remove any `quickpay_klarna`-style payment methods or fixtures referencing `payment_methods: klarna`.

## Services

- **Service ids are now FQCNs** (e.g. `Setono\SyliusQuickpayPlugin\StateMachine\PaymentProcessor`
  instead of `setono_sylius_quickpay.state_machine.payment_processor`), with interface → class aliases
  for every interfaced service. Update any service references or decorations.
- **All classes are `final`.** Extension happens through the supported seams: decorate or replace the
  interfaced services (`PaymentProcessorInterface`, `QuickpayPaymentIdProviderInterface`, `OrderDescriberInterface`,
  `VatRateResolverInterface`, `LanguageGuesserInterface`), or extend the gateway configuration form
  with a regular `AbstractTypeExtension`.

## Removed and renamed classes

| 1.x | 2.x |
|---|---|
| `Action\StatusAction` | removed — the gateway library's balance-aware status action is used |
| `Action\NotifyAction` | removed — the gateway library validates the callback HMAC itself |
| `Exception\UnsupportedPaymentTransitionException` | removed — has not been thrown since 2018 |
| `Checker\*`, `Validator\AddressStreetEligibilityValidator`, `Validator\Constraints\AddressStreetEligibility`, `Klarna\*`, `Fixture\KlarnaTestShopUserFixture` | removed with Klarna support |
| `Form\Type\QuickPayGatewayConfigurationType` | `Form\Type\GatewayConfigurationType` |
| `Guesser\QuickpayLanguageGuesser(Interface)` | `Guesser\LanguageGuesser(Interface)` |
| `Action\ConvertPaymentAction`'s order mapping (`getRelatedOrderDetails()`, `convertAddress()`, `convertOrderItems()`) | `OrderDescription\OrderDescriber(Interface)` — the convert action only hands its order description to the gateway library's convert |

## The account-wide callback url is only needed for outside operations

Callbacks for everything the store itself does — the payment window's outcome and the capture/refund/cancel
operations the plugin issues — arrive on a per-payment url the gateway registers automatically. The account-wide
callback url in the Quickpay manager (*Settings* → *Integration*) only matters for operations made *outside* the
store (the Quickpay manager, other API clients); point it at `https://your-shop.example/payment/quickpay/notify`
if you make those and want the store to notice. The README's *Callbacks* section has the details.

## Behavioral changes

- **Payment details are scalar-only.** `quickpayPaymentId` is the source of truth and the payment is
  re-fetched from Quickpay when needed. The `quickpayPayment` object stored in old payment details is
  simply ignored — existing payments keep working.
- **A payment is Quickpay's only while its payment method has a Quickpay gateway**
  ([ADR 0006](docs/adr/0006-a-payment-is-linked-to-quickpay-only-through-its-details.md)). Sylius keeps a payment and
  its details when the customer switches it to another payment method, so a bank transfer chosen after the Quickpay
  window was opened still carries a `quickpayPaymentId`. 1.x took any payment carrying one for a Quickpay payment:
  marking such a bank transfer paid ran the Quickpay operation on the bank transfer's gateway. Now the plugin leaves its
  `complete`, `refund` and `cancel` alone, shows no Quickpay panel for it, and answers a callback about it with a 204
  and a warning.
- **The gateway library's convert creates the Quickpay payment; the plugin only describes the order to it.**
  Sylius' capture and authorize actions first convert the Sylius payment itself, and fall back to a synthetic
  Payum payment only when no action supports that. `Action\ConvertPaymentAction` now takes that first attempt:
  it reads the order from the Sylius payment, where 1.x went through the Payum token and storage (so a convert
  without a token works, without return urls), asks the order describer what Quickpay is told about the order
  (the invoice and shipping addresses, the basket with each item's VAT rate, shipping, and the plugin and its
  version as the shop system) and hands that to the gateway library's convert, which owns the order id, finding
  or creating the Quickpay payment, the currency check and the return urls. To change what Quickpay is told,
  decorate the new `OrderDescription\OrderDescriberInterface` (or `VatRateResolverInterface` for the VAT
  rates) instead of extending the convert action.
- **An order missing optional data reaches the payment window.** On 1.x, the checkout of an order without a
  customer, without a billing or shipping address, or with an address in a country Symfony Intl has no alpha-3
  code for (such as Kosovo, `XK`) failed in the convert action, an error page instead of the payment window.
  Quickpay takes every address field as optional, so the order describer leaves out what the order lacks: the
  email on the addresses, the invoice or shipping address, or that address' country. An order item without a
  variant, or an address without a street or country, still fails: Sylius always sets them, so such an order is
  broken rather than missing optional data.
- **The basket and shipping Quickpay is told add up to the order total.** 1.x sent one basket line per order item
  priced at its first unit's price after promotions, without the tax added on top, so in a channel adding the tax on
  top of its prices, or when an order promotion's cents split unevenly over an item's units, the basket and shipping
  added up to less or more than the payment's amount; Klarna rejects such a payment. Each line is now a unit price
  with its VAT, one line per distinct unit price of an item, and each adjustment outside the units and shipping (a
  plugin's payment fee or gift card, say) is a line of its own, named by its label, with the VAT rate from
  `VatRateResolverInterface::forAdjustment()`. A line's name no longer ends in a space when the variant has no name,
  and a line whose product and variant both have no name is named by its variant code.
- **A refund targets Quickpay's `balance`** (what is still captured) rather than the original amount,
  so a payment partially refunded directly in the Quickpay manager refunds only the remainder instead
  of failing. The balance is persisted into the payment details whenever a callback or the reconciliation
  command reconciles the payment, also when its state doesn't change. An explicit
  `refund_amount`/`capture_amount` in the details is passed through untouched.
- **A partially refunded payment stays `completed`** until the full amount is refunded, instead of
  flipping to `refunded` on the first partial refund.
- **Callbacks are HMAC-verified** (`QuickPay-Checksum-Sha256`) by the gateway library; unsigned or
  tampered callbacks are rejected with a 400 response before anything about the payment changes.
- **A payment is reconciled under a per-payment lock.** Callbacks, on either callback url, and the
  reconciliation command take the payment's lock and hold it until the state change is applied and
  saved. A callback arriving while it is held, such as a Quickpay retry racing the original delivery,
  runs nothing and is answered 409 Conflict, so Quickpay retries it and the retry reconciles from a fresh
  read, and the reconciliation command skips the payment and reports it, so a state change is never
  applied twice. Locking uses the Symfony Lock component (a new
  dependency, installed by composer) through a named `framework.lock` resource, `setono_sylius_quickpay`,
  defaulting to the per-server `flock` store — the README's *Callbacks* section shows how a multi-server
  shop redefines the resource with a shared store.
- **A failed cancel no longer blocks cancelling the order where Quickpay holds nothing** — e.g. when the customer
  never completed checkout, so there is nothing to cancel at Quickpay; the failure is logged instead, and so is
  Quickpay being unreachable. Where Quickpay holds the payment's captured money or a capture is in flight, cancelling
  still aborts, with no cancel sent to Quickpay (see the README's *Troubleshooting* for how to recover).
- **Both state machine adapters are supported.** The winzou before-callback (the Sylius 1.14 default
  adapter) is complemented by a Symfony workflow event subscriber, so capture/refund/cancel reach
  Quickpay also when the `sylius_payment` graph runs on the `symfony_workflow` adapter — where 1.x
  was silently inert.
- **New: a reconciliation command.** `setono:sylius-quickpay:reconcile-payments` is the backstop for
  callbacks that never arrive: each run asks Quickpay which payments changed since the previous run and
  reconciles those still pending in the store (*new*, *processing* or *authorized*, however old) with
  their Quickpay payments, making the state change the callback would have made. A payment that fails is
  retried by every later run; `--dry-run` reports what would change and changes nothing; one run
  reconciles at a time. Where each run starts from is kept in the cache pool
  `setono_sylius_quickpay.reconcile`, which a shop that deploys often points at a persistent adapter. See
  the README's *Reconciling missed callbacks* for options, the cache pool and a suggested cron cadence.
- **New: a doctor command.** `setono:sylius-quickpay:doctor` verifies every configured gateway —
  api key, agreement existence, the order id the order prefix gives the latest
  order, and the notify route — and with `--live` probes the payment link permission. See the README's *Checking
  your configuration* section.
- **New: Quickpay's fraud signals are surfaced.** The admin operation history shows a *Fraud suspected*
  badge, the reconciliation command gains a `--fraud-suspected` report mode, and an opt-in
  `fraud.block_capture` config flag skips the automatic capture on completion for fraud suspected
  payments, leaving them for manual review.
- **New: saving validates the gateway configuration, in the admin and through the Admin API.** Saving a Quickpay
  payment method refuses every gateway option the gateway rejects, an order prefix whose order id Quickpay refuses for
  your latest order number, an api key Quickpay rejects and an agreement id the account doesn't have, each on its field
  in the admin's language. A valid key whose API user lacks the `/ping` permission is verified through a `/payments`
  read instead, and an API user that may not read agreements or an unreachable Quickpay never blocks saving. Saving
  runs the doctor's checks, all but `--live`. A stored configuration the gateway rejects (written before the upgrade, by
  fixtures or straight to the database) makes that payment method's operations and callbacks fail until it is fixed:
  run the doctor after upgrading.
- **New: live operation history on the admin order view.** Each Quickpay payment shows its operations
  (type, amount, status, timestamp, and how its callback was answered), captured balance and test-mode flag, fetched
  from Quickpay after the page has rendered — no storage, no migrations.
- **New: a payment link panel on the admin order view.** A Quickpay payment awaiting payment shows a copy-able link to
  pay the order and a button that emails it to the customer (email code `setono_sylius_quickpay_payment_link`,
  template `@SetonoSyliusQuickpayPlugin/email/payment_link.html.twig`). See the README's *Payment link in the admin*.
- **New: payment method logos at checkout.** Each Quickpay payment method shows the logos of the payment methods its
  window offers, from its *Payment methods* field. Run `bin/console assets:install` to publish them, and see the
  README's *Payment method logos on the checkout* for the `checkout.payment_method_logos` and
  `checkout.creditcard_brands` config.
- **Every request to Quickpay gives up after 10 seconds and is never retried.** The gateway's requests and the
  plugin's own go through one scoped HTTP client, `setono_sylius_quickpay.http_client`, which you can tune in your
  framework configuration; see the README's *HTTP policy*.
- **Completing a payment captures only an authorization Quickpay holds.** 1.x sent a capture on every `complete`. Now
  the plugin first reads the Quickpay payment's status: a payment Quickpay already captured completes with nothing
  sent, and completing one Quickpay holds no authorization for (never paid, or declined) fails with
  `StateMachine\NoAuthorizationToCapture`, naming the payment, with nothing sent to Quickpay.
- **A Quickpay payment in the state `invalid` fails the Sylius payment**, which 1.x never did. A declined attempt still
  leaves the payment new, since Quickpay keeps the payment open for another try, and a customer who leaves the
  payment window after one now sees an error flash saying their payment was declined
  (`setono_sylius_quickpay.payment_declined` in the `flashes` domain).

## Upgrading from an earlier 2.0 alpha

Since `v2.0.0-alpha.2`, a Sylius payment is brought in line with its Quickpay payment in one place, the
`Reconciliation` module (terms in [GLOSSARY.md](GLOSSARY.md), the decision in
[ADR 0001](docs/adr/0001-sylius-applies-payment-transitions.md)). Sylius' payment-state extension is the only
thing that applies a payment transition; the plugin triggers it under the payment's lock and reports what
changed. Every callback and the reconciliation command go through the module.

Likewise, the plugin reads a stored Quickpay gateway configuration only through the gateway configuration module, by
payum-quickpay's rules ([ADR 0002](docs/adr/0002-payum-quickpay-owns-gateway-option-rules.md)). Every request to
Quickpay, the gateway's and the plugin's own, gets its client from the client provider, on one scoped HTTP client with
one HTTP policy, and the api key, agreement and payment link checks are gateway checks that return a verdict
([ADR 0003](docs/adr/0003-the-plugin-owns-the-quickpay-http-client.md)).

The reconciliation command no longer reconciles a budget of the oldest pending payments: each run reconciles the
pending payments Quickpay changed since the previous run, and retries the ones it couldn't reconcile
([ADR 0005](docs/adr/0005-the-reconcile-command-reads-quickpays-changes.md)). Its options changed (see *Behavioural
changes*); check your cron entries.

A Sylius payment's Quickpay payment id is read in one place, `Quickpay\QuickpayPaymentIdProviderInterface`, and a
payment is Quickpay's only while its payment method has a Quickpay gateway, whatever its details still hold
([ADR 0006](docs/adr/0006-a-payment-is-linked-to-quickpay-only-through-its-details.md)).

### Removed

| Class | Service | Replaced by |
|---|---|---|
| `Payum\Extension\NotifyIdempotencyExtension` | `Setono\SyliusQuickpayPlugin\Payum\Extension\NotifyIdempotencyExtension`, tagged `payum.extension` (alias `setono_sylius_quickpay.notify_idempotency`) | the payment's lock, taken by `PaymentReconcilerInterface::reconcileFromCallback()` |
| `Payum\Extension\AcknowledgeNotifyAction` | none | the callback endpoints answer a duplicate callback themselves |
| `Quickpay\ApiKeyResolver` | none | the gateway configuration module: `GatewayConfigurationProviderInterface::forPayment()` (or `all()`, `forGatewayName()`, `forPaymentMethod()`), then `options()->apiKey`, which reads the 1.x `apikey` name like the gateway does |
| `Validator\Constraints\QuickpayCredentials`, `Validator\Constraints\QuickpayCredentialsValidator` | `Setono\SyliusQuickpayPlugin\Validator\Constraints\QuickpayCredentialsValidator`, tagged `validator.constraint_validator` | `Validator\Constraints\UsableGatewayConfiguration`, which verifies the api key on save, also through the Admin API |
| `Quickpay\ApiKeyVerifierInterface`, `Quickpay\ApiKeyVerifier` | `Setono\SyliusQuickpayPlugin\Quickpay\ApiKeyVerifier`, aliased by `Setono\SyliusQuickpayPlugin\Quickpay\ApiKeyVerifierInterface` | the gateway checks: `Quickpay\GatewayCheck\GatewayChecksInterface::apiKey(GatewayConfiguration)`, which takes the gateway configuration instead of the api key and returns a `Verdict` instead of throwing Quickpay's errors |
| `Quickpay\ApiKeyVerification` | none | the `Verdict`: a key Quickpay accepts is `VerdictOutcome::Passed`, and one accepted only through the `/payments` read (`ViaPayments`) carries a note saying so |
| `Provider\PendingPaymentProviderInterface`, `Provider\PendingPaymentProvider` | `Setono\SyliusQuickpayPlugin\Provider\PendingPaymentProvider`, aliased by `Setono\SyliusQuickpayPlugin\Provider\PendingPaymentProviderInterface` | the pending payments module: `Reconciliation\PendingPaymentsInterface::start()`, which lists the payments Quickpay changed since the previous run instead of finding the oldest pending payments created within a period |
| `Provider\PaymentProviderInterface`, `Provider\PaymentProvider` | `Setono\SyliusQuickpayPlugin\Provider\PaymentProvider`, aliased by `Setono\SyliusQuickpayPlugin\Provider\PaymentProviderInterface` | the Quickpay payment id module: `Quickpay\QuickpayPaymentIdProviderInterface::tryIdOf()`, compared among an order's payments; it reads the id by payum-quickpay's rule (`"1e3"` no longer matches 1000) and never matches a payment whose method is no longer a Quickpay gateway's |
| `Quickpay\ClientFactoryInterface`, `Quickpay\ClientFactory` | `Setono\SyliusQuickpayPlugin\Quickpay\ClientFactory`, aliased by `Setono\SyliusQuickpayPlugin\Quickpay\ClientFactoryInterface` | the client provider: `Quickpay\QuickpayClientProviderInterface::forGatewayConfiguration(GatewayConfiguration)`, which takes the gateway configuration instead of the api key and builds the client on the plugin's HTTP policy, or `quickpayPaymentOf(PaymentInterface)` to read a Sylius payment's Quickpay payment |

The reconciliation command's private Quickpay status → transition mapping is gone as well: Sylius' own
mapping applies.

### Added

- **`Reconciliation\PaymentReconcilerInterface`**, service `Setono\SyliusQuickpayPlugin\Reconciliation\PaymentReconciler`
  (constructor `(Payum $payum, StateMachineInterface $stateMachine, LockFactory $lockFactory, ManagerRegistry $managerRegistry,
  GatewayConfigurationProviderInterface $gatewayConfigurationProvider, QuickpayPaymentIdProviderInterface $quickpayPaymentIdProvider)`,
  logger-aware), aliased by the interface. Each operation refuses a payment whose method has no Quickpay gateway
  configuration with Payum's `InvalidArgumentException`:
  - `checkStatus(PaymentInterface): StatusCheck`, the status check: the target state (the Sylius payment state
    Sylius maps the Quickpay payment's status to) and the transition Sylius would apply, changing nothing;
  - `reconcile(PaymentInterface): ReconcileResult`, reconcile on demand;
  - `reconcileFromCallback(PaymentInterface): ReconcileResult`, reconcile from the callback being handled.

  `ReconcileResult` carries the state before and after, the target state and a `ReconcileOutcome`
  (`Transitioned`, `Unchanged` or `Skipped`, the last when the payment's lock was held).
- **`Controller\PayumNotifyController`** decorates Payum's `Payum\Bundle\PayumBundle\Controller\NotifyController`
  (route `payum_notify_do`, the per-payment callback url Quickpay normally calls). A callback on a Quickpay
  gateway's token is handled by the plugin and never reaches Payum's controller; every other token, and Payum's
  token-less notify url, is passed on untouched. If your application decorates or replaces Payum's notify
  controller, Quickpay callbacks no longer reach it (nor a decorator of yours stacked inside the plugin's), and a
  replacement must still extend `NotifyController`, which the plugin's decorator receives as its inner service. It is
  logger-aware: a callback on a Quickpay token whose payment is no longer a Quickpay gateway's (switched to bank
  transfer, then paid in a still-open payment window) is answered 204 with a warning, and nothing is reconciled.
- **`payum/payum-bundle` (`^2.5 !=2.7.0`) and `doctrine/orm` (`^2.13`) are direct dependencies.** Sylius already
  requires them, so nothing new is installed. PayumBundle 2.7.0 is excluded: it shipped its routing as YAML only,
  without the XML files Sylius 1.14's shop routing imports (2.7.1 restored them).
- **The gateway configuration module, `GatewayConfiguration\GatewayConfigurationProviderInterface`**, service
  `Setono\SyliusQuickpayPlugin\GatewayConfiguration\GatewayConfigurationProvider` (constructor
  `(RepositoryInterface $gatewayConfigRepository)`, Sylius' gateway config repository), aliased by the interface. The
  plugin reads a stored Quickpay gateway configuration only through it, and payum-quickpay's `GatewayOptions` decides
  what each gateway option means (terms in [GLOSSARY.md](GLOSSARY.md), the decision in
  [ADR 0002](docs/adr/0002-payum-quickpay-owns-gateway-option-rules.md)):
  - `all()`, `forGatewayName(string)`, `forPaymentMethod(PaymentMethodInterface)` and `forPayment(PaymentInterface)`
    list and find Quickpay gateway configurations, a lookup answering null for a missing or non-Quickpay one;
  - each is a `GatewayConfiguration`: its `gatewayName`, `options()` (the library's typed, normalized
    `GatewayOptions`), `captureMode()` (a `CaptureMode`, `OnCompletion` or `Immediately`: the one checkout uses),
    `isCaptureModeSet()` and `usesDeprecatedOptions()`;
  - reading an unusable configuration (invalid by the library's rules, or encrypted) throws
    `UnusableGatewayConfiguration`, which carries the library's violations. Listing and finding never throw.
- **The `sylius_quickpay` validation group.** The extension prepends
  `sylius_payum.gateway_config.validation_groups.quickpay: [sylius, sylius_quickpay]`, so Sylius validates a Quickpay
  payment method's gateway config in `sylius_quickpay` as well, in the admin form and the Admin API alike. The group
  holds one constraint, `Validator\Constraints\UsableGatewayConfiguration`, declared on Sylius' `GatewayConfig` by the
  plugin's validation mapping (validator service `Setono\SyliusQuickpayPlugin\Validator\Constraints\UsableGatewayConfigurationValidator`,
  constructor `(GatewayChecksInterface $gatewayChecks, LatestOrderNumberProviderInterface $latestOrderNumberProvider)`,
  logger-aware). An application that sets
  `sylius_payum.gateway_config.validation_groups.quickpay` itself replaces the plugin's entry, so it must list
  `sylius_quickpay` too.
- **`OrderId\LatestOrderNumberProviderInterface`**, service `Setono\SyliusQuickpayPlugin\OrderId\LatestOrderNumberProvider`
  (constructor `(ManagerRegistry $managerRegistry, string $orderClass)`), aliased by the interface:
  `getLatestOrderNumber(): ?string`, the number of the newest order that has one, or null; `STAND_IN_ORDER_NUMBER`
  (`000000001`) stands in while there is none. Save validation and the doctor check the order id (see
  [GLOSSARY.md](GLOSSARY.md)) the order prefix gives that order with payum-quickpay's `OrderId::of()`.
  `GatewayConfiguration::orderPrefix(): ?string` gives the order prefix the gateway sends, even from a configuration
  payum-quickpay rejects for other options.
- **`Quickpay\QuickpayPaymentIdProviderInterface`**, service `Setono\SyliusQuickpayPlugin\Quickpay\QuickpayPaymentIdProvider`
  (constructor `(GatewayConfigurationProviderInterface $gatewayConfigurationProvider)`), aliased by the interface (terms
  in [GLOSSARY.md](GLOSSARY.md): Quickpay payment id; the decision in
  [ADR 0006](docs/adr/0006-a-payment-is-linked-to-quickpay-only-through-its-details.md)): `has(PaymentInterface): bool`,
  whether the payment's method has a Quickpay gateway configuration and its details a Quickpay payment id;
  `idOf(PaymentInterface): int`, the id by payum-quickpay's `Details::paymentId()`, throwing Payum's `LogicException`
  when there is none or it can't be read; `tryIdOf(PaymentInterface): ?int`, the same or null, never throwing. Every
  reader of `quickpayPaymentId` in the plugin goes through it.
- **The Twig function `setono_sylius_quickpay_has_quickpay_payment(payment)`** (`PaymentRuntime::hasQuickpayPayment()`),
  the module's `has()`: the admin order page renders the Quickpay operations panel only when it is true.
- **One HTTP policy for every request to Quickpay** ([ADR 0003](docs/adr/0003-the-plugin-owns-the-quickpay-http-client.md)).
  The extension prepends a scoped HTTP client onto `framework.http_client`, `setono_sylius_quickpay.http_client`:
  base URI `https://api.quickpay.net`, `timeout` 10, `max_duration` 10, no `retry_failed`. Override single options
  under the same name in your framework configuration (see the README's *HTTP policy*).
- **`Quickpay\QuickpayClientProviderInterface`**, service `Setono\SyliusQuickpayPlugin\Quickpay\QuickpayClientProvider`
  (constructor `(HttpClientInterface $httpClient, string $cacheDir, GatewayConfigurationProviderInterface
  $gatewayConfigurationProvider, QuickpayPaymentIdProviderInterface $quickpayPaymentIdProvider)`: the scoped client, the
  SDK's mapper cache directory, `%kernel.cache_dir%/setono_sylius_quickpay/quickpay_sdk`, the gateway configuration
  module and the Quickpay payment id module), aliased by the interface.
  `forGatewayConfiguration(GatewayConfiguration): ClientInterface` builds a new SDK client on the scoped client from
  the gateway configuration's api key and `synchronized`, with the SDK's mapper cache, and throws
  `UnusableGatewayConfiguration` for an unusable configuration. Every Quickpay gateway gets its client from it,
  through payum-quickpay's `quickpay.client` gateway option, and so do the gateway checks and the fraud report.
  `quickpayPaymentOf(PaymentInterface): ?Payment` reads the Quickpay payment (the SDK's `Payment`) of a Sylius payment
  with a client for its gateway configuration: null when the payment's method has no Quickpay gateway configuration
  or its details carry no Quickpay payment id (read through payum-quickpay's `Details`). It throws
  `UnusableGatewayConfiguration`, payum-quickpay's `LogicException` for an id it can't read, and the SDK's
  `QuickpayException`s. The fraud check and the operations panel read through it.
- **The gateway checks, `Quickpay\GatewayCheck\GatewayChecksInterface`**, service
  `Setono\SyliusQuickpayPlugin\Quickpay\GatewayCheck\GatewayChecks` (constructor
  `(QuickpayClientProviderInterface $clientProvider)`), aliased by the interface (terms in [GLOSSARY.md](GLOSSARY.md):
  Gateway check, Verdict). A gateway check tests against Quickpay what a usable gateway configuration's credentials
  allow and returns a `Verdict` instead of throwing Quickpay's errors: its `outcome`, a `VerdictOutcome` (`Passed`,
  `Failed`, or `Undetermined` when Quickpay's answer proves neither), its `reason` (why it failed or proves nothing,
  null on a pass) and its `note` (a caveat), both English. `apiKey(GatewayConfiguration): Verdict` checks the api key:
  `/ping` accepted passes; a `/ping` refused with 401/403 is decided by a one-item `/payments` read, which passes with
  a note when accepted and fails when refused with 401/403; any other error is undetermined, with Quickpay's error as
  the reason. Save validation and the doctor run it. `agreement(GatewayConfiguration): Verdict` checks that the
  agreement the gateway sends exists on the account: without an agreement id it passes without asking, with a note
  that Quickpay uses the default Payment Window agreement; a 404 fails; a 401/403 (the api user may lack the
  `/agreements` permission) and any other error are undetermined. Save validation and the doctor run it too.
  `paymentLinkPermission(GatewayConfiguration): Verdict`, the
  doctor's `--live` check, creates a money-less test payment and puts a link on it: either refused with 401/403 fails,
  any other error is undetermined, and the note names the test payment left on the account.
- **The order describer, `OrderDescription\OrderDescriberInterface`**, service
  `Setono\SyliusQuickpayPlugin\OrderDescription\OrderDescriber` (constructor `(VatRateResolverInterface $vatRateResolver)`),
  aliased by the interface. `describe(OrderInterface): OrderDescription` returns what Quickpay is told about a Sylius
  order when its Quickpay payment is created, as payum-quickpay's `Setono\Payum\Quickpay\Model\OrderDescription`: the
  invoice and shipping addresses, the basket, shipping and the plugin as the shop system. It holds the mapping the
  convert action had, except that it leaves out what an order lacks (see *Behavioural changes*). Decorate it to change
  what Quickpay is told; the VAT rate resolver stays decoratable.
- **The pending payments module, `Reconciliation\PendingPaymentsInterface`**, service
  `Setono\SyliusQuickpayPlugin\Reconciliation\PendingPayments` (constructor `(GatewayConfigurationProviderInterface
  $gatewayConfigurationProvider, QuickpayClientProviderInterface $clientProvider, CacheItemPoolInterface $cache,
  LockFactory $lockFactory, ManagerRegistry $managerRegistry, string $paymentClass, QuickpayPaymentIdProviderInterface
  $quickpayPaymentIdProvider, int $pageSize = 100)`: the cache
  pool `setono_sylius_quickpay.reconcile`, the plugin's lock factory `lock.setono_sylius_quickpay.factory` and Sylius'
  payment class; logger-aware via `setLogger()`), aliased by the interface (terms in
  [GLOSSARY.md](GLOSSARY.md): Pending payment; the decision in
  [ADR 0005](docs/adr/0005-the-reconcile-command-reads-quickpays-changes.md)). It replaces the pending payment provider.
  `start(\DateTimeImmutable $lookbackFrom, bool $full, bool $dryRun): PendingPaymentsRun` takes the run lock unless
  it is a dry run (`Reconciliation\AnotherRunIsReconciling` when another run holds it), then lists, once per Quickpay
  account (a distinct api key), the payments Quickpay changed since the account's watermark, or since `$lookbackFrom`
  when it has none, it is older, or `$full` is set. The `PendingPaymentsRun` yields the pending payments among them and
  the ones to retry, stuck ones first, and says what it listed per account (`windows()`, each an `AccountWindow` with
  the `WindowReason` it lists since then) and which gateways it couldn't list (`failedGateways()`, each a
  `ListingFailure`). `retryLater()` puts a payment that errored or was skipped on the retry list, `failingSince()` says
  since when a payment to retry has been failing, `finish()` stores the watermarks and the retry list, unless the run
  is a dry run, returns false when the cache refused to save them, and releases the run lock, and `release()` ends a
  run without storing anything, releasing the run lock.
- **The cache pool `setono_sylius_quickpay.reconcile`.** The extension prepends it onto `framework.cache.pools` with
  adapter `cache.app`. It keeps each Quickpay account's watermark, under a hash of the api key, and the retry list,
  together in one item. A run whose item the cache refuses to save warns and exits non-zero.
  Override its adapter under the same name in your framework configuration: on a filesystem `cache.app`, which a deploy
  empties, the first run after a deploy looks back the whole `--since` period (see the README's *Reconciling missed
  callbacks*).
- **`psr/cache` (`^2.0 || ^3.0`) is a direct dependency.** Symfony's cache component already requires it, so nothing
  new is installed.
- **`sylius/order` (`^1.0`) is a direct dependency.** `sylius/core` already requires it, so nothing new is installed.

### Changed constructors

| Class | `v2.0.0-alpha.2` | Now |
|---|---|---|
| `Controller\NotifyAction` | `(Payum $payum, OrderRepositoryInterface $orderRepository, PaymentProviderInterface $paymentProvider, RepositoryInterface $gatewayConfigRepository)` | `(PaymentReconcilerInterface $reconciler, OrderRepositoryInterface $orderRepository, QuickpayPaymentIdProviderInterface $quickpayPaymentIdProvider, GatewayConfigurationProviderInterface $gatewayConfigurationProvider)`, and logger-aware |
| `PaymentLink\PaymentLinkProvider` | `(UrlGeneratorInterface $urlGenerator, UrlHelper $urlHelper, bool $unsecuredUrls = false)` | `(GatewayConfigurationProviderInterface $gatewayConfigurationProvider, UrlGeneratorInterface $urlGenerator, UrlHelper $urlHelper, bool $unsecuredUrls = false)` |
| `Command\ReconcilePaymentsCommand` | `(PendingPaymentProviderInterface $pendingPaymentProvider, Payum $payum, StateMachineInterface $stateMachine, ClientFactoryInterface $clientFactory, RepositoryInterface $gatewayConfigRepository, ManagerRegistry $managerRegistry)` | `(PendingPaymentsInterface $pendingPayments, PaymentReconcilerInterface $reconciler, QuickpayClientProviderInterface $clientProvider, GatewayConfigurationProviderInterface $gatewayConfigurationProvider)` |
| `Checkout\PaymentMethodLogoProvider` | `(array $images = [], array $creditcardBrands = ['visa', 'mastercard'])` | `(GatewayConfigurationProviderInterface $gatewayConfigurationProvider, array $images = [], array $creditcardBrands = ['visa', 'mastercard'])`, and logger-aware |
| `Fraud\FraudChecker` | `(ClientFactoryInterface $clientFactory)` | `(QuickpayClientProviderInterface $quickpayClientProvider, QuickpayPaymentIdProviderInterface $quickpayPaymentIdProvider)` |
| `Controller\Admin\PaymentOperationsAction` | `(PaymentRepositoryInterface $paymentRepository, ClientFactoryInterface $clientFactory, Environment $twig)` | `(PaymentRepositoryInterface $paymentRepository, QuickpayClientProviderInterface $quickpayClientProvider, Environment $twig, GatewayConfigurationProviderInterface $gatewayConfigurationProvider)`, and logger-aware |
| `Command\DoctorCommand` | `(ClientFactoryInterface $clientFactory, ApiKeyVerifierInterface $apiKeyVerifier, RepositoryInterface $gatewayConfigRepository, RouterInterface $router)` | `(GatewayChecksInterface $gatewayChecks, GatewayConfigurationProviderInterface $gatewayConfigurationProvider, RouterInterface $router, LatestOrderNumberProviderInterface $latestOrderNumberProvider)` |
| `StateMachine\PaymentProcessor` | `(Payum $payum, FraudCheckerInterface $fraudChecker, bool $captureEnabled, bool $refundEnabled, bool $cancelEnabled, bool $blockCaptureOnSuspectedFraud)` | `(Payum $payum, PaymentReconcilerInterface $reconciler, FraudCheckerInterface $fraudChecker, GatewayConfigurationProviderInterface $gatewayConfigurationProvider, QuickpayPaymentIdProviderInterface $quickpayPaymentIdProvider, bool $captureEnabled, bool $refundEnabled, bool $cancelEnabled, bool $blockCaptureOnSuspectedFraud)` |
| `Twig\PaymentRuntime` | `(PaymentMethodLogoProviderInterface $paymentMethodLogoProvider, PaymentLinkProviderInterface $paymentLinkProvider)` | `(PaymentMethodLogoProviderInterface $paymentMethodLogoProvider, PaymentLinkProviderInterface $paymentLinkProvider, QuickpayPaymentIdProviderInterface $quickpayPaymentIdProvider)` |
| `FactoryBuilder\QuickpayGatewayFactoryBuilder` | `(string $gatewayFactoryClass, LanguageGuesserInterface $languageGuesser)` | `(string $gatewayFactoryClass, LanguageGuesserInterface $languageGuesser, QuickpayClientProviderInterface $clientProvider)` |
| `Action\ConvertPaymentAction` | `(Payum $payum, VatRateResolverInterface $vatRateResolver)` | `(OrderDescriberInterface $orderDescriber, PaymentDescriptionProviderInterface $paymentDescriptionProvider)`, Sylius' payment description provider |

The service definitions changed accordingly; only a redefinition or decoration of these services needs updating.

### Behavioural changes

- **The plugin requires `setono/payum-quickpay` `^2.0.0-rc.4`**, the release whose public `GatewayOptions` the plugin
  reads gateway configurations with, whose convert takes an order description, and whose `OrderId` builds the order id
  and reads the order number back. A root `composer.json` allowing
  `^2.0@RC` picks it up with `composer update`.
- **The plugin requires `setono/quickpay-php-sdk` `^1.4`**, the release that types how Quickpay's callback about an
  operation was answered, which the admin operations panel shows. Clear the cache after `composer update`: the SDK's
  mapper cache in the kernel cache directory describes 1.3's classes until then, and the panel would show every
  callback as not sent.
- **payum-quickpay's convert creates the Quickpay payment, and the plugin only describes the order to it.**
  `Action\ConvertPaymentAction` now supports `Convert` to `array` of a Sylius payment, the convert Sylius' capture and
  authorize actions try first, instead of a Payum payment, so Sylius' fallback to a synthetic Payum payment no longer
  runs for a Quickpay gateway. It builds payum-quickpay's `Setono\Payum\Quickpay\Model\DescribedPayment` as that fallback
  builds its Payum payment, gives it the order describer's description of the payment's order and runs payum-quickpay's
  convert on it. The plugin's copy of that convert is gone: the order id, picking up a never-paid Quickpay payment under
  the same order id, the currency check and the continue and cancel urls are payum-quickpay's, and so are the
  exceptions, which name the Payum payment where the plugin's named the order (an order without a number or currency
  is one of payum-quickpay's `LogicException`s now, where it failed an assertion). The order is read from the Sylius
  payment instead of through the Payum token and storage, so a `Convert` of a Sylius payment without a token works,
  without return urls. A `Convert` of a Payum payment on a Quickpay gateway goes to payum-quickpay's convert and sends
  no order description. Quickpay is told the same about the order as before, but for what an order lacks and the
  basket (next items).
  The describer gets the VAT rate resolver through `VatRateResolverInterface`, so a decorator of that alias applies now
  too; before, the convert action only got a decorator of the `VatRateResolver` service.
- **An order missing optional data still reaches the payment window.** Before, the checkout of an order without a
  customer, without a billing or shipping address, or with an address in a country Symfony Intl has no alpha-3 code for
  (such as Kosovo, `XK`) failed in the convert action, an error page instead of the payment window. Quickpay takes
  every address field as optional, so the order describer now leaves out what the order lacks: the email on the
  addresses, the invoice or shipping address, or that address' country. An order item without a variant, or an address
  without a street or country, still fails: Sylius always sets them, so such an order is broken rather than missing
  optional data.
- **The basket and shipping Quickpay is told add up to the order total.** Before, the basket had one line per order
  item priced at its first unit's price after promotions, without the tax added on top, so in a channel adding the tax
  on top of its prices, or when an order promotion's cents split unevenly over an item's units, the basket and shipping
  added up to less or more than the payment's amount; Klarna rejects such a payment. Each line is now a unit price with
  its VAT (`OrderItemUnit::getTotal()`), one line per distinct unit price of an item, and each non-neutral adjustment
  on an order item, or on the order outside shipping (a plugin's payment fee or gift card, say), is a line of its own:
  quantity 1, its amount, its type as the item number and its label (else its type) as the name. A line's name no
  longer ends in a space when the variant has no name, and a line whose product and variant both have no name is named
  by its variant code.
- **`VatRateResolverInterface` has a third method, `forAdjustment(AdjustmentInterface $adjustment): float`** (Sylius'
  `Sylius\Component\Order\Model\AdjustmentInterface`), the VAT rate of an adjustment's basket line. Add it to your
  own implementation; a decorator can delegate it to the inner resolver. The plugin's resolver returns the rate stored
  in the adjustment's details (`taxRateAmount`), else 0.
- **Every request to Quickpay gives up after 10 seconds**, the gateway's and the plugin's own alike, and none is
  retried. Before, the gateway built its own HTTP client through PSR-18 discovery: a request could wait 60 seconds
  (PHP's `default_socket_timeout`) for each idle stretch, with no limit in total, so a slow Quickpay could hang the
  admin's complete, refund or cancel, checkout or a callback for minutes. The plugin's own calls (the fraud check, the
  operation history, the fraud report, the doctor, the api key check on save) gave up after 5 seconds and now wait up
  to 10. Neither used your `framework.http_client` configuration; both do now, and the requests show in the profiler.
  App-wide retries (`default_options.retry_failed`) don't reach the plugin's client unless you configure that client
  in the same file, and then they apply to it, by Symfony's defaults to POST requests too: read the README's *HTTP
  policy* first.
  The SDK now also maps Quickpay's responses with its mapper cache, in the kernel cache directory.
- **Building the gateway of an unusable gateway configuration throws the plugin's `UnusableGatewayConfiguration`**
  (a `RuntimeException`) instead of payum-quickpay's `InvalidGatewayOptions` (a Payum `LogicException`), since the
  gateway reads its configuration through the client provider first. Both carry the same violations. Code catching
  Payum's `ExceptionInterface` around building or running a Quickpay gateway no longer catches it. The callers that
  build gateways behave as before: a callback for such a payment is answered 500 and the reconciliation command counts
  the payment as errored.
- **A gateway configuration the gateway would reject is refused on save, also through the Admin API.** Saving a
  Quickpay payment method validates its gateway configuration by payum-quickpay's rules, the ones the gateway is built
  from, and reports every invalid option at once, each on its field (an option the form has no field for, such as
  `language`, on the gateway configuration as a whole). Once the configuration is valid, the api key is verified with
  Quickpay as before. Before, the form only required the api and private keys and verified the api key, and the Admin
  API checked nothing, so a branding name where the branding id belongs, or agreement id 0, was saved and every
  operation on that gateway then threw. The form's fields lost their `NotBlank` constraints and the api key its
  credentials constraint, and the order prefix its length constraint (see the order id below). Each message says, in
  the admin's language, what the option accepts; payum-quickpay's own reason is logged at info level. Fixtures, the console and direct database
  writes are still not validated.
- **Saving logs why an api key check is undetermined.** When Quickpay neither accepts nor refuses the api key (it
  doesn't answer, or answers `/ping` or the `/payments` read with an error other than 401/403), the payment method is
  still saved, and the reason, Quickpay's error, is logged at info level. Before, it was dropped silently. The doctor
  prints the same case as a warning, `Could not check the api key: <Quickpay's error>`.
- **Saving refuses an agreement id the Quickpay account doesn't have.** Once Quickpay accepts the api key, saving a
  Quickpay payment method with an agreement id reads that agreement from Quickpay, and a 404 refuses the save with an
  error on the agreement field in the admin's language. Before, only the doctor found it: Quickpay accepts a payment link
  with an agreement id it doesn't know, so the mistake only showed when a customer's payment window failed to open. The
  check needs the api user's permission to read agreements. When the api user may not read agreements (401/403) or Quickpay
  answers with another error, the payment method is saved and the reason is logged at info level. Without an agreement
  id, Quickpay isn't asked. Fixtures, the console and direct database writes are still not validated.
- **`doctor --live` prints the payment link permission check as one line.** It passes (✔), fails (✖) or, when
  Quickpay's answer proves neither, warns `Could not check the payment link permission: <Quickpay's error>`, where it
  printed `Could not create a test payment: …` or `Could not create a payment link: …`. The test payment left on the
  account is named on that line, in parentheses, instead of in a warning of its own. When Quickpay didn't accept the
  api key, `--live` now prints `Skipped checking the payment link permission — no usable api key`; before, it printed
  nothing.
- **The doctor's agreement warnings say "check"**, as its other gateway checks do: `Skipped checking agreement N — no
  usable api key` and `Could not check agreement N: <Quickpay's error>`, where they said `verify`. An api user that may
  not read agreements now gets `Could not check agreement N: the api user may lack the /agreements permission`, where
  it got `Could not verify agreement N — the api user may not have the /agreements permission`. Without an agreement
  id the doctor prints ✔ `No agreement id configured — Quickpay uses the account's default Payment Window agreement`
  as before, whatever the api key's verdict.
- **The shared callback endpoint answers 500 while a stored Quickpay gateway configuration is unusable**, invalid by
  payum-quickpay's rules (written by fixtures, the Admin API or the database directly) or encrypted, so Quickpay
  retries the callback once it is fixed. Every callback on `/payment/quickpay/notify` fails meanwhile, because its
  order might be that gateway's. Before, a gateway configuration whose order prefix wasn't a string was skipped, and a
  callback for that gateway's payments found no order and was dropped with a 204. An order prefix stored as a number
  is now stripped like the gateway reads it, as a string. A callback on a payment's own callback url is unaffected by
  another gateway's configuration.
- **The order id is checked before checkout, by payum-quickpay's rule and the store's own order numbers.** The order id
  (see [GLOSSARY.md](GLOSSARY.md)) is the order prefix followed by the order number, and Quickpay accepts 4–20
  letters, digits, spaces, `.`, `_` and `-`. Before, the admin form held the order prefix to 11 characters (20 minus
  Sylius' default 9-digit order numbers) and the doctor failed a longer one, while a character Quickpay refuses passed
  both and failed every checkout. Now:
  - payum-quickpay rejects an order prefix with a character Quickpay refuses, or longer than 19 characters, as it
    rejects any invalid gateway option: saving shows the plugin's message for it, and **a stored configuration with
    such a prefix is unusable**, so that gateway's captures, refunds, cancels and callbacks fail until it is fixed (no
    payment can have been created under such a prefix). Run the doctor after upgrading;
  - saving and the doctor check the order id the order prefix gives the latest order (`000000001` while there is
    none) with payum-quickpay's `OrderId::of()`: a refusal is a violation on the order prefix field, in the admin's
    language, and a failed doctor check. A store numbering its orders its own way is held to its own numbers, so a
    prefix longer than 11 can pass and an order number format with a character Quickpay refuses fails;
  - the form's `Length(max: 11)` constraint on the order prefix is gone, and its help text states the rule.
- **The doctor no longer warns that two gateways share an order prefix.** Within one store, a shared order prefix
  gives two gateways the same order id only for the same order, which payum-quickpay picks up as a retry, and gateways
  on different Quickpay accounts never collide. The collision that hurts, another store or environment on the same
  account, isn't visible to the doctor; give each its own order prefix.
- **The shared callback endpoint tries every candidate order.** It reads the order number under each Quickpay gateway's
  order prefix (`OrderId::numberIn()`) and takes the first candidate whose order holds the callback's Quickpay payment.
  Before, it took the first order found, and answered 400 when that order didn't hold the payment, though a later
  candidate might have, so Quickpay retried in vain. A callback no payment matches, such as one for a payment made
  under an order prefix since changed, is answered 204 as before, and now also logged as a warning naming the order id
  and the Quickpay payment id; before, a callback with an order lacking the payment was a 400.
- **The admin form shows what checkout uses, so re-saving an unchanged Quickpay payment method never changes how a
  working gateway behaves.** The form reads the stored gateway configuration by payum-quickpay's rules and shows the
  capture mode checkout uses; it has no rules of its own any more. Before, re-saving could change the gateway: a
  stored `auto_capture: 'yes'` flipped to capture on completion, `use_authorize: 'false'` was shown as "immediately"
  although checkout reads it as true and authorizes, and an agreement id stored as `'1e3'` was saved as 1000. **A
  configuration without `use_authorize`** (written by fixtures or the Admin API) is now shown with capture mode
  "immediately", because checkout captures immediately; before, it was shown as "on completion", and re-saving it
  switched the capture mode. A `payment_methods` stored as a list is shown as comma-separated text, and a 1.x option
  name next to a current name stored as null is shown, as the gateway now reads it too. A configuration the gateway
  rejects still opens under the current names, and fixing one option keeps the others: every option the gateway
  accepts is shown as it reads it, the capture mode included, and each rejected one as stored where its field holds
  it, empty where it can't. Saving writes the current names and folds `auto_capture` into the capture mode, as
  before.
- **Checkout shows the payment method logos for `payment_methods` stored as a list**, a shape the gateway accepts
  (fixtures and the Admin API can write one). Before, only text got logos. A Quickpay payment method whose gateway
  configuration is unusable shows no logos and a warning is logged; the checkout page keeps working.
- **The fraud check before an automatic capture logs a warning when the payment's gateway configuration is
  unusable**, and still fails open, so the capture goes ahead. Before, a configuration without an api key was
  silently treated as no fraud suspected.
- **The admin operation history panel shows its inline error (502) when the payment's gateway configuration is
  unusable**, like any other failure to reach Quickpay. Before, a configuration without an api key answered 404. A
  payment whose method isn't a Quickpay one still answers 404.
- **The admin operation history panel logs why it failed.** Each inline error (502) logs a warning with the Sylius
  payment id, the gateway name and the error (under `exception`). Before, the cause was dropped. A payment whose
  details carry a Quickpay payment id payum-quickpay can't read now answers with the inline error too, instead of 404.
- **The admin operation history panel shows each operation's callback outcome**: a *Callback* column with how
  Quickpay's callback about the operation was answered (not sent; the status code, green when Quickpay counted it a
  success, red when not; or no answer), when, and the url it went to as a tooltip, plus a hint explaining the codes the
  plugin answers with. Four new `setono_sylius_quickpay.ui.callback*` translation keys ship in all 16 locales. An app
  overriding `admin/order/show/payment/_operations.html.twig` keeps its own template, without the column.
- **`reconcile-payments --fraud-suspected` reports a gateway whose configuration is unusable** with a warning naming
  the gateway, goes on with the other gateways and exits non-zero. Before, a gateway without an api key was skipped
  silently, and an encrypted configuration crashed the report.
- **`reconcile-payments --fraud-suspected` says when `--limit` stopped it.** `--limit`, when given, is still the number
  of payments reported across all gateways. Once the report holds that many, it prints `The report stopped at the
  limit of N payment(s) and didn't query the gateway(s) "…", "…". Raise --limit to see more.`, or
  `… and may be incomplete. …` when every gateway was queried. Before, the gateways after the limit were skipped
  silently. Reaching the limit doesn't fail the run.
- **The doctor checks what the gateway checks.** It reads each Quickpay gateway configuration by payum-quickpay's
  rules, the ones the gateway is built from, and reports every gateway option the gateway rejects as a failed check,
  the branding id, `synchronized`, `auto_capture` and the payment methods included. An encrypted configuration is one
  failed check saying encryption isn't supported. For such a gateway the checks against Quickpay are skipped, while
  the order id the order prefix of one that can be read gives the latest order is still checked. The
  agreement it looks up is the one the gateway sends. Before, it applied rules of its own: an agreement id of `'1e3'`,
  `0` or `12.0` passed (looked up as 1000, 0 and 12), a blank one failed as "not a number", an encrypted
  configuration crashed it, and it printed "All checks passed" for configurations the gateway rejects. It now also
  warns, without failing, when a deprecated gateway option is stored (a 1.x option name, or `auto_capture` switched
  on: re-save the payment method) and when no capture mode (`use_authorize`) is stored, so checkout captures
  immediately. The messages "No api key is configured", "No private key is configured ..." and "The configured
  agreement id is not a number ..." are gone; payum-quickpay's own message for the option replaces each.
- **`reconcile-payments --dry-run` writes nothing.** It runs a status check per payment: no state change, no
  state-machine callbacks (the order isn't marked paid, inventory isn't sold) and nothing persisted, not even
  refreshed payment details. Before, Sylius applied the transitions during the dry run and they were saved. Each
  payment prints its state, the transition that would be applied (or `no transition`) and the state its Quickpay
  payment's status maps to: `Payment N: "<state>", would apply "<transition>" (Quickpay → "<target state>")`. It
  doesn't record the run either, so the next run lists the same changes.
- **A real reconcile run follows Sylius' mapping and reports truthfully.** Sylius' payment-state extension applies
  the transition, so reconciling makes exactly the change a callback would have made: a pending Quickpay payment
  now moves a `new` payment to `processing`. Each payment is saved as soon as it is reconciled. A changed payment
  prints `Payment N: "<before>" -> "<after>" (Quickpay → "<target state>")`, a payment whose lock is held is skipped
  and reported, and the summary reads `N checked, N transitioned, N unchanged, N skipped, N errored`, where
  unchanged means no state change (the payment details refreshed from Quickpay, such as the balance, are still
  saved). Before, a payment Sylius had just moved was counted as unchanged. The run continues after any error,
  including a failing state-machine callback, and exits non-zero when a payment errored.
- **A reconcile that fails saves nothing.** A callback or the reconciliation command reconciles a payment in a
  database transaction that is rolled back on any error. Before, a state-machine callback throwing halfway through
  the transition (Sylius failing to sell the order's inventory, say) left the payment and its order transitioned in
  the database while the callback was answered with an error or the command reported the payment as errored, and
  every retry then saw the payment as reconciled. The reconciliation command goes on with its next payment after
  such an error, with Doctrine's entity manager cleared. When the database fails to save a payment, Doctrine closes
  the entity manager, and the rest of that run is reported as errored; the next run reconciles those payments.
- **`reconcile-payments` reconciles the pending payments Quickpay changed since the previous run.** Each run lists, once
  per Quickpay account (a distinct api key), the payments Quickpay changed since that account's previous run (less 5
  minutes, for clocks out of step) and reconciles those still pending in the store, however old: new and processing
  ones first, then authorized ones, each oldest first. A payment Quickpay hasn't changed gets no request. Before, a
  run reconciled the oldest `--limit` (100) pending payments created within `--since` (7 days): authorized payments
  waiting for shipment could fill that budget, so stuck ones were never reached, payments without a Quickpay payment
  id used it up before they were dropped, and an older payment was never reconciled. Each run first prints, per
  account, `Gateway(s) "<name>": the payments Quickpay changed since <time> (since the last run)`, or
  `(no earlier run: the last 7 days)`, or `(the last run was more than 7 days ago: the last 7 days)`, or
  `(--full: the last 7 days)`. An account whose changes can't be listed is
  reported as `Gateway(s) "<name>": could not list the payments Quickpay changed: <error>` and fails the run; the next
  run lists its changes again.
- **A payment that errored or was skipped is retried by every later run** until it reconciles or is no longer pending,
  whether or not Quickpay changes it again. A run says how many payments it has to retry (`N payment(s) to retry`),
  and one that fails again says since when: `Payment N: <error> (failing since <time>)`. Before, a later run only
  found it again while it was among the oldest `--limit` pending payments created within `--since`.
- **`--since` is the fallback lookback, `--full` is new, and `--limit` is for the fraud report only.** `--since` (still
  `7 days` by default) is how far back a run looks when an account has no earlier run on record (the first run, a new
  api key, an emptied cache) or its last run was longer ago; it no longer limits how old a reconciled payment may be.
  `--full` ignores the earlier runs and looks back `--since`, e.g. after restoring a database backup; given with
  `--fraud-suspected`, it stops the command with an error (exit code 2). `--limit` no
  longer applies to reconciling: a reconciling run given `--limit` stops with an error (exit code 2) before
  reconciling anything, so remove it from your cron entries. With `--fraud-suspected` it has no default any more (it
  was 100): without it, the report lists every flagged payment.
- **One reconciling run at a time.** A run takes a run lock, key `setono_sylius_quickpay_reconcile_run`, from the
  plugin's `setono_sylius_quickpay` lock resource, so the shared store of a multi-server shop keeps runs on different
  servers apart. A run started while it is held prints `Another run is reconciling payments; skipped.` and exits 0. A
  lock left by a run that died expires within 5 minutes (a `flock` lock is released with its process). `--dry-run` and
  `--fraud-suspected` take no lock. Before, nothing stopped a second run while one was going.
- **A callback arriving while the payment's lock is held runs nothing and is answered 409, on both callback urls.**
  Both urls reconcile the payment under its lock, held until the transition is applied and saved. A callback
  arriving while the lock is held runs nothing and is answered 409 Conflict with an empty body, so Quickpay retries
  it: it may report an operation newer than the lock's holder read (the authorize and capture callbacks of the
  capture mode "immediately" arrive moments apart), and the retry reconciles from a fresh read once the lock is
  released. A retried duplicate finds the saved state and changes nothing. Expect the occasional 409 in Quickpay's
  callback history and your access logs; it is this race, not an error. Before, the lock was released before the
  transition was applied and saved, and a locked-out duplicate was answered with a 2xx and still had its transition
  applied, so a duplicate could complete a payment, pay its order and sell its inventory twice, while a newer
  callback skipped on the lock was never retried. The lock key changed from `setono_sylius_quickpay_notify_<id>` to `setono_sylius_quickpay_payment_<id>`
  and callbacks and the reconciliation command now take the same one, so they never reconcile a payment at the
  same time. The `setono_sylius_quickpay` lock resource and its multi-server override are unchanged, and a broken
  lock store still fails open.
- **A forged callback changes nothing.** A callback whose HMAC doesn't match is answered 400 before anything about
  the payment changes, on both callback urls. Before, Sylius still reconciled and saved the payment (against
  Quickpay's real status) before the 400 was sent. The payment's lock is taken before the HMAC is checked, so a
  forged callback arriving while the lock is held is answered 409 like any other callback, and runs nothing.
- **Admin operations no longer apply a transition inside themselves.** The guards before capture, refund and
  cancel (skip the operation when Quickpay already did it) use the status check. Before, completing a payment
  Quickpay had already captured ran `complete` and its callbacks a second time from inside the first, and the
  guard's status read saved refreshed details; now it saves nothing.
- **Completing a payment Quickpay holds no authorization for fails with the plugin's own error, and sends nothing else
  to Quickpay.** When the status check before the capture maps the Quickpay payment's status to any payment state but
  `authorized` or `completed` (`new` for a payment the customer never paid, `failed` for a declined one), the
  `complete` transition throws the new `StateMachine\NoAuthorizationToCapture`, which names the Sylius payment, its
  Quickpay payment id and that state, and the transition aborts; the admin sees an error page with its message. Before,
  the plugin executed a capture anyway: for a never-paid payment Sylius fell back to a Convert without a token and the
  admin got an unexplained 500, and a declined payment had its link at Quickpay replaced with an auto-capture link
  before the transition aborted with a redirect. A payment Quickpay already captured still completes without a
  capture, and an authorized one is captured as before, after the opt-in fraud guard, which no longer runs for a
  payment that can't be captured.
- **An operation switched off in the plugin's config (`operations.capture`, `refund` or `cancel`) never touches the
  gateway**, so its transition is applied even when the payment's gateway configuration is unusable. Before, the
  gateway was built before the switch was read, so an unusable configuration aborted `complete` and `cancel` even with
  the operation switched off. With the operation on, an unusable configuration is that operation's error: `complete`
  and `refund` abort the transition, as before, and `cancel` logs a warning and the transition proceeds, like any
  other failed cancel; before, it aborted.
- **A payment switched to another payment method is no longer the plugin's**
  ([ADR 0006](docs/adr/0006-a-payment-is-linked-to-quickpay-only-through-its-details.md)). Sylius keeps a payment and
  its details when the customer switches it to another method, so a bank transfer chosen after the Quickpay window was
  opened still carries a `quickpayPaymentId`. Before, the state machine processor took it for a Quickpay payment:
  marking it paid failed with `NoAuthorizationToCapture` after a status check on the bank transfer's gateway, and a
  refund or cancel ran on that gateway. Now its `complete`, `refund` and `cancel` are left alone, the reconciler refuses
  it (`InvalidArgumentException`), the admin order page shows no Quickpay panel for it, and a callback about it is
  answered 204 with a warning on both callback endpoints: on its own callback url, a warning naming it and the payment
  method it moved to; on the shared endpoint, the warning that no payment matches.
- **The admin order page shows the Quickpay operations panel only for a payment with a Quickpay payment**: its method
  has a Quickpay gateway configuration and its details a Quickpay payment id. Before, any payment whose details held
  the `quickpayPaymentId` key got the panel, a null id included, and the panel showed the 404 page its route answered.
  The panel now shows its "could not load" notice with a retry for any answer that is neither OK nor its 502 notice.
- **A stored Quickpay payment id is read by payum-quickpay's rule everywhere**, a positive int or a digit string. The
  shared callback endpoint matched `"1e3"` as 1000 and the reconcile run read `"12abc"` as 12; an id that can't be read
  now never matches, and it is an error (Payum's `LogicException`) where the id is needed. Only payum-quickpay writes the
  id, always as an int, so payments it created are unaffected.

## Upgrading from `v2.0.0-beta.1`

### Added

- **`StateMachine\QuickpayHoldsCapturedMoney`**, a `\RuntimeException` thrown from a payment's `cancel` transition
  when Quickpay holds the payment's captured money (below). It carries the Sylius payment (`payment`) and its Quickpay
  payment id (`quickpayPaymentId`) as public readonly properties, and its message names both and says to reconcile
  the payment, then refund it. It is the `cancel` counterpart of `StateMachine\NoAuthorizationToCapture`, and on
  purpose not a `Sylius\Abstraction\StateMachine\Exception\StateMachineExecutionException`: Sylius'
  `UnpaidOrdersStateUpdater` catches that one and saves its batch, and under winzou the order is already cancelled in
  memory when its payment's cancel runs.

### Behavioural changes

- **Cancelling a payment aborts when Quickpay holds its captured money or a capture is in flight.** An order's
  `cancel` cascades to its payments, from the admin, the Admin API and `sylius:cancel-unpaid-orders`. Before, the
  plugin cancelled the Sylius payment whatever Quickpay said, logging Quickpay's refusal (or payum-quickpay's
  `OperationPendingException`) as a warning, so the order and payment ended up *cancelled* while Quickpay kept the
  customer's money, which Sylius then couldn't refund. Now:
  - when the status check before the cancel maps the Quickpay payment to *completed* (captured, partly refunded
    included), the transition throws `QuickpayHoldsCapturedMoney` and aborts. The status check is the only request
    sent;
  - when an operation, a capture say, is still in flight, payum-quickpay's `OperationPendingException` propagates and
    the transition aborts. No cancel is sent: the library refuses before it sends one;
  - everything else fails open as before: a Quickpay payment already cancelled is left alone, and a failed status
    check, an unusable gateway configuration or any other error from the cancel (never authorized, expired, already
    refunded) is logged as a warning and the transition proceeds.

  Cancelling such an order in the admin or the Admin API fails with the exception and saves nothing; the admin sees
  an error page, as when completing a payment Quickpay holds no authorization for. `sylius:cancel-unpaid-orders` ends
  the whole run at that order: nothing in its batch is saved, and every later run stops at the same order until its
  payment is reconciled. That takes a payment Quickpay captured that Sylius shows unpaid for the whole expiry period,
  which in practice happens only when the reconciliation command isn't scheduled. The README's
  [Troubleshooting](README.md#troubleshooting) says how to recover.

## Upgrading from `v2.0.0-beta.2`

### Added

- **`Checkout\DeclinedAttemptFlashSubscriber`**, an event subscriber on Sylius' after-pay page (route
  `sylius_shop_order_after_pay`) that tells a customer returning after a declined attempt that their payment was
  declined (below). Its flash message's translation key is `DeclinedAttemptFlashSubscriber::MESSAGE`,
  `setono_sylius_quickpay.payment_declined` in the `flashes` domain, shipped in all 16 locales. Service
  `Setono\SyliusQuickpayPlugin\Checkout\DeclinedAttemptFlashSubscriber`, constructor `(Payum $payum,
  QuickpayClientProviderInterface $quickpayClientProvider, QuickpayPaymentIdProviderInterface
  $quickpayPaymentIdProvider)`, logger-aware, tagged `kernel.event_subscriber`.
- **`Diagnosis\DiagnoserInterface`** (service `Setono\SyliusQuickpayPlugin\Diagnosis\Diagnoser`, constructor
  `(GatewayChecksInterface $gatewayChecks, LatestOrderNumberProviderInterface $latestOrderNumberProvider)`, aliased by
  the interface, which the doctor and save validation inject: decorating it changes both), with the values
  `Diagnosis\Finding`, `Diagnosis\FindingKind` and `Diagnosis\FindingOutcome`. `diagnose(GatewayConfiguration $gatewayConfiguration, bool $live = false): list<Finding>`
  finds out what the doctor and save validation both check about a gateway configuration, in the order the checks
  depend on each other; the doctor prints the findings, and save validation refuses a configuration with a failed one.
- **`GatewayConfigurationProviderInterface::accounts(): QuickpayAccounts`**, the Quickpay accounts of the stored gateway
  configurations. `QuickpayAccounts` holds `accounts`, a `GatewayConfiguration\QuickpayAccount` per distinct api key
  (its `key`, its `gatewayConfigurations`, `gatewayConfiguration()` to reach it with, and `gatewayNames()`), and
  `unusable`, the `UnusableGatewayConfiguration` of each unusable configuration, which can't be placed in an account.
  `QuickpayAccount::keyOf()` derives the key from the api key as the reconcile run already did for its watermarks, so
  stored watermarks stay valid. A class of your own implementing the interface needs the method; return
  `QuickpayAccounts::of($this->all())`.

### Changed constructors

| Class | `v2.0.0-beta.2` | Now |
|---|---|---|
| `Command\DoctorCommand` | `(GatewayChecksInterface $gatewayChecks, GatewayConfigurationProviderInterface $gatewayConfigurationProvider, RouterInterface $router, LatestOrderNumberProviderInterface $latestOrderNumberProvider)` | `(DiagnoserInterface $diagnoser, GatewayConfigurationProviderInterface $gatewayConfigurationProvider, RouterInterface $router)` |
| `Validator\Constraints\UsableGatewayConfigurationValidator` | `(GatewayChecksInterface $gatewayChecks, LatestOrderNumberProviderInterface $latestOrderNumberProvider)` | `(DiagnoserInterface $diagnoser)` |

The service definitions changed accordingly; only a redefinition or decoration of these services needs updating.

### Behavioural changes

- **The doctor no longer passes a private key check.** It printed ✔ `The private key signs and verifies callbacks`
  after signing a payload and verifying it with the same key, which passes for any private key, another Quickpay
  account's included. Nothing the doctor may ask Quickpay proves the key is the account's, so it now prints a warning
  (!) instead: `Only a callback can confirm the private key — a callback answered 400 in an order's "Quickpay
  operations" panel means it isn't the account's (Settings → Integration in the Quickpay manager)`. Warnings don't
  fail the run, so the exit code is unchanged. A missing private key is still a failed check.
- **A declined attempt no longer fails the payment.** When the customer's card was declined, Quickpay's callback, which
  arrives within the second, failed the Sylius payment, and Sylius added a new payment to the order. But Quickpay keeps
  the payment open, and the payment window takes the customer's next try on it. When the retry was approved, its
  callback still landed on the failed payment, which Sylius can't move on, so the order stayed awaiting payment while
  Quickpay held the money, and paying the order again failed. Now a declined attempt leaves the payment new, and the
  approved retry authorizes it (or completes it under the capture mode "immediately"). Only a Quickpay payment in the
  state `invalid` still fails the payment. This comes from `setono/payum-quickpay` `^2.0.0-rc.5`, which the plugin now
  requires: its `StatusAction` reports a declined attempt as new. A Sylius payment that already failed this way stays
  failed; the authorized money is in the Quickpay manager.
- **A customer who leaves the payment window after a declined attempt is told so.** Quickpay sends them to Sylius'
  after-pay page, which shows the order with its Pay button and, for a payment still new, no message. The plugin now
  adds an error flash: "Your payment was declined. Please try again, or choose another payment method." To find out,
  it reads the Quickpay payment once more on that return, only when the payment is still new; when that read fails,
  the customer gets no flash and a warning is logged.
- **`GatewayChecksInterface::agreement()` takes a gateway configuration with an agreement id.** Without one it throws a
  `\LogicException` and sends nothing; it passed it before. Quickpay then uses the account's default agreement, which the
  diagnosis passes without asking. A caller of its own checks the agreement id first.
- **The doctor prints each gateway's checks in the order they depend on each other**: its gateway options, the stored
  options that surprise, the `order_id` its order prefix gives the latest order, then the api key, the agreement and,
  with `--live`, the payment link permission. The order id now comes before the api key. The reminder about the
  private key and the hint to run with `--live` are printed once per run, before the gateways, instead of once per
  gateway: the `--live` hint whatever the api key's verdict (it followed an accepted api key only), and the private
  key reminder also when no gateway configuration is usable. Every line's wording is unchanged.
- **Save validation logs every check that didn't pass**, at info level, in English: a refused api key, agreement or
  order id, an unreadable configuration, a rejected gateway option (with payum-quickpay's reason), an undetermined
  check, a skipped one, and a stored deprecated option or unset capture mode. The messages read `Refused the gateway
  configuration of the Quickpay gateway "<name>": …` or `A warning about the gateway configuration of the Quickpay
  gateway "<name>": …`, each record's context has `gatewayName` and the finding's `kind`, plus `option` for a
  rejected option. The two logs it wrote before changed: an undetermined check read `Accepted the api key of the
  Quickpay gateway "<name>", whose check is undetermined: …` (or `Accepted agreement N of …`) with only `gatewayName`
  in its context, and now reads `A warning about …: Could not check the api key: …`; a rejected option read `Refused
  the gateway configuration of the Quickpay gateway "<name>": <reason>` with only `option`. Adjust a log alert matching
  the old text. What is refused, and the admin's messages, are unchanged.
- **The fraud report asks each Quickpay account once.** It queried Quickpay once per gateway configuration, but
  Quickpay lists an account's payments together, so payment methods sharing an api key (card and MobilePay, the usual
  setup) reported every flagged payment once per payment method, each copy under another gateway's name, and
  `--limit` counted the copies. Now each payment is reported once, and the table's `Gateway` column is `Gateways`,
  listing the account's gateway names (Quickpay can't say which payment method took a payment). The warning for a
  gateway it can't query reads `Gateway(s) "…": …`, naming every gateway of the account, and an unusable gateway
  configuration is reported before the accounts are queried, also when `--limit` is reached; it still fails the run.
