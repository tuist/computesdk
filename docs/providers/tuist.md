---
description: >-
  Tuist provider for ComputeSDK - Linux Firecracker microVMs that boot in about a
  second and macOS VMs on Apple silicon with Xcode, with native command streaming,
  file transfer, pause/resume with memory and lifetime extension.
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
---

# Tuist

[Tuist](https://tuist.dev) provider for ComputeSDK - Linux Firecracker microVMs and macOS VMs on Apple silicon with Xcode.

## Installation & Setup

```bash
npm install computesdk @computesdk/tuist
```

Create an account token with the `account:sandboxes:write` scope:

```bash
tuist account tokens create <account-handle> --scopes account:sandboxes:write --name computesdk
```

Add your Tuist credentials to a `.env` file:

```bash
TUIST_TOKEN=tuist_...
TUIST_ACCOUNT_HANDLE=your-account
```

## Usage

```typescript
import { tuist } from '@computesdk/tuist';

const compute = tuist({
  token: process.env.TUIST_TOKEN,
  accountHandle: process.env.TUIST_ACCOUNT_HANDLE,
});

// Create a Linux sandbox
const sandbox = await compute.instances.create({ sizeClass: 'md' });

// Run a command
const result = await sandbox.runCommand('echo "Hello from Tuist!"');
console.log(result.stdout);

// Stream output as it arrives
await sandbox.runCommand('for i in 1 2 3; do echo $i; sleep 1; done', {
  onStdout: (chunk) => process.stdout.write(chunk),
});

// Work with files
await sandbox.filesystem.writeFile('/tmp/hello.txt', 'Hello');
console.log(await sandbox.filesystem.readFile('/tmp/hello.txt'));

// Clean up
await sandbox.destroy();
```

### macOS with Xcode

```typescript
const mac = await compute.instances.create({ platform: 'darwin', xcodeVersion: '26.1.1' });
console.log((await mac.runCommand('xcodebuild -version')).stdout);
await mac.destroy();
```

### Configuration Options

```typescript
interface TuistConfig {
  /** Account token with account:sandboxes:write - defaults to TUIST_TOKEN */
  token?: string;
  /** Account that owns the sandboxes - defaults to TUIST_ACCOUNT_HANDLE */
  accountHandle?: string;
  /** Tuist server - defaults to TUIST_URL, then https://tuist.dev */
  baseUrl?: string;
  /** Platform when create options don't pick one - defaults to 'linux' */
  platform?: 'linux' | 'darwin';
  /** Wait up to ~25 s in the server for a host or a limit to free up. Defaults to false: fail at once so ComputeSDK falls back. */
  waitForCapacity?: boolean;
}
```

## Standard sizes

| `sizeClass` | Linux | macOS |
| --- | --- | --- |
| `md` | 2 vCPU guaranteed / 4096 MiB | unsupported |
| `lg` | 4 vCPU guaranteed / 8192 MiB | unsupported |
| `xl` | 8 vCPU guaranteed / 16384 MiB | 8 vCPU / 16384 MiB |
| `xs`, `sm`, `2xl`, `3xl` | unsupported | unsupported |

Every Linux sandbox boots with 16 vCPUs and bursts into idle cores past its guarantee. Combining `sizeClass` with native `vcpus`, `memoryMb` or `guaranteedVcpus` throws `InstanceSizeError` with code `conflict`.

## Limitations

- `getUrl()` works only on macOS sandboxes and returns a members-only URL: viewers sign in to Tuist. Linux sandboxes have no port URLs yet.
- Non-streaming commands return at most 1 MiB of stdout and stderr each; stream larger output.
- `name` must be unique among the account's sandboxes that aren't deleted; a taken name fails with a `name_taken` error. Only string `metadata` values are kept, as labels.
- `snapshotId` is not supported. macOS sandboxes can boot from a repository prebuild with `repository`.
- `timeout` sets the sandbox lifetime, from 5 minutes to 24 hours (default 2 hours). When it ends the sandbox is paused and archived, keeping its files.
