# HostingV1NodeJsUpdateBuildSettingsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**node_version** | **number** | Node.js major version | [default to undefined]
**app_type** | **string** | Node.js application framework. Set it explicitly when auto-detection picked the wrong one. | [optional] [default to undefined]
**root_directory** | **string** | Application root directory (where package.json is located) relative to public_html. Omit it, or send \&quot;.\&quot;, for public_html itself. | [optional] [default to undefined]
**output_directory** | **string** | Build output directory relative to the root directory | [optional] [default to undefined]
**build_script** | **string** | The package.json script that builds the application | [optional] [default to undefined]
**entry_file** | **string** | The main entry point file for the application (required for express, fastify, nest, nuxt and hono app types). It can be JavaScript (&#x60;.js&#x60;, &#x60;.mjs&#x60;, &#x60;.cjs&#x60;) or TypeScript (&#x60;.ts&#x60;, &#x60;.mts&#x60;, &#x60;.tsx&#x60;). A TypeScript entry file needs the &#x60;bun&#x60; runtime, because Node.js can\&#39;t reliably run TypeScript. | [optional] [default to undefined]
**package_manager** | **string** | Package manager used to install dependencies | [optional] [default to undefined]
**runtime** | **string** | JavaScript runtime that runs the application. Install and build steps still use Node.js. Omit it to keep the stored value (node for new settings). Use bun for a TypeScript entry file. | [optional] [default to undefined]

## Example

```typescript
import { HostingV1NodeJsUpdateBuildSettingsRequest } from '@hostinger/sdk';

const instance: HostingV1NodeJsUpdateBuildSettingsRequest = {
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
