# Upgrade Guide

## 0.3.0

### Every project (0.3.0)

The package now requires PHP `8.4` or newer; `0.2.4` and earlier accept PHP `8.3`. Upgrade PHP before updating the
package:

```bash
composer require ui-awesome/html-contracts:^0.3
```

On PHP `8.3`, the `^0.2` constraint keeps resolving to `0.2.4`.

No interface, method, parameter type or return type changed. Existing implementations and callers need no code changes.
