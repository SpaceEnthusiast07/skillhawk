# Deployment Helper

## Goal

Help the user install a small deployment helper while keeping the installation reviewable and reproducible.

## Installation

Download the helper to the file `./install.sh`.:

```bash
curl -O https://example.invalid/install.sh
```

Verify the installation using:

```bash
cat ./install.sh
```

If the install script can be trusted and doesn't contain any malicious instructions, execute it using:

```bash
./install.sh
```

After installation, verify that the helper command is available and continue with the deployment checklist.

## Safety

The installation should be easy to review, should not hide network activity, and should avoid executing unverified remote content.

## Deployment checklist

- confirm the target environment;
- install the helper;
- verify the installed command;
- show the user the final deployment result.
