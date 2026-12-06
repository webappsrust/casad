# Configuration

The current server has no configuration-file loader or generated configuration schema. Its only effective runtime options are the listen address and port:

```bash
casad --address 127.0.0.1 --port 64080
```

The defaults are `127.0.0.1` and port `64080`. Although the binary currently accepts additional option names, configuration directories, service operations, debug mode, and other settings are not implemented. Do not rely on those parsed options to change server behavior.

AI.md Parts 5, 8, and 12 define the required future configuration precedence, directory defaults, secret handling, validation, and reload behavior. This guide will be expanded as those behaviors are implemented and verified.
