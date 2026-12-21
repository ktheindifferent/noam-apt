# NoamLinux workstation updates

This signed APT archive serves amd64 NoamLinux workstations based on Debian trixie. The stable suite contains the generic kernel image, matching headers, kernel tracking package and Noam desktop defaults. T2 kernels continue to come from the T2 repository.

On an existing Noam workstation with the private source checkout, run `sudo scripts/subscribe-noam-apt stable`. To enroll without the checkout, first verify the archive signing fingerprint against the copy supplied by your administrator. Then run:

```bash
(
  set -eu
  key=$(mktemp)
  trap 'rm -f "$key"' EXIT
  curl -fsSL https://ktheindifferent.github.io/noam-apt/noam-archive.asc -o "$key"
  test "$(gpg --batch --show-keys --with-colons "$key" | awk -F: '$1=="fpr"{print $10;exit}')" = AEC2DE4EC5B169E551AA3861C42F8BC17AA29715
  sudo install -m644 "$key" /usr/share/keyrings/noam-archive.asc
)
```

After verifying and installing the key, configure the feed and install the two tracking packages:

```bash
echo 'deb [arch=amd64 signed-by=/usr/share/keyrings/noam-archive.asc] https://ktheindifferent.github.io/noam-apt/ stable main' | sudo tee /etc/apt/sources.list.d/noam.list
sudo apt update && sudo apt install noam-kernel-amd64 noam-desktop-defaults
```

Use one Noam source entry per machine. Subsequent releases arrive with `sudo apt update && sudo apt upgrade`. Reboot when ready to activate a new kernel. The candidate suite is for testing on a designated workstation before promotion to stable.
