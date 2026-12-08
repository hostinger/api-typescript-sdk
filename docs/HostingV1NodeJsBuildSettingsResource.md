# HostingV1NodeJsBuildSettingsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**app_type** | **string** | Node.js application type | [default to undefined]
**node_version** | **number** | Node.js version | [default to undefined]
**root_directory** | **string** | Application root directory | [default to undefined]
**output_directory** | **string** | Build output directory | [default to undefined]
**build_script** | **string** | The npm script to run to build the application | [default to undefined]
**entry_file** | **string** | The main entry point file for the application. It can be JavaScript (&#x60;.js&#x60;, &#x60;.mjs&#x60;, &#x60;.cjs&#x60;) or TypeScript (&#x60;.ts&#x60;, &#x60;.mts&#x60;, &#x60;.tsx&#x60;). A TypeScript entry file needs the &#x60;bun&#x60; runtime, because Node.js can\&#39;t reliably run TypeScript. | [default to undefined]
**package_manager** | **string** | Package manager | [default to undefined]
**runtime** | **string** | JavaScript runtime detected for the application | [optional] [default to undefined]
**available_scripts** | **Array&lt;string&gt;** | The scripts configured in the package.json file | [default to undefined]

## Example

```typescript
import { HostingV1NodeJsBuildSettingsResource } from '@hostinger/sdk';

const instance: HostingV1NodeJsBuildSettingsResource = {
    app_type,
    node_version,
    root_directory,
    output_directory,
    build_script,
    entry_file,
    package_manager,
    runtime,
    available_scripts,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
