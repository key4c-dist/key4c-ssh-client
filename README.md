# key4c-ssh-client

## 1. Usage
```bash
% ./key4cSshClient -help
Usage: ./key4cSshClient [Options] <Profile>

Profile: Profile is read by ssh config(optional)

Options:
[CLI Common]
  -k, --publicKey           show public-Key
  -V, --verbose             show verbose debug logs on screen
  -v, --version             show version

[Connect SSH Server]
  -h, --host value          host address (default: "", or $K4C_SSH_HOST)
  --insecure-ignore-host-key
                            skip SSH server host key verification (not recommended)
  -p, --port value          port number (default: "0", or $K4C_SSH_PORT)
  -s, --sftp                connect in SFTP mode
  -u, --user value          user account (default: "", or $K4C_SSH_USER)

[Key4c Config]
  --change-password         change passphrase of an existing encrypted config file
  -c, --config value        configuration file (default: "/home/jihoon_yang/.config/key4c-ssh/config.enc", or $K4C_SSH_CONFIG)
  --encrypt-config          encrypt existing plaintext config file in-place
  --init                    create or reconfigure encrypted config file interactively

[Windows Options]
  -y, --height value        height(y) size (default: "24", or $WINDOWS_HEIGHT)
  -x, --width value         width(x) size (default: "80", or $WINDOWS_WIDTH)
```
