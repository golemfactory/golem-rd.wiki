# Golem Remote Procedure Call

## RPC interfaces

An interface common for CLI and RPC might be created in such a way, that it is possible to:
- programmatically create a structured command list with:
    - arguments
    - flags
    - descriptions (docs)
    - subcommands
- generate commands for the Command Line Interface (with docs)
- generate a HTTP API (with optional discoverability)

## Authentication mechanisms

Authentication is required for **remote access**.

1. **Password authentication**

    Requires authentication attempt throttling in order to prevent brute force / dictionary password attacks if used for remote access. 

    Unsuitable for one-shot command line interfaces (e.g. a program call like `golemcli start <task_id> --pass 123`), since it may be saved in shell's history. This issue might be resolved by creating a configuration file, containing a password in plain or encrypted form.

2. **Trusted public keys**

    A client's public key could be added to Golem's trusted key list. This method should be preferred over password authentication. Unsuitable for browser-based interfaces.

3. **Self-signed client certificates**

    A self-signed X509 certificate that can be imported to a browser (known to be problematic). Feasible for web interfaces.


