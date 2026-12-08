# HostingV1NodeJsStartBuildRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**node_version** | **number** | Node.js version | [default to undefined]
**app_type** | **string** | Node.js application type | [default to undefined]
**root_directory** | **string** | Application root directory (where package.json is located) relative to public_html | [default to undefined]
**output_directory** | **string** | Build output directory relative to the root directory | [default to undefined]
**build_script** | **string** | Build script that will be ran to build the application | [default to undefined]
**entry_file** | **string** | The main entry point file for the application. It can be JavaScript (&#x60;.js&#x60;, &#x60;.mjs&#x60;, &#x60;.cjs&#x60;) or TypeScript (&#x60;.ts&#x60;, &#x60;.mts&#x60;, &#x60;.tsx&#x60;). A TypeScript entry file needs the &#x60;bun&#x60; runtime, because Node.js can\&#39;t reliably run TypeScript. | [optional] [default to undefined]
**package_manager** | **string** | Package manager | [optional] [default to undefined]
**runtime** | **string** | JavaScript runtime that runs the application. Install and build steps still use Node.js. Omit it to keep the runtime stored in the build settings (node when none are stored). Use bun for a TypeScript entry file. | [optional] [default to undefined]
**source_type** | **string** | Where the files come from: &#x60;archive&#x60; (an uploaded archive on the website) or &#x60;git&#x60; (a branch of a repository reachable through a Git installation). | [default to undefined]
**source_options** | [**HostingV1NodeJsStartBuildRequestSourceOptions**](HostingV1NodeJsStartBuildRequestSourceOptions.md) |  | [default to undefined]

## Example

```typescript
import { HostingV1NodeJsStartBuildRequest } from '@hostinger/sdk';

const instance: HostingV1NodeJsStartBuildRequest = {
    node_version,
    app_type,
    root_directory,
    output_directory,
    build_script,
    entry_file,
    package_manager,
    runtime,
    source_type,
    source_options,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
