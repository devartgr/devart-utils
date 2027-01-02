# lib_devartai integration guide

This guide is the minimum contract for a DevArt product that uses the shared AI connection library.

## Artifact

- Vendor only the verified built `lib_devartai_v{version}.zip`.
- Do not copy dirty Utils `source/`.
- Record the shipped library version in the product package:

```xml
<libraryversions>
    <library element="devartai" version="1.4.2" />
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

If the new options are absent, completion behaviour stays the same as 1.4.1.

Optional completion fields:

- `web_search`: request provider web search. The call fails closed when the model does not support search, or when the result has no citations.
- `images`: a list of `{bytes, mime}` entries. Filesystem paths are rejected.

## Capabilities, search and images

```php
$client->capabilities();
$client->search($system, $user);
$client->generateImage($prompt, ['model' => $imageModel]);
$client->editImage($prompt, ['bytes' => $bytes, 'mime' => 'image/png'], ['model' => $imageModel]);
$client->imageModels();
```

Search returns `text`, `citations[{title,url}]`, `sources` and `searched`.

Image methods return `bytes` and `mime`. The library does not write files under `images/`.

A custom model without known capabilities keeps text only. Search, vision and image stay closed.

One administrator action counts as one daily-limit unit. Extra provider HTTP requests are written to the call log.

## Missing library

If `lib_devartai` is not installed, disable only the AI function. The rest of the product continues. Do not invent a second provider client.

## Install and uninstall

- A newer library upgrades on install.
- An older package must not downgrade a newer installed library.
- If the installed library version cannot be verified, stop the install or update.
- Package uninstall keeps `libraries/devartai` when another installed DevArt product still needs it.
- If the dependency check fails, stop the uninstall.
- Apply and verify keep-library protection in package preflight. The later uninstall hook cannot veto Joomla.

## Released versions are frozen

One library version means one ZIP.

- A library version is provisional until the DevArt Utils release that ships it is published. Other products must not vendor a provisional version.
- When that release is published, add the version and the SHA-256 of its `lib_devartai_v{version}.zip` to `scripts/lib-devartai-releases.json`. Never change or remove an entry.
- The build fails when a recorded version produces a different ZIP, even if no earlier ZIP is left in `builds/`.
- Any library change after that needs a new library version. The library version does not have to match the suite version.
- Consuming products vendor only a ZIP whose SHA-256 is recorded in that file.

The install guard compares version numbers only, so this rule is what keeps two different libraries from sharing one number.

## Build reuse

A later product or Utils patch may reuse an existing verified `lib_devartai_v{version}.zip` when the version, checksum and contents match. Changed library source without a version bump must fail the build.

## HTTP transport

The library sends requests with the cURL transport only. A host without the PHP cURL extension gets a failed request, because only cURL can stop an oversized response while it downloads.
