# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Sylius plugin that adds **Quickpay** (a Danish payment gateway) as a payment method.
It is a thin Sylius/Payum integration layer on top of the lower-level Payum gateway package
[`setono/payum-quickpay`](https://github.com/Setono/payum-quickpay) 2.x, which in turn delegates HTTP to
[`setono/quickpay-php-sdk`](https://github.com/Setono/quickpay-php-sdk) (PSR-18/17). The SDK owns the API
client (`Setono\Quickpay\Client\*`), request/response DTOs (`Setono\Quickpay\Request\Payment\*`,
`Setono\Quickpay\Response\Payment\*`) and enums; the gateway package owns the Payum actions plus the
`Setono\Payum\Quickpay\Api` helper; this package wires it all into Sylius's checkout,
state machine, and admin.

Targets PHP 8.1+, Symfony ^6.4, Sylius ~1.14. The active development branch is `2.x` (also the default/PR
base), tracking payum-quickpay 2.x (pre-release: the plugin requires `^2.0.0-rc.5`, the first release reporting a
declined attempt as new, not failed; rc.4 was the first with `OrderId`, rc.3 the first whose
convert takes an order description; the SDK is stable, `^1.4`, the first release typing an operation's callback fields).
The 2.x line itself is published as pre-release tags: `v2.0.0-alpha.1` and `alpha.2`, then `v2.0.0-beta.1`
(2026-11-17), `v2.0.0-beta.2` (2026-11-18) and `v2.0.0-beta.3` (2026-12-01). The Roave BC check compares a PR against its base branch, so a break it flags is real once the symbol
shipped in one of those tags. The `1.x` branch carries the payum-quickpay 1.5 line. Payment details are **scalar-only** in 2.x —
`quickpayPaymentId` is the source of truth and the payment is re-fetched from Quickpay when needed; it is read only
through `Quickpay\QuickpayPaymentIdProviderInterface` (ADR 0006).
`UPGRADE-2.0.md` (repo root) is the authority on what changed for stores upgrading from 1.x, and (its later
sections) from an earlier 2.0 alpha or beta: removed/changed classes, services, constructor signatures and behaviour —
keep it updated when further 2.x breaks land. A break landing after the latest beta (`v2.0.0-beta.3`) goes in a
section for upgrading from that beta, which the first such break adds, not in an earlier one. Domain terms are defined in `GLOSSARY.md`, settled decisions in
`docs/adr/`.

All dev tooling (PHPStan, PHPUnit, Rector, Infection, ECS, composer-dependency-analyser, composer-normalize) is
delegated to the **`setono/sylius-plugin-pack`** meta-package — it is not listed package-by-package in
`require-dev`, except `shipmonk/composer-dependency-analyser`, which the skeleton lists directly too. The setup mirrors [`Setono/SyliusPluginSkeleton@1.14.x`](https://github.com/Setono/SyliusPluginSkeleton/tree/1.14.x).

## Commands

```bash
composer phpunit          # run both PHPUnit suites (the functional one needs the test database)
vendor/bin/phpunit --testsuite unit                      # unit suite: tests/Unit, no database
vendor/bin/phpunit --testsuite functional                # functional suite: kernel tests against the test database
composer analyse          # PHPStan (level max) — boots the test app via tests/PHPStan/*.php loaders
composer check-style      # ECS dry-run (sylius-labs coding standard)
composer fix-style        # ECS auto-fix
vendor/bin/phpunit --filter PaymentProcessorTest         # run a single test
vendor/bin/rector process --dry-run                      # Rector (UP_TO_PHP_81), dry-run
vendor/bin/composer-dependency-analyser                  # unused/undeclared dependency check
```

CI (`.github/workflows/build.yaml`) is the bar a change must pass — jobs: coding-standards
(`composer validate --strict`, `composer normalize --dry-run`, `composer check-style`,
`vendor/bin/rector process --dry-run`, `lint:yaml`, `lint:twig`), dependency-analysis (composer-dependency-analyser),
static-code-analysis (`composer analyse`), unit-tests (the unit suite), integration-tests
(`lint:container`, `doctrine:schema:create`, `doctrine:schema:validate -vvv`, the functional suite), mutation-tests
(Infection over both suites, MySQL; *Mutation testing* below) and code-coverage (MySQL, both
suites, Codecov). Matrix: PHP 8.1–8.3 × Symfony `~6.4.0` × deps lowest/highest. A separate
`backwards-compatibility-check.yaml` runs Roave BC-check on PRs.

PHPStan runs at `level: max` with **no baseline** — the error count is zero and must stay there; fix new
errors rather than introducing a baseline.

### Mutation testing
Infection (`infection.json.dist`) mutates `src/` and runs both suites against each mutant, so a module tested only
functionally counts as covered. Each of its parallel test processes gets Infection's `TEST_TOKEN` (1 to the thread
count), and the test app gives each token its own test database (Doctrine's `dbname_suffix`:
`setono_sylius_quickpay_test1`, ...) and kernel cache (`var/cache/test1`, ...); the initial run uses the plain test
database. Create the databases first, for every thread you run with:
`(cd tests/Application && for t in 1 2 3 4; do TEST_TOKEN=$t bin/console doctrine:database:create --env=test && TEST_TOKEN=$t bin/console doctrine:schema:create --env=test; done)`,
then `vendor/bin/infection --threads=4`. CI does the same for `--threads=max`. The score goes to the Stryker dashboard
for `2.x` (the README badge). It is about 94%, and CI fails below 90% (`minMsi`, `minCoveredMsi`): a change comes with
tests that kill its mutants, and an escaped one that can't be killed (an equivalent mutant) is left, not hidden with
an ignore. A mutant may run 60 seconds (`timeout`): a timeout counts as detected, so a slow
functional run must not end in one. On PHP 8.4, API Platform's deprecations on stderr make Infection abort its
initial run; run it on PHP 8.3, like CI, or with `error_reporting` excluding `E_DEPRECATED` and `log_errors` off in
an ini file on `PHP_INI_SCAN_DIR`. An errored mutant also counts as detected: if a run reports errors, read why
(`--log-verbosity=all`) before trusting the score; a broken test bootstrap once made every mutant error.

## Test application

`tests/Application/` is a full, bootable Sylius 1.14 app (structure mirrors the skeleton) used as the host for
static analysis, PHPUnit bootstrapping, and integration testing. PHPStan boots it through
`tests/PHPStan/console_application.php` (Symfony) and `tests/PHPStan/object_manager.php` (Doctrine); PHPUnit
bootstraps from `tests/Application/config/bootstrap.php`. The plugin is wired into the app via
`config/packages/setono_sylius_quickpay.yaml` (imports the plugin's `app/fixtures.yaml`)
and `config/routes/setono_sylius_quickpay.yaml`.

Run any Symfony console command for the plugin from inside that directory, e.g.
`(cd tests/Application && bin/console debug:container setono_sylius_quickpay)`. For a manual run:
`(cd tests/Application && yarn install && yarn build && bin/console doctrine:database:create && bin/console doctrine:schema:create && bin/console sylius:fixtures:load -n)`.

### Test layout
Each PHPUnit suite is one directory: `tests/Unit/` (no kernel, no database; paths mirror `src/`, namespace
`Setono\SyliusQuickpayPlugin\Tests\Unit\…`) and `tests/Functional/` (below). Test support stays outside both, where
either suite and the test application can reach it: the Quickpay HTTP double `tests/Quickpay/ScriptedHttpClient` (the
functional suite's, below; a unit test at the HTTP seam puts it in Symfony's `MockHttpClient` itself, as
`GatewayChecksTest` does, or uses a `MockHttpClient` closure), `tests/Quickpay/TemporaryCacheDir` (a trait giving a
unit test that builds the real client provider a fresh `$this->cacheDir` for the SDK's mapper cache),
`tests/Log/RecordingLogger` (give it to a logger-aware service and assert on its `records`: level, message, context),
`tests/Cache/RefusingArrayAdapter` (an array cache pool that, while `refusing`, saves nothing and returns false, as a
full or unreachable cache does; what it held before stays), `tests/GatewayConfiguration/GatewayConfigurations`,
`tests/Payum/OfflineNotifyAction`, `tests/Application/` and `tests/PHPStan/`. `GatewayConfigurations` is the one shared
helper for real gateway config objects: `of($config, $gatewayName)` and `encrypted()` give the module's
`GatewayConfiguration`, `entity(...)` and `encryptedEntity()` Sylius' `GatewayConfig` entity (encrypted = the encrypted
flag with nothing decrypted, as Doctrine loads it), `USABLE` the two required gateway options. Never double
`getConfig()` arrays; a reader's unit test doubles `GatewayConfigurationProviderInterface` and returns values from this
helper (`accounts()`: `QuickpayAccounts::of()` of them), or, when its payment methods carry their gateway configs, uses
the real `GatewayConfigurationProvider` over a stubbed repository (the payment link, the operations panel, the Twig
extension). A caller of the Quickpay payment id (the shared endpoint, the fraud check, the client provider) uses the real
`QuickpayPaymentIdProvider` over that doubled `GatewayConfigurationProviderInterface`, never a double of the id provider.
A caller reading a Quickpay payment (the fraud check, the operations panel) doubles
`QuickpayClientProviderInterface` and returns the SDK's `Payment` objects or throws, never an SDK client (the fraud
report, which asks for a client per Quickpay account, gets real SDK clients on Symfony's `MockHttpClient`); the
diagnoser, the one caller of the gateway checks, doubles `GatewayChecksInterface` and returns verdicts, and its latest
order number by doubling `LatestOrderNumberProviderInterface`; a caller of the diagnoser (the doctor, save validation's
unit test) doubles `DiagnoserInterface` and returns findings (save validation's functional tests run the real diagnoser and create
numbered orders instead, flushed, since the provider queries the database). The order describer's
unit test builds real Sylius orders (items, units, adjustments, addresses, customers, shipments) and uses the real VAT
rate resolver; each case asserts that the basket and shipping add up to the order total. The convert action is glue
around payum-quickpay's convert, which the library tests, so it is tested only functionally, through the real gateway.

### Functional suite
`tests/Functional/` holds kernel tests against the test application's database (create it once with
`(cd tests/Application && bin/console doctrine:database:create --env=test && bin/console doctrine:schema:create --env=test)`).
Extend `tests/Functional/FunctionalTestCase`. dama/doctrine-test-bundle (registered in `phpunit.xml.dist`) rolls
each test back, so a test builds its own entities from Sylius' factories (`createSyliusPayment()`); no fixtures.
Only Quickpay's HTTP is substituted, below the plugin's scoped HTTP client: in the `test` env,
`tests/Quickpay/ScriptedHttpClient` is the framework's `http_client.mock_response_factory`
(`config/packages/test/setono_sylius_quickpay.yaml`), so every request to Quickpay, the gateways' and the plugin's own,
runs through the real client provider, SDK clients and HTTP policy and arrives there with the options the scoped
client gave it. Script every Quickpay call with `$this->quickpay()->respond('GET', '/payments/1', ...)` (a PSR-7
response, or a `MockResponse` for what PSR-7 can't express: no answer, its `error` option, or a body that breaks off)
and assert on `$this->quickpay()->sentRequests()` (`"METHOD /path"` each); `sentRequestOptions()` gives each
request's options in the same order, as Symfony's HTTP client resolved them (`timeout` and `max_duration` as floats,
`normalized_headers` keyed by lowercase name, e.g. `['authorization']`, `query` the url's query parsed, values as
strings). A response answers every later request to its method and path until scripted again, so a paginated list
needs its pages scripted by query: `respond('GET', '/payments', $lastPage, ['page' => 2])` answers only requests
carrying those parameters with those values; the response scripted for the most matching parameters wins, and one
scripted without a query answers any query. An unscripted request throws a `LogicException`, whichever path sent it.
The gateway, Sylius' payment-state extension, the state machine, the lock and the database are real.
`$this->holdLockOf($quickpayPaymentId)` holds a payment's lock (as a callback being handled would) until you release
it; `$this->holdRunLock()` holds a reconcile run's run lock (key `PendingPayments::RUN_LOCK_KEY`, as another run
reconciling payments would). In the `test` env the pool `setono_sylius_quickpay.reconcile` is a public array adapter,
so each booted kernel starts without watermarks or a retry list, as a first run does, and a test reads what a run
stored from the container; to make it refuse to save, `self::getContainer()->set()` a `RefusingArrayAdapter` under its
name before anything uses it.
`createSyliusPayment()` takes a null Quickpay payment id (no details: a payment that never got a payment link), a
`method:` (another payment method) and a `createdAt:`. To count how often a payment transition (and so its callbacks)
ran, under either adapter, take `$transitions = $this->recordPaymentTransitions()` before acting and assert on
`$transitions->getArrayCopy()`. For inventory evidence, order tracked variants:
`$variant = $this->createTrackedVariant($code, onHand: 5, onHold: 1)` and
`createSyliusPayment(..., orderedVariants: [$variant])` (the order then totals the payment's amount and paying it sells
one unit of each); read the committed counts with `$this->inventoryOf($variant)`. To store another payment method with
its gateway configuration as given (an unusable one, say, or another factory's), use
`$this->createPaymentMethod($code, $config, factoryName: 'offline')`; its gateway is named after its code. To build an
order of your own, as a checkout needs one with addresses, taxes and a shipment, use `channel()`,
`createOrder($channel, $paymentState, $number)`, `createOrderItem($variant, $unitPrice, $quantity)`,
`quickpayPaymentMethod()` and `createResource($factoryId)` (`ConvertPaymentActionTest::createCheckoutPayment()` is
one); a Quickpay request's JSON body is its `sentRequestOptions()` entry's `body`. A variant with fewer units on hold
than ordered makes Sylius' sale throw mid-transition, a real failing state-machine callback. `$this->reconciler()` is
the module as wired; `transitioningQuickpayStatuses` is the shared Quickpay status → transition data provider, and
`locales` the shared provider of the 16 locales the translations ship in.
`self::quickpayPayment($id, $state, $approvedOperations, ...)` builds `GET /payments/{id}`'s answer; its
`declinedOperations:` come before the approved ones (a declined attempt, then the approved retry) and its
`pendingOperations:` after them.
`self::quickpayCallback($quickpayPaymentId)` builds Quickpay's signed callback for
the shared endpoint (pass `privateKey:` to forge one): `self::$kernel->handle()` it to POST it, or
`$this->receiveCallback()` it to make it the request being handled when calling the module directly (Payum reads
the callback from the request stack). For a gateway other than Quickpay, the `test` env gives Payum's offline
gateway a notify action that marks the payment captured (`tests/Payum/OfflineNotifyAction`, registered in
`config/packages/test/payum.yaml`). To run a test under both state machine adapters, use
`@dataProvider stateMachineAdapters` and `self::bootKernelWithStateMachineAdapter($adapter)`: `symfony_workflow`
runs in the `test_workflow` env (`config/packages/test_workflow/`, which imports the `test` config), sharing the
test database through `.env.test`'s fixed `DATABASE_URL`. In both test envs the `setono_sylius_quickpay` lock
resource is an in-memory store, shared within the test process only.

## Architecture

The payment lifecycle is implemented with **Payum's action pattern**, by payum-quickpay's 2.x actions: convert
(finding or creating the Quickpay payment), authorize (payment-link creation + notify-token minting), capture, refund,
cancel, status (balance-aware), notify (HMAC validation). The plugin shadows none of them (ADR 0004). Its one Payum
action, `src/Action/ConvertPaymentAction.php` (registered in `src/Resources/config/services.xml` with
`<tag name="payum.action" factory="quickpay">`), takes Sylius' convert of the Sylius payment, which no library action
supports, and hands the library's convert the order description (*Convert and the order description* below).

Services use **FQCN ids** in `services.xml`, with an interface → class alias for every `*Interface` the plugin
defines (`PaymentReconcilerInterface`, `GatewayConfigurationProviderInterface`, `PaymentProcessorInterface`,
`QuickpayPaymentIdProviderInterface`, `QuickpayClientProviderInterface`, ...) — inject the interface, alias resolution
does the rest.

### Convert and the order description (`src/Action/`, `src/OrderDescription/`)
Read `GLOSSARY.md` (Order description) and `docs/adr/0004-payum-quickpay-owns-the-convert.md` first. The rule from the
ADR: **payum-quickpay owns the convert; the plugin only describes the order.** A checkout's convert passes three steps:
- **Sylius' convert of the Sylius payment.** On a new payment, Sylius' `CapturePaymentAction` and
  `AuthorizePaymentAction` first execute `Convert` to `array` with the Sylius payment itself as the source, fall back
  to a synthetic Payum payment only on `RequestNotSupportedException`, and store the result as the payment's details.
  `Action/ConvertPaymentAction` (args `OrderDescriberInterface`, `sylius.payment_description_provider`) supports
  exactly that first attempt, a Sylius core payment as the source. The library's convert supports only Payum payment
  models, which a Sylius payment isn't, so the two never compete, Payum's action order doesn't matter, and the
  fallback never runs for a Quickpay gateway. The action builds payum-quickpay's `Model\DescribedPayment` as Sylius'
  fallback builds its synthetic payment (number = order number, total = payment amount, currency = order currency,
  client email and id = the customer's, Payum's description from Sylius' payment description provider, details = the
  Sylius payment's), sets the describer's order description on it, executes `Convert` of it on the gateway with the
  request's token, and returns that result. It reads the order from the payment, so it needs no token (without one,
  the library sets no continue/cancel urls).
- **The order describer.** `OrderDescription\OrderDescriberInterface` (service `OrderDescriber`, arg
  `Taxation\VatRateResolverInterface`; both decoratable) `describe(OrderInterface): OrderDescription` returns
  payum-quickpay's value, holding the SDK's own `Address`, `BasketItem`, `Shipping` and `Shopsystem`. Each address:
  "first last" name, company, street, city, postcode, province name or else code, the country as alpha-3 (Symfony
  Intl), the phone as both phone and mobile number, the customer's email. **The basket and shipping add up to the
  order total** (Klarna requires basket + shipping = the payment's amount; Quickpay's `item_price` is per unit, VAT
  included):
  - per order item, one `BasketItem` per distinct `OrderItemUnit::getTotal()` (price + the unit's promotions + tax
    added on top; included tax is neutral, so it is gross either way), in the order the units come: the units with
    that total as quantity, the variant code, the product and variant names joined by a space only when both are set
    (the variant code when neither is), the unit total, the item's VAT rate (`forOrderItem()`); a unit total of 0
    still gets its line;
  - then one line per non-neutral, non-zero adjustment on the item itself, and after every item, one per such
    adjustment on the order except the types `Order::getShippingTotal()` counts (shipping, order shipping promotion,
    tax): quantity 1, its amount (negative for a discount or gift card), its type as item number, its label (else its
    type) as name, never its origin code (a gift card's or coupon's code), the VAT rate from `forAdjustment()`.

  It doesn't add up when the payment's amount isn't the order total (partial payments, Quickpay's auto fee) or Sylius
  clamps a negative unit, item or order total at 0. Shipping: the order's shipping total and the shipping VAT rate,
  always sent. Shop system: `setono/sylius-quickpay-plugin` and its installed version, or `unknown`. VAT rates come
  from `Taxation/VatRateResolver` (reads the tax adjustments, falling back to deriving the rate from the totals; an
  adjustment line's rate is its details' `taxRateAmount`, else 0). A part the order lacks is left out, so the checkout
  still reaches the payment window: no customer or email → addresses without an email; no billing address → no
  invoice address; no shipping address → no shipping address; a country Symfony Intl has no alpha-3 code for → that
  address without a country. An order item without a variant, or an address without a street or a country, still
  fails: Sylius always sets them, so such an order is broken.
- **payum-quickpay's convert** owns the rest: the order id (`order_prefix` + the payment number), finding or creating
  the Quickpay payment (a never-paid one under the same order id is picked up, one with an approved operation
  refused), the currency check, the continue/cancel urls from the token, the scalar details (`quickpayPaymentId`,
  `order_id`, `amount`, `currency`, the urls) and the exceptions. It sends the order description only when it creates
  the Quickpay payment: a picked-up payment, or one whose details already carry a `quickpayPaymentId`, keeps the
  description it was created with, and no update is sent. See its README, *Describing the order*.

`tests/Functional/Action/ConvertPaymentActionTest` runs the whole path: a checkout's `Capture` with a token through the
real gateway (the create request's body, the stored details, the redirect to the payment window), a picked-up
payment, and a convert without a token. `tests/Unit/OrderDescription/OrderDescriberTest` pins the mapping.

### Gateway configuration (`src/GatewayConfiguration/`)
Read `GLOSSARY.md` (Gateway configuration, Gateway option, Capture mode) and
`docs/adr/0002-payum-quickpay-owns-gateway-option-rules.md` first. The rule from the ADR: **payum-quickpay owns what a
gateway option means** (1.x names, defaults, normalization, validation: `Setono\Payum\Quickpay\GatewayOptions`, the
code the gateway itself is built from), and the plugin reads a stored gateway configuration only through this module.
Don't add a reader of `getConfig()` keys or a filter on the factory name anywhere else; a new gateway option starts in
the library and only gets a form field and its translated save message here (ADR 0002). The one factory-name filter
left outside the module is `Reconciliation/PendingPayments`' DQL join (`gatewayConfig.factoryName = quickpay`), a
deliberate exception: it selects the pending payments of Quickpay gateways inside the database query, which the
module's lookups can't do.
- **`GatewayConfigurationProviderInterface`** (service `GatewayConfigurationProvider`, arg
  `sylius.repository.gateway_config`) finds the stored Quickpay gateway configurations (factory name `quickpay`):
  `all()`, `forGatewayName()` (looked up by name among the stored configs, as Payum's dynamic registry does),
  `forPaymentMethod()` and `forPayment()` (through its method). A lookup answers null for a missing or non-Quickpay
  configuration. Listing and lookup never throw for an unusable configuration.
- **Quickpay accounts** (`GLOSSARY.md`): `accounts(): QuickpayAccounts` groups `all()` by api key, the one place that
  rule lives (`QuickpayAccounts::of()`, which a caller's unit test uses to build what its doubled provider returns).
  `QuickpayAccounts` holds `accounts` (a `QuickpayAccount` per distinct api key, in the order its first gateway
  configuration comes: `key`, the first 32 hex digits of the api key's sha256 via `QuickpayAccount::keyOf()`, never the
  api key itself; `gatewayConfigurations`; `gatewayConfiguration()`, the first, to reach the account with;
  `gatewayNames()`) and `unusable` (an `UnusableGatewayConfiguration` per unusable configuration, unreadable or with any
  option the library rejects: no option of it is read, its api key included, so it belongs to no account). Whatever lists Quickpay payments (`GET /payments` is account-wide) asks each account
  once: the pending payments module and the fraud report.
- **`GatewayConfiguration`** (value; `fromGatewayConfig()` for the entity, `fromConfig($config)` for a bare stored
  array such as the admin form's `config` field, which has no gateway name): `gatewayName`; `options(): GatewayOptions`
  (the library's typed, normalized options); `captureMode(): CaptureMode` (`OnCompletion`/`Immediately`, the
  *effective* mode: Sylius' `use_authorize` as `CaptureMode::fromUseAuthorize()` reads it, immediately when it isn't
  set or is falsy under PHP's bool cast, which is Sylius' checkout rule; then immediately when the library reads a
  stored `auto_capture` as true); `isCaptureModeSet()` (`use_authorize` stored and not null);
  `usesDeprecatedOptions()` (the library's check). `CaptureMode` owns the mapping to and from `use_authorize`
  (`fromUseAuthorize()`, `useAuthorize()`); don't write a `use_authorize` ternary elsewhere.
- **Reading a configuration the library rejects**, for whoever shows or checks one that may still need fixing (the
  admin form, the order id checks): `optionsWithRejectedAsStored(): GatewayOptionValues` never throws for
  a readable configuration (an unreadable one throws as `options()` does). `values` holds every option the library
  reads (the keys of `GatewayOptions::DEFAULTS`, each read from the `GatewayOptions` property named after it in
  camelCase), by current name: the library's normalized value where it accepts the option, the stored value (null when
  not stored) where it rejects it; `rejected`/`isRejected()` say which are as stored; `captureMode` is the effective
  mode, with `auto_capture` folded in unless it is rejected. The plugin holds no list of the library's required options:
  the accepted options are re-read without the rejected ones, and only when that re-read still reports options (only
  required ones can be, now missing) does a placeholder stand in for exactly those; should the library still reject
  it, every option is as stored. `withoutDeprecatedOptions()` is the stored configuration as re-saving the payment
  method stores it before any change: current names, `auto_capture` dropped and the capture mode written as
  `use_authorize`, everything else as stored.
- **Unusable** = invalid by the library's rules, or read as no configuration at all (an encrypted configuration
  nothing decrypted: Payum's model then returns null). Reading one, `options()` (and `captureMode()` only when it needs
  a stored `auto_capture`) throws `UnusableGatewayConfiguration`: `gatewayName`, `isUnreadable()` (no configuration
  at all; its message is the one place saying encrypting gateway configurations is not supported), `getViolations()`
  (the library's message per option, keyed by its current name; empty for an unreadable one). Each reader applies its
  own error policy to it; ask `isUnreadable()` rather than checking for empty violations.
- Readers, each keeping its own error policy for an unusable configuration: the shared callback endpoint (order
  prefixes from `all()`, an unusable configuration propagates → 500), `PayumNotifyController` (`forGatewayName()`: is
  the token's gateway a Quickpay one; `forPayment()`: is its payment still a Quickpay one), `PaymentLinkProvider`
  (`forPayment()`: is the payment a Quickpay one), the Quickpay payment id module (`forPayment()`: *A payment's
  Quickpay payment id* below), the reconciler, the state machine processor and the operations panel's log
  (`forPayment()->gatewayName`: the one way the plugin gets a payment's gateway),
  `PaymentMethodLogoProvider` (`forPaymentMethod()`; unusable → no logos and a warning log), the client provider's
  `quickpayPaymentOf()` (`forPayment()`; none → null, unusable → throws) and through it `FraudChecker` (null → no
  fraud, unusable → fails open with a warning log) and `PaymentOperationsAction` (null → 404, unusable → the inline
  error, 502, and a warning log), and the reconcile command's fraud report (`accounts()`;
  unusable → a warning naming the gateway and a non-zero exit, the accounts are still queried). The gateway
  factory builder's `quickpay.client` closure reads each gateway's own config through `fromConfig()` and the client
  provider (*Quickpay client and HTTP policy* below), so building the gateway of an unusable configuration throws
  `UnusableGatewayConfiguration` (not payum-quickpay's `InvalidGatewayOptions`, a Payum `ExceptionInterface`; the
  message names "a Quickpay gateway", since Payum passes no gateway name with the config).
- The diagnoser (the doctor diagnoses each of `all()`, save validation the configuration being saved): an unusable
  configuration is one failed finding per violation (an unreadable one is a single failed finding with the exception's
  message) and its checks against Quickpay are skipped, while the order id a readable one's order prefix gives is still
  checked; a usable one's checks run on the typed `GatewayOptions` (see *Gateway configuration diagnosis* below).
- **The order prefix the gateway sends**, `GatewayConfiguration::orderPrefix(): ?string`, read through
  `optionsWithRejectedAsStored()` even when the library rejects other options: null for an unreadable configuration or
  one whose order prefix the library rejects (its violation says so). The diagnosis checks the order id it gives
  (*The order id* below).

### The order id (`src/OrderId/`)
Read `GLOSSARY.md` (Order id, Order prefix) first. payum-quickpay owns the order id both ways (`OrderId::of($prefix,
$number)` builds it or throws `InvalidOrderId`, a Payum `LogicException` carrying `prefix`, `number` and `orderId`;
`OrderId::numberIn($orderId, $prefix)` reads the number back or gives null) and rejects an `order_prefix` that can never
start one (a character outside letters, digits, space, `.`, `_`, `-`, or more than 19 characters) as a gateway option
violation, so the plugin re-implements none of it. What only the store knows is how long its order numbers get:
- **`LatestOrderNumberProviderInterface`** (service `LatestOrderNumberProvider`, args `doctrine`,
  `%sylius.model.order.class%`): `getLatestOrderNumber(): ?string`, the newest order's number among those that have
  one (carts have none), null when there is none; `STAND_IN_ORDER_NUMBER` (`000000001`, Sylius' default first number)
  stands in then.
- **The diagnosis** (`Diagnosis\Diagnoser`, for save validation and the doctor) runs `OrderId::of()` on the
  configuration's `orderPrefix()` and the latest order number (or the stand-in, read on every `diagnose()`), whenever
  `orderPrefix()` isn't null, so also for a configuration rejected for other options. No fixed length budget anywhere:
  a store numbering its orders its own way is held to its own numbers.
- **The shared endpoint** reads the candidate order numbers with `OrderId::numberIn()` (*Callbacks* below).

### Quickpay client and HTTP policy (`src/Quickpay/`)
Read `docs/adr/0003-the-plugin-owns-the-quickpay-http-client.md` first. The rule from the ADR: **every request to
Quickpay goes through one scoped HTTP client with one policy**, the gateway's and the plugin's own alike.
- `SetonoSyliusQuickpayExtension::prepend()` prepends the framework scoped client `setono_sylius_quickpay.http_client`:
  base URI `https://api.quickpay.net`, `timeout` 10, `max_duration` 10, no `retry_failed` (a retried capture or refund
  can move money twice). Apps override single options under the same name in their framework config (deep-merged; the
  README shows a GET-only `retry_failed`). An app's `default_options.retry_failed` reaches the scoped client only when
  the same `framework` config block also configures it, and is given as settings: Symfony's config normalization copies
  it per block, onto the scoped clients listed there (the README warns about it). The 10 s ceiling is set against the reconcile lock's 60 s TTL (a callback
  makes up to four sequential reads). No per-method or per-caller policies.
- **`QuickpayClientProviderInterface`** (service `QuickpayClientProvider`, args `setono_sylius_quickpay.http_client`,
  `%kernel.cache_dir%/setono_sylius_quickpay/quickpay_sdk` and `GatewayConfigurationProviderInterface`):
  `forGatewayConfiguration(GatewayConfiguration)` builds
  a new SDK client on every call (no caching: a changed api key needs no invalidation) from `options()` (api key,
  `synchronized`), on a `Psr18Client` over the scoped client, with the SDK's Valinor mapper cache (`FileSystemCache`)
  in that directory. It throws `UnusableGatewayConfiguration` for an unusable configuration.
  `quickpayPaymentOf(PaymentInterface): ?Payment` is the payment-scoped read: the Quickpay payment (the SDK's
  `Payment`) of a Sylius payment, `GET /payments/{idOf()}` with a client for its gateway configuration. Null when the
  Quickpay payment id module's `has()` is false (checked before the configuration is read, so a payment without one
  never throws). It throws `UnusableGatewayConfiguration`, Payum's `LogicException` (`idOf()`, an id payum-quickpay
  can't read) and the SDK's `QuickpayException`s; the fraud check and the operations panel each apply their own error
  policy. Its 4th arg is `QuickpayPaymentIdProviderInterface`.
- The gateway gets its client from the provider: `QuickpayGatewayFactoryBuilder` sets payum-quickpay's `quickpay.client`
  gateway option to a closure Payum resolves with the gateway's own config (builder defaults come before
  `payum.api`, and Payum resolves closures in order). payum-quickpay's check that the client agrees with
  `synchronized` still runs on that client (`QuickpayGatewayFactoryBuilderTest`).
- Nothing else builds an SDK client: no caller turns an api key into a client itself. `tests/Unit/Quickpay/QuickpayClientProviderTest`
  tests the provider at the HTTP seam (Symfony's `MockHttpClient`), `tests/Functional/QuickpayHttpPolicyTest` asserts
  `timeout` and `max_duration` on a gateway operation's request and on a plugin call's request (the api key gateway
  check), and `tests/Functional/QuickpayClientProviderTest` proves the provider's clients reach the scripted Quickpay.

### A payment's Quickpay payment id (`src/Quickpay/QuickpayPaymentIdProvider*`)
Read `GLOSSARY.md` (Quickpay payment id) and `docs/adr/0006-a-payment-is-linked-to-quickpay-only-through-its-details.md`
first. The rule from the ADR: **a Sylius payment is linked to its Quickpay payment only through its details, read
through one module.** A payment is a Quickpay payment while its payment method has a Quickpay gateway configuration
(`forPayment()`), never because its details carry an id: Sylius keeps a payment and its details when the customer
switches it to another payment method, so a bank transfer chosen after the Quickpay window was opened still carries
one. The id is read by payum-quickpay's `Details` rule. Don't read `quickpayPaymentId` anywhere else.
- **`QuickpayPaymentIdProviderInterface`** (service `QuickpayPaymentIdProvider`, arg
  `GatewayConfigurationProviderInterface`): `has(PaymentInterface): bool` (a Quickpay gateway's payment whose details
  carry an id, `Details::hasPaymentId()`: present and not null, readable or not; never throws), `idOf(): int`
  (`Details::paymentId()`: a positive int or a digit string; throws Payum's `LogicException` when `has()` is false or
  the id can't be read), `tryIdOf(): ?int` (null for none or an unreadable id, never throws: what matching by id uses).
- **Where an id is needed** (`quickpayPaymentOf()`, the reconciler's lock key, the processor's capture) an unreadable
  one is an error; **where payments are matched by id** (the shared endpoint among an order's payments, the pending
  payments among the listed ids) it never matches and never throws. Logs use `tryIdOf()`.
- **There is no queryable link**: Sylius' `details` is a Doctrine `json` column, so no portable query finds a payment by
  its Quickpay payment id; matching is done in PHP over a known set of payments.
- payum-quickpay's own convert reads the id with `isset()`, which on Payum's `ArrayObject` is exactly `hasPaymentId()`.
- `tests/Unit/Quickpay/QuickpayPaymentIdProviderTest` pins the rule (readable, missing, unreadable ids, another
  gateway's payment).

### Gateway checks (`src/Quickpay/GatewayCheck/`)
Read `GLOSSARY.md` (Gateway check, Verdict) first. A gateway check tests against Quickpay what a usable gateway
configuration's credentials allow and returns a **verdict**; callers branch on its outcome and never catch SDK
exceptions or interpret Quickpay's status codes themselves.
- **`GatewayChecksInterface`** (service `GatewayChecks`, arg `QuickpayClientProviderInterface`, so every check follows
  the HTTP policy): `apiKey(GatewayConfiguration): Verdict`, `agreement(GatewayConfiguration): Verdict`,
  `paymentLinkPermission(GatewayConfiguration): Verdict`.
  Each check takes a usable configuration: the provider throws `UnusableGatewayConfiguration` for an unusable one,
  before any request. New checks are methods here, each returning a `Verdict`. The diagnoser is their one caller
  (*Gateway configuration diagnosis* below): it decides which check runs when.
- **`Verdict`**: `outcome` (`VerdictOutcome`: `Passed`, `Failed`, `Undetermined` when Quickpay's answer proves
  neither), `reason` (why it failed or proves nothing; null on a pass) and `note` (a caveat, on any outcome, e.g. how a
  pass was proven or what a check left on the account). Built with `Verdict::passed(?note)`, `failed(reason, ?note)`
  and `undetermined(reason, ?note)`. The reason and note are English, for the console and logs; the diagnosis turns each
  verdict into a finding, which save validation words in the admin's language.
- Classification lives here once, in `GatewayChecks::ask()`, which sends one request of a check and takes the verdicts
  for an accepted request, a refusal (401/403) and, for the agreement, a 404: a refusal is evidence; any other SDK
  error (`QuickpayException`: transport errors, an answer that breaks off after its headers arrived, a body that isn't
  JSON or doesn't map included) is undetermined, with the error's message as the reason. Anything else propagates.
- **Api key**: `/ping` accepted → passed. `/ping` refused with 401/403 → a one-item `/payments` read decides, because
  Quickpay answers 401 on `/ping` both for an invalid key and for a valid key whose api user lacks the `/ping`
  permission (verified live): accepted → passed with the note that the api user lacks `/ping`; 401/403 → failed.
- **Agreement** (`agreement()`): the agreement id the gateway sends (typed options, so the 1.x `agreement` and a blank
  id count as payum-quickpay reads them). It takes a configuration with one: none → `\LogicException`, nothing sent
  (Quickpay then uses the account's default agreement, which the diagnosis passes without asking). `GET
  /agreements/{id}`: accepted → passed; 404 → failed; 401/403 → undetermined (the api user may lack the `/agreements`
  permission); any other error → undetermined.
- **Payment link permission** (`paymentLinkPermission()`, the doctor's `--live` check; the one check that writes to the
  account): creates a money-less test payment (`POST /payments`, DKK, order id = `OrderId::of()` of the gateway's order
  prefix and `dr` + 6 random hex digits; an `InvalidOrderId` there, a prefix leaving no room for it, is undetermined
  with nothing sent): 401/403 → failed (may not create payments). Then puts a link on it (`PUT /payments/{id}/link`):
  401/403 → failed (may not create payment links), accepted → passed. Then deletes the link, best effort (its errors are
  ignored). Once the test payment exists, every verdict's note names it (id and order id): it stays on the account.
- Tested at the HTTP seam in `tests/Unit/Quickpay/GatewayCheck/GatewayChecksTest` (the real provider over
  `ScriptedHttpClient` in Symfony's `MockHttpClient`). The diagnoser's unit test doubles `GatewayChecksInterface` and
  returns verdicts.

### Gateway configuration diagnosis (`src/Diagnosis/`)
Read `GLOSSARY.md` (Diagnosis, Finding, Gateway check, Verdict) first. A diagnosis is everything the plugin can find out
about whether one gateway configuration works, as a list of findings; the doctor prints them and save validation refuses
a configuration with a failed one. Which check runs when lives here only: neither caller asks a gateway check, reads
the latest order number or interprets a gateway configuration's options itself.
- **`DiagnoserInterface`** (service `Diagnoser`, args `GatewayChecksInterface`, `LatestOrderNumberProviderInterface`):
  `diagnose(GatewayConfiguration, bool $live = false): list<Finding>`. An unusable configuration is diagnosed, not
  thrown; errors the gateway checks let through still propagate.
- **`Finding`** (value): `kind` (`FindingKind`), `outcome` (`FindingOutcome`: `Passed`, `Failed`, `Warning`: a check
  that was skipped or proved nothing, or a setting that works but surprises), `text` (English, for the console and
  logs) and the data a caller words it from in another language: `option` (a rejected option's current name),
  `orderId` and `orderNumber`, `agreementId`. A gateway check's verdict becomes one finding with its note: passed →
  passed, failed → failed (its reason), undetermined → a warning (what couldn't be found out, then its reason).
- **The findings, in order:**
  1. An unreadable configuration (`isUnreadable()`): one failed finding (`UnusableGatewayConfiguration`'s message),
     then the skipped-checks warning, and nothing else.
  2. One failed finding per option payum-quickpay rejects (`getViolations()`, its English reason as the text).
  3. The stored-option warnings, for any readable configuration: a deprecated option (`usesDeprecatedOptions()`: re-save
     the payment method) and an unset capture mode (`isCaptureModeSet()`: checkout captures immediately).
  4. The order id, whenever `orderPrefix()` isn't null (none when the library rejects the order prefix itself, whose
     violation is the failure): `OrderId::of()` of the prefix and the latest order number, read on every `diagnose()`,
     or the stand-in (`STAND_IN_ORDER_NUMBER`) while there is no order; `InvalidOrderId` → failed, saying whose number
     it is. An empty prefix that gives a valid order id adds a passed reminder that order numbers must be unique on the
     Quickpay account. There is no cross-gateway prefix check: within one store a shared prefix only means the same
     order id for the same order, which the library's pick-up handles.
  5. An unusable configuration ends with the warning that its checks against Quickpay were skipped (their errors would
     only follow from the configuration's).
  6. The api key (`apiKey()`).
  7. The agreement: no agreement id → passed (Quickpay uses the account's default Payment Window agreement), whatever
     the api key's verdict and without asking; an id and an api key that didn't pass → a skipped warning; otherwise
     `agreement()`.
  8. With `$live` only, the payment link permission (`paymentLinkPermission()`, which leaves a test payment on the
     account): a skipped warning when the api key didn't pass.
- `tests/Unit/Diagnosis/DiagnoserTest` owns these rules (order, gating, wording, data); the doctor's and save
  validation's tests cover only how they show the findings.

### Reconciling payments (`src/Reconciliation/`)
Read `GLOSSARY.md` (Sylius payment, Quickpay payment, Callback, Reconcile, Status check; use these terms in code,
docs and output, not "sync" or "notify") and `docs/adr/0001-sylius-applies-payment-transitions.md` first. The rule
from the ADR: **Sylius' `UpdatePaymentStateExtension` is the only thing that applies a payment transition.** It is
registered on every Payum gateway and, after a top-level `GetStatusInterface` or `Notify` request whose first model
is a Sylius payment, runs Sylius' `GetStatus` and applies the transition to the state Sylius maps the status to;
Payum's `StorageExtension` then flushes the entity manager. The plugin never calls `apply` on the payment graph: it
triggers the extension and reports what changed. So never run a status request or `Notify` on a Sylius payment
outside this module (a guard doing so inside a transition applied the transition again from within itself).

`PaymentReconcilerInterface` (service `PaymentReconciler`, args `payum`, `sylius_abstraction.state_machine`,
`lock.setono_sylius_quickpay.factory`, `doctrine`, `GatewayConfigurationProviderInterface`,
`QuickpayPaymentIdProviderInterface`; `LoggerAwareInterface` via `setLogger()`) has three operations. Each refuses a
payment whose method has no Quickpay gateway configuration (Payum's `InvalidArgumentException`, before anything is
locked or read): it is another gateway's, say one the customer switched to bank transfer. The gateway is
`forPayment()->gatewayName`.
- **`checkStatus()`, the status check** → `StatusCheck` (`targetState`: the Sylius payment state Sylius' `GetStatus`
  maps the Quickpay payment's status to, e.g. `completed`, `processing`, `unknown` — a Sylius state, never call it
  a Quickpay status; `transition`: what the extension would apply,
  via the state machine abstraction's `getTransitionToState()`, null when the state matches or the status is
  unknown). It runs `GetStatus` on a **copy of the payment's details** (`new ArrayObject($payment->getDetails())`),
  so the extension never fires and nothing is persisted, not even refreshed details. One `GET /payments/{id}`.
- **`reconcile()`, reconcile on demand** and **`reconcileFromCallback()`, reconcile from a callback** →
  `ReconcileResult` (`outcome`: `ReconcileOutcome` `Transitioned`/`Unchanged`/`Skipped`, `stateBefore`,
  `stateAfter`, `targetState`, null only when skipped). `Unchanged` means no state change, not nothing written: the
  details the status read refreshed (e.g. Quickpay's `balance`) are still persisted. Both run the same private
  sequence, `reconcileWith()`: take the payment's lock (key `setono_sylius_quickpay_payment_<idOf()>`, TTL
  60s, not auto-released, non-blocking: held → `Skipped`, nothing read or written; a lock store error is logged and the
  payment is reconciled unguarded) → reload the payment and its order (`refresh()`; a payment the entity manager no
  longer manages is loaded afresh with `find()`), so state committed before the lock was taken is seen → begin a
  transaction on the entity manager's connection → run one top-level request on the Sylius payment (the extension
  applies at most one transition, Payum's storage flushes inside the transaction) → commit → release the lock in a
  `finally` (release errors are logged, never thrown) → compare the states. Errors propagate to the caller, and **a
  failed reconcile saves nothing**: Payum's `StorageExtension` flushes after a failed request too (e.g. a
  state-machine callback that threw halfway through the transition, the payment and its order already moved on), so
  on any error the module rolls the transaction back, clears the entity manager (dropping the half-applied changes it
  holds in memory) and rethrows the request's own error. That is all the recovery there is, on purpose: a failed
  flush (a database error) closes the entity manager, and the module doesn't reset it, so every later reconcile in
  that process errors too. That only matters to the reconcile command, which then reports the rest of its run as
  errored; nothing half-applied is saved and the next run reconciles them. A callback handles one payment per
  request.
  - On demand, the request is Sylius' `GetStatus` on the Sylius payment.
  - From a callback, it is Payum's `Notify` on a **copy of the details** first: the **library's** `NotifyAction`
    validates the `QuickPay-Checksum-Sha256` HMAC of the request being handled (the request stack's main request,
    read through Payum's `GetHttpRequest`, so call it while handling the callback) against the gateway
    `private_key`, then `ConfirmPayment` refreshes the details from Quickpay. The confirmed details are set on the
    Sylius payment and `GetStatus` runs on it as the top-level request. Never run `Notify` on the Sylius payment
    itself: the library rejects a forged callback with an `HttpResponse` reply, and Payum still runs the extension's
    post-execute for a reply (only an exception stops it), so a forged callback would reconcile the payment and
    persist it before its 400 (recorded in ADR 0001's consequences).
- The lock comes from the named `framework.lock` resource `setono_sylius_quickpay` that
  `SetonoSyliusQuickpayExtension::prepend()` registers (default `flock`; service
  `lock.setono_sylius_quickpay.factory`; the README shows the multi-server override — apps redefine the resource,
  since framework.lock resources replace rather than merge). Callbacks and the reconcile command take the same
  per-payment lock, so they never reconcile a payment at the same time. A reconcile run's run lock comes from the
  same resource (*Pending payments* below).

### Pending payments (`src/Reconciliation/PendingPayments*`)
Read `GLOSSARY.md` (Pending payment) and `docs/adr/0005-the-reconcile-command-reads-quickpays-changes.md` first. The
rule from the ADR: **a reconcile run reconciles the pending payments Quickpay changed since the previous run**, plus
the ones an earlier run couldn't reconcile; a payment Quickpay hasn't changed costs no request. Selection lives in
this module; keep budgets (`--limit`), reconciling every pending payment every run and watermarks held back for a
failed payment out of it (the ADR says why).

`PendingPaymentsInterface` (service `PendingPayments`, args `GatewayConfigurationProviderInterface`,
`QuickpayClientProviderInterface`, the cache pool `setono_sylius_quickpay.reconcile`,
`lock.setono_sylius_quickpay.factory`, `doctrine`, `%sylius.model.payment.class%`, then `$pageSize` = 100;
logger-aware via `setLogger()`) has one operation,
`start(\DateTimeImmutable $lookbackFrom, bool $full, bool $dryRun): PendingPaymentsRun`. The run lock, accounts,
windows and listing happen in `start()`; matching runs lazily as the run is iterated.
- **Run lock.** A run that writes (not a dry run) takes a non-blocking lock from `lock.setono_sylius_quickpay.factory`
  first: key `PendingPayments::RUN_LOCK_KEY` (`setono_sylius_quickpay_reconcile_run`, apart from the per-payment keys),
  TTL 300 s, not auto-released. Held → `AnotherRunIsReconciling`, nothing listed; a lock store error on acquire
  propagates. It is refreshed after each list page and before each payment is yielded (a refresh error propagates,
  ending the run unfinished), and released by `finish()` or `release()`, or by `start()` itself when it throws. A
  release error is logged as a warning, never thrown: the lock expires with its TTL. A dry run takes no lock, so it
  runs alongside a run that writes.
- **Accounts and windows.** The accounts are the module's `accounts()`; each unusable configuration is a
  `ListingFailure` before any request, and an account's watermark is kept under its `key`. Each account gets an `AccountWindow` (`gatewayNames`, `changedSince`,
  `reason`, a `WindowReason`): its watermark (`SinceLastRun`), or `$lookbackFrom` when there is none (`NoEarlierRun`),
  it is older than `$lookbackFrom` (`LastRunTooLongAgo`, clamped) or `$full` is set (`Full`).
- **Listing.** Per account, on `forGatewayConfiguration()` of its first gateway configuration, page after page
  (`getPage()`, until a page short of the page size, as the SDK's `paginate()` does, so the run lock is refreshed
  after each) of `PaymentsQuery(minTime: changedSince, sortBy: 'id', sortDir: 'asc', extra: ['timestamp' =>
  'updated_at'], pageSize: 100)` (`LIST_PAGE_SIZE`; Quickpay accepts 100, verified live, and rejects
  `sort_by=updated_at`), every page read before the first payment is yielded. A `QuickpayException` makes the
  account a `ListingFailure` (its gateway names, the message); the others are listed. An account's gateway
  configurations are usable, so building its client can't fail.
- **Matching.** The pending payments are read in pages of `$pageSize` after the last id read (so payments the
  run moves on don't shift the pages), with the factory-name DQL join, states new and processing (stuck) first, then
  authorized, each oldest first by id, and the Quickpay payment id module's `has()` in PHP. The entity manager is
  cleared between pages: the reconciler loads a payment it no longer manages afresh. A payment is yielded once, when
  its `tryIdOf()` was listed or it is on the retry list. The match is by Quickpay payment id, so no order prefix is
  involved; an id that can't be read never matches (it is only reconciled from the retry list, where the reconciler's
  error counts it as errored). `QuickpayPaymentIdProviderInterface` is the arg before `$pageSize`.
- **The run**, `PendingPaymentsRun` (iterate it once): `windows()`, `failedGateways()`, `retryListSize()` (the size
  of the retry list it started with), `failingSince($payment)` (when a payment on that list first failed, else null),
  `retryLater($payment)` (for a payment that errored or was skipped; it keeps the time it first failed), `finish()`
  and `release()` (ends a run without storing anything, e.g. one abandoned on an error; a no-op once finished or
  released; the command calls it in a `finally`).
- **`finish(): bool`** stores nothing on a dry run, nor after `release()`. Otherwise each listed account's watermark
  becomes the run's start minus 5 minutes (`CLOCK_SKEW_MARGIN`, for Quickpay's clock and the store's out of step),
  whatever became of its payments; an account that failed to list keeps its old one; the retry list becomes exactly
  the payments passed to `retryLater()`, so one yielded and not retried, or no longer pending, leaves it. Then it
  releases the run lock. It returns false when the cache refused to save (`CacheItemPoolInterface::save()`): the
  previous state stays, and since its watermarks are older, the next run lists again what this one listed. True
  otherwise, also on a dry run.
- **Storage**: the PSR-6 pool `setono_sylius_quickpay.reconcile`, prepended by
  `SetonoSyliusQuickpayExtension::prepend()` with adapter `cache.app` (apps override it under the same name; the README
  advises a persistent adapter). One item, `run_state` (`STATE_KEY`), read once in `start()` and written once in
  `finish()`, so a cache that loses it loses everything together: `watermarks` (the first 32 hex digits of each api
  key's sha256 → a `\DateTimeImmutable`; the api key itself is never stored; an account not listed this run keeps its
  entry) and `retry_list` (Sylius payment id → the `\DateTimeImmutable` it first failed). A missing or unreadable item
  is no watermark and an empty list; losing it costs one fallback run (ADR 0005).
- `tests/Functional/Reconciliation/PendingPaymentsTest` tests it against the test database and the scripted Quickpay,
  reading the pool back from the container (or giving the module a `RefusingArrayAdapter`, or a lock factory whose
  store records each acquire, refresh and release against the requests sent).

### Callbacks
Callbacks arrive on two endpoints, which behave identically for the same callback
(`tests/Functional/Controller/CallbackEndpointsTest` runs its callback scenarios against both). Both call
`reconcileFromCallback()` and answer 204 when the payment was reconciled, and 409 Conflict with an empty body when it
was skipped because its lock is held (`ReconcileOutcome::Skipped`). A skipped callback isn't always a duplicate: it can
report an operation newer than the lock's holder read (the authorize and capture callbacks of the capture mode
"immediately" arrive moments apart), so Quickpay must retry it, and the retry reconciles from a fresh read; a retried
duplicate changes nothing. 409, not a 5xx, so a routine race doesn't trip a store's error monitoring. Errors
propagate to an error response (a forged callback → Payum's reply listener turns the `HttpResponse` into a 400,
anything else a 500), so Quickpay retries, and since a failed reconcile saves nothing, the retry finds the payment as
it was. The lock is taken before the HMAC is checked (the check is the `Notify` inside the sequence), so a forged
callback arriving while the payment's lock is held is answered 409 too and runs nothing: nothing is read or changed.
- `src/Controller/PayumNotifyController.php` **decorates Payum's notify controller** (service
  `Payum\Bundle\PayumBundle\Controller\NotifyController`, route `payum_notify_do` → `/payment/notify/{payum_token}`;
  args `.inner`, `payum`, `PaymentReconcilerInterface`, `GatewayConfigurationProviderInterface`; logger-aware via
  `setLogger()`): the per-payment `callback_url` the library mints on payment link creation, which Quickpay normally
  calls. It verifies the token as Payum does (Payum's `HttpRequestVerifier`), and when the token's gateway is a
  Quickpay gateway (the module's `forGatewayName()` finds its gateway configuration) it resolves the Sylius payment
  from the token's details through Payum's storage (404 if gone) and reconciles it from the callback. When that
  payment's method is no longer a Quickpay gateway's (`forPayment()` null: the customer switched to bank transfer, then
  paid in a still-open payment window), it answers 204 and logs a warning naming the Sylius payment, its payment
  method's code and the Quickpay payment id the callback's body names; nothing is reconciled and the checksum isn't
  checked. A Quickpay token must **never** fall through to Payum's controller: that runs
  `Notify` on the Sylius payment without the lock, and a forged callback would be applied and persisted before its
  400. Every other token, and Payum's token-less `doUnsafeAction`, is delegated to Payum's controller untouched.
- `src/Controller/NotifyAction.php` is the plugin's **shared endpoint** (route `setono_sylius_quickpay_notify` →
  `POST /payment/quickpay/notify`, in `src/Resources/config/routes/global.yaml`), the account-wide callback url for
  operations made outside the store. It only handles callbacks whose `QuickPay-Resource-Type` header is `Payment`.
  Its candidate Sylius order numbers are payum-quickpay's `OrderId::numberIn()` of the incoming `order_id` under the
  order prefix of **each Quickpay gateway configuration** (the module's `all()`, each read through `options()`, so a
  prefix stored as a number counts too), then the raw `order_id`, without duplicates. It tries them in that order: the
  order with that number, then the last of its payments whose `tryIdOf()` is the callback's id (the Quickpay payment id
  module, arg 3; a payment switched to another method never matches); the first candidate whose
  order holds the callback's Quickpay payment wins (one prefix can start another's order id, `qp` and `qp_`), and that
  payment is reconciled from the callback. When none does (a payment made under an order prefix since changed, or
  another environment's), it answers 204 and logs a warning with `quickpayPaymentId` and `orderId` (logger-aware via
  `setLogger()`): retrying can't help. While any stored Quickpay gateway configuration is unusable,
  `UnusableGatewayConfiguration` propagates and every callback on it is answered 500 (the order might be that
  gateway's), so Quickpay retries; the reconcile command is the backstop. There is no matching by Quickpay payment id
  without the order number (ADR 0006).

`Controller/Admin/PaymentOperationsAction` (route `setono_sylius_quickpay_admin_payment_operations`,
`GET /admin/quickpay/payments/{id}/operations`) renders the live Quickpay operation history for the
admin order view. The panel itself is a `sylius_ui` block prepended onto
`sylius.admin.order.show.payment_content` (guarded by `hasExtension('sylius_ui')`): a placeholder that
fetches the route after page load, so the order page never blocks on Quickpay; failures render an
inline retry notice (HTTP 502). The placeholder is rendered only when `setono_sylius_quickpay_has_quickpay_payment(payment)`
(the Quickpay payment id module's `has()`) is true, and its script shows the translated `load_failed` notice with a
retry for any answer that is neither OK nor the 502 notice, so an error page never lands in the panel. The controller
(args `sylius.repository.payment`, `QuickpayClientProviderInterface`, `twig`, `GatewayConfigurationProviderInterface`;
logger-aware via `setLogger()`) reads the payment through the client provider's `quickpayPaymentOf()`: null
(not a Quickpay payment, or no Quickpay payment id) → 404; any error (Quickpay, an unusable gateway configuration, an
id payum-quickpay can't read) → the inline notice, 502, and a warning log with `paymentId`, `gatewayName`
(`forPayment()?->gatewayName`) and the error under `exception`. Each operation row shows its **callback outcome**
(`GLOSSARY.md`), which the template reads from the SDK's `Operation` in that same `GET /payments/{id}`, as it reads
the status code: `callbackSuccess` null → not sent; otherwise a green tick or red cross label (Quickpay's judgment)
around `callbackResponseCode`, or "no answer" when that is null, then `callbackAt`. The url (`callbackUrl`) is the
cell's tooltip once the callback was sent, and a translated hint lists the codes the callback endpoints answer with.
Nothing is stored. The SDK maps these fields strictly, like every typed field: a value of another type fails the whole
read, so the panel shows its inline notice. `tests/Functional/Controller/Admin/PaymentOperationsPanelTest`
requests the route as a logged-in administrator (a `TestBrowserToken` stored in a session, as Symfony's test browser
does; browser-kit isn't installed), reads each row's callback cell with ext-dom's `DOMXPath` (dom-crawler isn't
installed either), and renders the template with the container's Twig to check when the placeholder is there.

`Command/DoctorCommand` (`setono:sylius-quickpay:doctor`; args `DiagnoserInterface`,
`GatewayConfigurationProviderInterface`, `router`) machine-checks the README's Troubleshooting section. It prints, in
order: the notify route registration (✔, or ✖ failing the run); when no Quickpay gateway is configured, a warning and
nothing else; otherwise, once per run, a warning in place of a private key check (nothing proves the key is the
account's: Quickpay's `GET /account/private-key` answers 401 to an api user without that permission, verified live, and a
sign-then-verify round trip can't fail; only a callback's checksum proves it, so the warning points to the callback
outcome, 400 in the operations panel) and, without `--live`, the hint to run with `--live`; then a section per gateway
configuration from the module's `all()` with its diagnosis (`diagnose($configuration, $live)`, *Gateway configuration
diagnosis* above): passed ✔, failed ✖ (counted), warning !. Non-zero exit on any failed finding or a missing notify
route; warnings don't fail. Its output is English console text, like the other commands', so it has no translations.

`Command/ReconcilePaymentsCommand` (`setono:sylius-quickpay:reconcile-payments`; args `PendingPaymentsInterface`,
`PaymentReconcilerInterface`, `QuickpayClientProviderInterface`, `GatewayConfigurationProviderInterface`) is the
backstop for callbacks that never arrive. It starts a run of the pending payments module (*Pending payments* above)
and reconciles each payment it yields through `PaymentReconcilerInterface::reconcile()` (*Reconciling payments*
above); selection, windows, watermarks, the run lock and the status → transition mapping all live elsewhere.
- **Options.** `--since` (default `7 days`, parsed as `-<period>` into the run's `$lookbackFrom`; unparseable →
  `INVALID`) is the fallback lookback, and the fraud report's period. `--full` ignores the watermarks, and only goes
  with reconciling: given with `--fraud-suspected` → `INVALID` (`--full only applies to reconciling: …`). `--limit` has
  no default and only goes with `--fraud-suspected`; given to a reconciling run → `INVALID` (`--limit only applies
  to --fraud-suspected: …`). `--fraud-suspected` never starts a run of the module.
- **Run lock.** The module takes it in `start()` (*Pending payments* above). The command catches
  `AnotherRunIsReconciling` → `Another run is reconciling payments; skipped.`, exit 0, and calls the run's `release()`
  in a `finally`, so a run that ends on an error stores nothing and doesn't keep the next one waiting.
- **Output.** Per window, by its `WindowReason`: `Gateway(s) "<name>", …: the payments Quickpay changed since
  <Y-m-d H:i> (since the last run)`, or `(no earlier run: the last <period>)`, or `(the last run was more than
  <period> ago: the last <period>)`, or `(--full: the last <period>)`. Then `N payment(s) to retry` when
  the retry list isn't empty, and a warning per failed gateway, `Gateway(s) …: could not list the payments Quickpay
  changed: <message>`. A changed payment prints `Payment N: "<before>" -> "<after>" (Quickpay → "<target state>")`, a
  skipped one `Payment N: skipped, a callback is reconciling it` (only a callback can hold a payment's lock while a
  run writes: the run lock keeps other runs out, and a dry run's status check takes no payment lock), and the summary is
  `N checked, N transitioned, N unchanged, N skipped, N errored` (unchanged = no state change; its refreshed details
  are still saved).
- **Errors.** Each payment is persisted by its own reconcile (no end-of-loop flush). The command catches any
  `\Exception` per payment (Quickpay, Payum, a failing state-machine callback, a failed flush), counts it as errored,
  prints it as a warning (`… (failing since <Y-m-d H:i>)` for a payment from the retry list) and goes on: the module
  saved nothing of it. An errored or skipped payment is passed to `retryLater()`, and `finish()` runs before the summary.
  After a failed flush the entity manager stays closed, so the rest of that run errors as well (accepted: nothing is
  saved half-applied, they are all retried, and the next run, a new process, reconciles them). When `finish()` returns
  false, a warning: `Could not save the reconcile state; the next run lists the changes since the previous one
  again.` Non-zero exit when a payment errored, a gateway failed to list or the state couldn't be saved.
- `--dry-run` uses the status check (`checkStatus()`) instead and writes nothing, printing the transition that would
  be applied; its run's `finish()` stores nothing either.
- `tests/Functional/Command/ReconcilePaymentsCommandTest` runs the command against the test database and the scripted
  Quickpay; the unit test only covers option parsing and the fraud report.

Doctrine access in `PaymentReconciler` and `PendingPayments` goes through `setono/doctrine-orm-trait`'s `ORMTrait`
(inject `ManagerRegistry`, call `$this->getManager(...)`) rather than injecting an entity manager.

### State machine integration
Both Sylius 1.14 state machine adapters forward the `complete`, `refund`, and `cancel` transitions to
`StateMachine/PaymentProcessor`: `SetonoSyliusQuickpayExtension::prepend()` registers a
`winzou_state_machine` **before** callback (guarded by `hasExtension('winzou_state_machine')`), and
`StateMachine/WorkflowSubscriber` listens on the `workflow.sylius_payment.transition.*` events for the
`symfony_workflow` adapter — the parity point of the winzou `before` callback (both fire while the
transition is applied, so an exception aborts it identically). Only the adapter actually applying a
transition dispatches its events, so the dual registration never double-processes. The processor
implements `PaymentProcessorInterface` and is `LoggerAwareInterface` (wired via a `setLogger()` call with
`on-invalid="ignore"`). It translates each transition into the corresponding Payum request
(`Capture`/`Refund`/`Cancel`) against the gateway, but only when the operation is switched on and the payment has a
Quickpay payment (the Quickpay payment id module's `has()`: its method has a Quickpay gateway configuration and its
details an id; the gateway is `forPayment()->gatewayName`). A switched-off operation returns first: no gateway is
built and no status checked, so not even an unusable gateway configuration stops its transition. A payment without a
Quickpay payment, one switched to bank transfer after the Quickpay window was opened included, is left alone: nothing
is built, read or sent, and its transition proceeds. Each operation is guarded with the status check
(`PaymentReconcilerInterface::checkStatus()`, the processor's 2nd constructor argument; never a status request on the
Sylius payment, which would make Sylius' extension apply the transition again from inside the one being applied),
skipping operations that already happened at Quickpay, and builds the gateway only after it. `complete` runs, in
order: the status check (target state `completed` → skip); any other target state but `authorized` → throw
`StateMachine\NoAuthorizationToCapture` (carries the Sylius payment, its Quickpay payment id and the target state),
aborting the transition with nothing else sent to Quickpay (a `Capture` without an authorization makes Sylius'
capture action create a payment link: a token-less Convert for a never-paid payment, a replaced link for a declined
one); the opt-in fraud guard (below); `Capture`. An unusable gateway configuration is the error of the operation that
needs it (building its gateway throws the plugin's `UnusableGatewayConfiguration`, `QuickpayGatewayTest` pins that):
capture and refund propagate it and abort the transition. `cancel` aborts only where the status check shows Quickpay
holds money, and runs, in order: the status check, whose failure (`Payum\Core\Exception\ExceptionInterface`, the
SDK's `Setono\Quickpay\Exception\QuickpayException` or `UnusableGatewayConfiguration`) is logged and the transition
proceeds, so cancelling an order never depends on Quickpay being reachable; target state `cancelled` → skip; target
state `completed` (captured money, a partly refunded payment included) → throw
`StateMachine\QuickpayHoldsCapturedMoney` (carries the Sylius payment and its Quickpay payment id; its message says to
reconcile, then refund), aborting the transition with nothing else sent to Quickpay, since a cancelled Sylius payment
can't be refunded; `Cancel`, where payum-quickpay's `OperationPendingException` (a capture, refund or cancel in
flight; the library refuses before it sends the cancel) is rethrown and aborts the transition, and any other Payum or
SDK error (never authorized, expired, already refunded) is logged and the transition proceeds. Neither aborting
exception may be a `StateMachineExecutionException`: Sylius' `UnpaidOrdersStateUpdater` catches that and flushes its
batch, and under winzou the order is already cancelled in memory when its payment's cancel runs; so
`sylius:cancel-unpaid-orders` ends its whole run at such an order, saving nothing of its batch, until the payment is
reconciled (accepted and documented in the README's *Troubleshooting*; `PaymentProcessorTest` runs the real
updater). Operations execute with the Sylius payment through Sylius' Payum bridge, so
gateway-updated details persist (`Capture`/`Refund`/`Cancel` aren't status requests, so the extension leaves them
alone); an unqualified `Refund` refunds the remaining `balance` the library's `RefundAction` fetches from Quickpay
itself (every library action that fetches the payment also writes `balance` into the details). Each operation can be turned off via the plugin config
`operations.capture` / `operations.refund` / `operations.cancel` (defined in `DependencyInjection/Configuration.php`,
passed to the processor as container parameters). An opt-in `fraud.block_capture` flag makes the processor consult
`Fraud/FraudChecker` (reads the payment through the client provider's `quickpayPaymentOf()` and its
`metadata.fraud_suspected`; null → no fraud, and it fails open, with a warning log, on any error, an unusable gateway
configuration included) before the automatic capture and skip it with a warning when fraud is suspected — the
transition itself proceeds. The operation-history admin panel shows a fraud badge from the same metadata, and the
reconcile command has a `--fraud-suspected` report mode that queries each Quickpay account directly
(`PaymentsQuery`, one per account from the module's `accounts()`, on the client provider's `forGatewayConfiguration()`
of the account's `gatewayConfiguration()`), transitioning nothing. Quickpay lists an account's payments together and
can't say which payment method took one, so each row is labelled with the account's gateway names (column
`Gateways`), and a payment is reported once however many gateways share the api key. An unusable gateway
configuration (printed first, whatever the limit) and an account that can't be queried each print a warning naming
the gateway(s) (`Gateway(s) "…": <message>`) and fail the run. Without `--limit` it reports every flagged payment;
`--limit` caps the payments reported across accounts: once reached, the accounts after it aren't queried, and the
report says it stopped and names their gateways (or says it may be incomplete); reaching the limit doesn't fail the
run.

### Payment link (admin)
`PaymentLink/PaymentLinkProvider` returns Sylius' `sylius_shop_order_pay` url (built for the order's channel
hostname, like Sylius' `sylius_channel_url`; `%sylius.unsecured_urls%` picks the scheme) for a Quickpay payment
(its method has a Quickpay gateway configuration: the module's `forPayment()`) that is the order's last payment in state `new` on a non-cancelled order — null otherwise, also when the shop
route is absent (headless). It is deliberately *not* a raw Quickpay window url: opening it mints a fresh Payum
token and runs the normal Convert → payment-window flow, so nothing happens at Quickpay until the customer
clicks and a payment without a `quickpayPaymentId` works too. Exposed to Twig as
`setono_sylius_quickpay_payment_link(payment)` (on `Twig/PaymentExtension` + `PaymentRuntime`, the plugin's single
Twig extension/runtime pair); `admin/order/show/payment/_quickpay.html.twig` renders the
copy-able link plus a send link shaped like Sylius' resend-order-confirmation-email button (a GET carrying
`_csrf_token`, token id = payment id) to `Controller/Admin/SendPaymentLinkAction`, which reads the flash bag via
Sylius' `FlashBagProvider`, sends through `Mailer/PaymentLinkEmailManager` (the Sylius
email-manager pattern; code `Mailer\Emails::PAYMENT_LINK`, prepended into `sylius_mailer` with
`email/payment_link.html.twig`) in the order's locale and flashes in the `flashes` translation domain
(`Resources/translations/flashes.*.yaml`). The Twig functions (this one, the payment method logos and
`setono_sylius_quickpay_has_quickpay_payment`) are covered by the `Twig\Test\IntegrationTestCase`
subclass `tests/Unit/Twig/PaymentExtensionTest` with `.test` fixtures in `tests/Unit/Twig/Fixtures/` (implement both `getFixturesDir()` for Twig < 3.13 and
`getFixturesDirectory()`).

### Checkout presentation
`Checkout/PaymentMethodLogoProvider` turns a Quickpay payment method's gateway `payment_methods` option, normalized by
the gateway configuration module (`forPaymentMethod()`, so one stored as a list gets logos too), into a
list of `PaymentMethodLogo` value objects (token, label, `asset()` path or null) — parsing Quickpay's token
grammar (`!` exclusions, `3d-` prefix, `-dk`/`-debet` variants collapsing onto the brand, `creditcard`
expanding to the configured `checkout.creditcard_brands`) and applying the `checkout.payment_method_logos`
config overrides (path adds/overrides, null hides). It is logger-aware (`setLogger()` call, like the other
services): an unusable gateway configuration shows no logos and logs a warning, so the checkout page keeps working.
Exposed to Twig as `setono_sylius_quickpay_payment_method_logos(method)` (on `Twig/PaymentExtension` + `PaymentRuntime`, the plugin's
single Twig extension/runtime pair; `phpstan.neon` ignores the one error Twig < 3.9's `callable|null` docblock raises
for the `[Runtime::class, 'method']` form on the lowest-deps job) and
rendered by `shop/checkout/select_payment/_payment_method_logos.html.twig`, a `sylius_ui` block prepended on
`sylius.shop.checkout.select_payment.choice_item_content`. The SVGs in
`Resources/public/images/payment-methods/` are Shopify's MIT-licensed payment_icons (attribution README
in that folder) and need `assets:install` in the host app.

`Checkout/DeclinedAttemptFlashSubscriber` (an event subscriber; args `payum`, `QuickpayClientProviderInterface`,
`QuickpayPaymentIdProviderInterface`; logger-aware via `setLogger()`) tells a customer who leaves the payment window
after a **declined attempt** (`GLOSSARY.md`) that their payment was declined. payum-quickpay reports a declined
attempt as new (Quickpay keeps the payment open and the window takes another try on it), so Sylius leaves the
payment new; Quickpay sends the customer to its cancel url, Sylius' after-pay page (route
`sylius_shop_order_after_pay`), which adds no flash for a new payment and redirects to the order with its Pay button.
On that route's main request, `kernel.controller` reads the payment the Payum token names (verifying the token as
Sylius does, without invalidating it, since Sylius' `PayumController` invalidates it and is `final`, so it isn't
decorated); `kernel.response`, once Sylius' page has read the status, reads the Quickpay payment through
`quickpayPaymentOf()` only when the payment is still new, and adds the `error` flash `DeclinedAttemptFlashSubscriber::MESSAGE`
(`setono_sylius_quickpay.payment_declined`, `flashes` domain, 16 locales) when Quickpay's state is `rejected`. A
window cancelled without an attempt stays `initial`: no flash. Any error of that read (`\Throwable`, as in the fraud
check) is a warning with `paymentId`, `quickpayPaymentId` (`tryIdOf()`) and `exception`, and no flash: the return
never fails because of it. Sylius' after-pay page itself reads the Quickpay payment twice (its status request, then
its payment-state extension's), so a declined return costs three reads. `tests/Functional/Checkout/DeclinedAttemptFlashSubscriberTest`
requests the route with a Payum token minted as Sylius does.

### Gateway config & language
- `Form/Type/GatewayConfigurationType` is the admin form for the gateway (tagged
  `sylius.gateway_configuration_type` type `quickpay`). Every field carries a translated `help` text
  (16 locales in `Resources/translations/`). The **capture mode** field is Sylius core's `use_authorize`
  option rendered as a choice (`true` = authorize at checkout, capture on the payment's `complete`
  transition — the default; `false` = Sylius executes `Capture`, Quickpay captures at authorization);
  the deprecated `auto_capture` gateway option is never written. Its `PRE_SET_DATA` listener (`formDataOf()`) shows
  what checkout uses and keeps no value rules or raw config keys of its own (ADR 0002): a new payment method (an empty
  config) shows the defaults with capture mode on completion; otherwise it reads the config through the module
  (`GatewayConfiguration::fromConfig()`): `withoutDeprecatedOptions()` is the form data (current names, `auto_capture`
  folded into `use_authorize`, options without a field such as `language` kept as stored), and each field named after
  a gateway option gets that option's value from `optionsWithRejectedAsStored()`. So a configuration payum-quickpay
  rejects still opens, and fixing one option keeps the others: each accepted option is shown as the library reads it,
  each rejected one as stored where its field holds it unchanged, empty otherwise (`holds()`, decided by the field's
  own type: a string in a text field, an int in an integer field, a bool in a checkbox). A new gateway option starts in
  payum-quickpay, and the plugin only adds its field and its translated save message (below).
  Sylius' admin form theme ignores Symfony's `help_html` option, so the
  `payment_methods` docs link renders through the plugin's own form theme
  (`Resources/views/form/theme.html.twig`, scoped to that field's block prefix and registered by
  `SetonoSyliusQuickpayExtension::prepend()` via `twig.form_themes`). The fields carry no constraints of the
  gateway's rules, which save validation (below) checks, nor any of their own: the order prefix's length is the order
  id check's (*The order id* above).
- **Save validation**: `SetonoSyliusQuickpayExtension::prepend()` prepends
  `sylius_payum.gateway_config.validation_groups.quickpay: [sylius, sylius_quickpay]`, so Sylius'
  `GatewayConfigGroupsGenerator` validates a Quickpay payment method in `sylius_quickpay` too, in the admin form and the
  Admin API alike (the payment method's `Valid` cascade reaches the gateway config; the pattern Sylius' Stripe and
  PayPal gateways use). The plugin's validation mapping (`Resources/config/validation/GatewayConfig.xml`) declares
  `Validator/Constraints/UsableGatewayConfiguration` (class constraint on Sylius' `GatewayConfig`, group
  `sylius_quickpay`): its validator (arg `DiagnoserInterface`) diagnoses the config (*Gateway configuration diagnosis*
  above; never live, so saving leaves no test payment on the account) and turns each failed finding into a violation
  in the admin's language on its field. A rejected option → the plugin's own message saying what the option accepts
  (the constraint's `optionMessages`, keys `setono_sylius_quickpay.gateway_configuration.gateway_option.<option>`) or,
  for an option without one (a later payum-quickpay's), the generic `invalid_gateway_option` naming it, at
  `config[<option>]` (lands on the form field; an option without a field, like `language`, on the config form); an
  unreadable/encrypted config → `unreadable` on `config`; the order id → `order_id.refused` with `{{ order_id }}` and
  `{{ number }}` at `config[order_prefix]`; a refused api key → `config[api_key]`; an agreement Quickpay doesn't find →
  `agreement_id.not_found` at `config[agreement_id]`. A failed finding of another kind (only the live payment link
  check can be one) is a `\LogicException`. When payum-quickpay adds an option, add its message. Every message is a
  `validators` key shipped in all 16 locales (the functional test checks each locale). The admin never sees the
  diagnosis' English: every finding that didn't pass (failed or warning, an undetermined check included) is logged at
  info level with its text, context `gatewayName`, `kind` and, for a rejected option, `option` (`setLogger`). A
  warning never refuses the save. Tested functionally in `tests/Functional/Validator/` (the
  container's validator with the generator's groups) and `tests/Functional/Form/PaymentMethodFormTest` (the real
  payment method form type), and in `tests/Unit/Validator/Constraints/UsableGatewayConfigurationValidatorTest` (the
  diagnoser doubled: the validator's contract with Symfony's validator, a failed finding without a message, no
  logger).
- `FactoryBuilder/QuickpayGatewayFactoryBuilder` injects a guessed UI `language` into the gateway default config at
  build time; `Guesser/LanguageGuesser` derives it from Sylius's locale context (mapping `nb`/`nn` → `no`). It also
  sets the `quickpay.client` gateway option (*Quickpay client and HTTP policy*).

## Conventions specific to this repo

- Runtime config lives in the **gateway configuration stored per payment method** (admin form) — the
  `QUICKPAY_*` env vars only feed the test application's fixtures. The order prefix must be unique per
  project/environment — re-used prefixes cause the Quickpay "order_id already exists" errors documented in the
  README. Its rules are payum-quickpay's `OrderId`'s; never hard-code a length or character set for it.
- The plugin never applies a payment transition (ADR 0001). To bring a Sylius payment in line with Quickpay,
  reconcile it (`PaymentReconcilerInterface`); to read Quickpay's status without side effects, use the status check.
  Don't execute a status request or `Notify` on a Sylius payment anywhere else.
- New Payum behavior = a new class in `src/Action/` tagged `payum.action factory="quickpay"` in `services.xml`,
  supporting only requests no payum-quickpay action supports (the convert: a Sylius payment as the source), so each
  library action stays the only one for its requests (ADR 0004). What Quickpay is told when a payment is created goes
  through the order describer; a part payum-quickpay's `OrderDescription` can't carry yet starts in the library.
  Services are wired explicitly in `services.xml` (no autowiring/autoconfiguration in this bundle).
- `composer.lock` is gitignored — this is a plugin, so no lockfile is committed.
- `PaymentProcessorInterface` is adapter-agnostic (`(PaymentInterface $payment, string $transition)`), fed
  by the winzou callback (which passes `event.getTransition()`) and by `WorkflowSubscriber` under the
  `symfony_workflow` adapter. New transition-driven behavior must be hooked into **both** adapters.

## Agent skills

- When grilling (`/mattpocock-skills:grilling`, `/mattpocock-skills:grill-me`, `/mattpocock-skills:grill-with-docs`, and grilling inside other skills), ask via the `AskUserQuestion` tool instead of as plain chat text. The skills ask in chat on purpose and leave this to the project's CLAUDE.md ([mattpocock/skills: native question tool](https://github.com/mattpocock/skills/blob/main/.out-of-scope/native-question-tool.md)).

### Issue tracker

Issues and specs live in GitHub Issues on `Setono/SyliusQuickpayPlugin`, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels are used as-is (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root, created only when a term or decision gets settled. See `docs/agents/domain.md`.
