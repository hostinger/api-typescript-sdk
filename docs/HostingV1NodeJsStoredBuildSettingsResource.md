# HostingV1NodeJsStoredBuildSettingsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**node_version** | **number** | Node.js major version used to build and run the application | [default to undefined]
**app_type** | **string** | Detected or chosen application framework | [default to undefined]
**root_directory** | **string** | Application root directory (where package.json is located) relative to public_html; null means public_html itself | [default to undefined]
**output_directory** | **string** | Build output directory relative to the root directory | [default to undefined]
**build_script** | **string** | The package.json script that builds the application | [default to undefined]
**entry_file** | **string** | The main entry point file for the application. It can be JavaScript (&#x60;.js&#x60;, &#x60;.mjs&#x60;, &#x60;.cjs&#x60;) or TypeScript (&#x60;.ts&#x60;, &#x60;.mts&#x60;, &#x60;.tsx&#x60;). A TypeScript entry file needs the &#x60;bun&#x60; runtime, because Node.js can\&#39;t reliably run TypeScript. | [default to undefined]
**package_manager** | **string** | Package manager used to install dependencies | [default to undefined]
**runtime** | **string** | JavaScript runtime that runs the application, applied on the next build | [optional] [default to undefined]

## Example

```typescript
import { HostingV1NodeJsStoredBuildSettingsResource } from '@hostinger/sdk';

const instance: HostingV1NodeJsStoredBuildSettingsResource = {
    node_version,
    app_type,
    root_directory,
    output_directory,
    build_script,
    entry_file,
    package_manager,
    runtime,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
