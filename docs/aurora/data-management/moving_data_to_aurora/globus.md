---
tags:
  - Globus
keywords:
  - transfer
  - endpoint
  - collection
  - DTN
---

# Transferring Files through Globus

## Flare file system
For transfers to/from [Flare](../lustre/flare.md), you may use the Globus collection [`alcf#dtn_flare`](https://app.globus.org/file-manager?origin_id=f39a7a0f-5bfc-46ce-9615-ba9f8592814f&two_pane=false).

## Home file system
Currently, for transfers to/from Aurora `/home`, only Globus Connect Personal is supported. Perform the following steps to transfer data to/from there:

1. On a fresh connection to the login nodes, ensure no proxies are being set (which may require commenting out the proxy settings in the `~/.bashrc` or `~/.bash_profile` files), and execute:

    ```bash
    /soft/tools/proxychains/bin/proxychains4 -f /soft/tools/proxychains/etc/proxychains.conf /soft/tools/globusconnect/globusconnect -setup --no-gui
    ```

2. Paste the link provided by the above command into a browser and follow the instructions to set up a personal endpoint:

    - When requested, input your ALCF username and one-time passcode from your MobilePASS+ or physical hardware token.
    - Select the Allow button.
    - Enter the authentication code generated back into the terminal.
    - Enter a name for the endpoint (e.g., `aurora_login_uan11`).

3. On the same terminal, execute:

    ```bash
    /soft/tools/proxychains/bin/proxychains4 -f /soft/tools/proxychains/etc/proxychains.conf /soft/tools/globusconnect/globusconnect -start &
    ```

    - By default, the command only gives access to your home directory.
    - You can add `-restrict-paths /lus/flare/projects/<project>` to access your project directory.

4. Open the [Globus web app](https://app.globus.org/file-manager?destination_id=05d2c76a-e867-4f67-aa57-76edeb0beda0) and search for the endpoint name defined above. You will now see your home directory (and project directory, if requested) on Aurora and can initiate transfers with other endpoints (e.g., the Eagle file system on Polaris at [`alcf#dtn_eagle`](https://app.globus.org/file-manager?origin_id=05d2c76a-e867-4f67-aa57-76edeb0beda0)).

