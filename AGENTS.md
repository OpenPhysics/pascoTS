# AGENTS.md

This file provides guidance for AI assistants working on the @openphysics/pasco-ble codebase.

## Quick Reference

```bash
npm run build      # TypeScript compilation to dist/
npm run lint       # Biome linter check
npm run lint:fix   # Biome linter with auto-fix
npm run format     # Biome formatter
npm run check      # Type-check only (tsc --noEmit)
npm run test       # Vitest unit tests
npm run clean      # Remove dist/ directory
```

## Project Overview

TypeScript library for PASCO wireless BLE sensors using Web Bluetooth API. See `documentation.md` for architecture details and `README.md` for API reference.

## Code Conventions

### TypeScript Strict Mode

The project uses strict TypeScript configuration with all strict checks enabled. Key settings:
- `noUncheckedIndexedAccess`: Array/object index access returns `T | undefined`
- `exactOptionalPropertyTypes`: Optional properties must be explicit
- `noImplicitOverride`: Override keyword required for inherited methods

### Path Aliases

Use path aliases (with the `.js` extension, per TypeScript's ESM convention) for internal imports:
```typescript
import type { BLEDevice } from '@/types/ble.js';
import { withRetry } from '@/utils/retry.js';
import { PASCOBLEDevice } from '@/device/pasco-ble-device.js';
import { BLEAdapterBase } from '@/ble/ble-adapter.js';
```

Aliases are configured in `tsconfig.json`:
- `@/types/*` → `src/types/*`
- `@/utils/*` → `src/utils/*`
- `@/device/*` → `src/device/*`
- `@/ble/*` → `src/ble/*`

`tsc` does not rewrite these aliases, so `npm run build` runs `scripts/rewrite-aliases.js` afterwards to turn them into relative paths in `dist/`. If any `@/` import survives in `dist/`, the published package breaks in browsers and CDNs (this happened in 0.3.65). Vitest resolves the aliases via `vitest.config.ts`.

### Export Structure

- `src/index.ts`: Public API (stable, user-facing)
- `src/internal.ts`: Internal API (for extension developers, may change)

New utilities go in `internal.ts` unless specifically intended for end users.

## Utility Functions

### Parameter Validation (`src/utils/validation.ts`)

Use validation utilities for consistent error messages:
```typescript
import { validateNumber, validateRange, validateNonEmptyString } from '@/utils/validation.js';

function setSpeed(speed: number): void {
  validateNumber(speed, 'speed');
  validateRange(speed, -100, 100, 'speed');
}
```

### Timeout and Retry (`src/utils/retry.ts`)

```typescript
import { withRetry, withTimeout, TimeoutError } from '@/utils/retry.js';

// Retry with exponential backoff
const result = await withRetry(() => device.connect(), { maxRetries: 3 });

// Timeout wrapper (throws TimeoutError if operation takes too long)
const data = await withTimeout(device.readData('Temperature'), 5000);

// Handle timeout errors
try {
  await withTimeout(longOperation(), 1000);
} catch (error) {
  if (error instanceof TimeoutError) {
    console.log('Operation timed out');
  }
}
```

## Device Class Patterns

### Base Class Helpers

`PASCOBLEDevice` provides protected helpers for subclasses:

```typescript
class MyDevice extends PASCOBLEDevice {
  async doSomething(): Promise<void> {
    this.ensureConnected();  // Throws DeviceNotConnected if disconnected
    await this._delay(100);  // Promise-based delay
  }
}
```

### Event Emitter Debug Mode

`PASCOBLEDevice` extends `TypedEventEmitter`, so the device itself is the emitter:

```typescript
this.setDebugMode(true);  // Logs errors in event handlers
```

## Error Handling

Use the specific error classes from `src/errors.ts` (`InvalidParameter`, `DeviceNotConnected`, `MeasurementNotFound`, ...). The README lists them all.

## Common Pitfalls

1. **Array Index Access**: Always handle `undefined` due to `noUncheckedIndexedAccess`
   ```typescript
   const item = array[0];
   if (item) { /* use item */ }
   ```

2. **Override Modifier**: Add `override` when extending base class methods
   ```typescript
   override async disconnect(): Promise<void> { ... }
   ```

3. **Biome Pre-commit Hook**: Staged files are checked before commit. Run `npm run lint:fix` to fix lint and format issues.

## Testing

Unit tests live in `tests/` and run with Vitest in Node (`npm test`). They cover measurement decoding, binary and math helpers, connection handling (`connectById` and cleanup after failures), protocol responses and timeouts, sensor initialization, and `PascoBot`. BLE-dependent code can be tested without hardware by passing a fake `BLEAdapterBase` to the `PASCOBLEDevice` constructor (see `tests/connect-by-id.test.ts`). Browser-level behavior (the Web Bluetooth picker, real sensor data) still needs manual testing with a physical device.

## Releasing

Use one of the two paths below for a given version. If both run for the same version, the second publish fails because that version already exists on npm.

### Manual publish

```bash
npm version patch   # bumps version, commits, tags
npm publish         # prepublishOnly runs the build (tsc + alias rewrite)
git push --follow-tags
```

Before publishing, confirm `grep -rn "from '@/" dist` finds nothing. npm requires 2FA; if `npm publish` fails with `EOTP`, re-run only `npm publish` rather than `npm version` again.

### Automated publish from a GitHub Release

Push the version bump and tag, then publish a GitHub Release for that tag. This triggers `.github/workflows/release.yml`:

```bash
npm version patch   # bumps version, commits, tags
git push --follow-tags
gh release create "v$(node -p 'require("./package.json").version')" --generate-notes
```

The workflow runs lint, type checking, tests, and the build, then runs `npm publish --provenance --access public` using npm Trusted Publishing. This requires a trusted publisher on npm for this repository's `release.yml` workflow and its `production` environment. If a run fails, re-run the failed jobs rather than `npm version` again.

### After a release

The [pasco-BLE-examples](https://github.com/OpenPhysics/pasco-BLE-examples) importmaps pin an exact version and should be bumped after a release.

## File Organization

Key files to understand:
- `src/device/pasco-ble-device.ts`: Base device class (connection, protocol)
- `src/device/sensor-manager.ts`: Sensor state and operations
- `src/device/measurement-decoder.ts`: Data decoding pipeline
- `src/datasheets.ts`: Sensor definitions (auto-generated, do not edit)
- `src/code-node-device.ts`: Code.Node LED/sound controls
- `src/control-node-device.ts`: Control.Node motor/servo controls
