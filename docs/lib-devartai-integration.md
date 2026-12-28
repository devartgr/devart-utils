# lib_devartai integration guide

This guide is the minimum contract for a DevArt product that uses the shared AI connection library.

## Artifact

- Vendor only the verified built `lib_devartai_v{version}.zip`.
- Do not copy dirty Utils `source/`.
- Record the shipped library version in the product package:

```xml
<libraryversions>
    <library element="devartai" version="1.4.1" />
</libraryversions>
<devartai-consumer>1</devartai-consumer>
```

- Mark every consuming component, module or plugin manifest with `<devartai-consumer>1</devartai-consumer>`.
- Ship `SharedLibraryGuard.php` from the verified library artifact next to the package installer script.
- Load that guard from package `preflight`. Keep or skip the library only through the guard.

## Host adapter

Each product keeps its own:

- enabled or disabled setting
- provider and model
- API key in that product's secure storage
- daily limit
- usage ledger
- ACL for the AI settings function
- model catalog file prefix, for example `com_example_ai_models_`

The host adapter supplies those values to `DevArt\Library\Devartai\AiClientService`. Do not read Utils keys. Do not require DevArt Utils.

Map `LIB_DEVARTAI_*` message keys to the product language keys. The library English and Greek strings are fallbacks only.

## Completion

`complete($system, $user)` requests a JSON object and 8000 tokens by default.

A product that needs plain text can call:

```php
$client->complete($system, $user, [
    'json_object' => false,
    'max_tokens' => 2000,
]);
```

## Missing library

If `lib_devartai` is not installed, disable only the AI function. The rest of the product continues. Do not invent a second provider client.

## Install and uninstall

- A newer library upgrades on install.
- An older package must not downgrade a newer installed library.
- If the installed library version cannot be verified, stop the install or update.
- Package uninstall keeps `libraries/devartai` when another installed DevArt product still needs it.
- If the dependency check fails, stop the uninstall.
- Apply and verify keep-library protection in package preflight. The later uninstall hook cannot veto Joomla.

## Build reuse

A later product or Utils patch may reuse an existing verified `lib_devartai_v{version}.zip` when the version, checksum and contents match. Changed library source without a version bump must fail the build.
