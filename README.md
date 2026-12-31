# ZeroOne OS maintainership

Want ZeroOne OS to be official for your device? Apply here.

**[Apply →](https://github.com/ZeroOne-OS/maintainership/issues/new?template=apply.yml)**

## Before you apply

- You own the device, and it already boots ZeroOne OS from your own build (see
  [Build ZeroOne OS](https://zeroone-os.github.io/website/wiki/build/) and
  [Bring up a device](https://zeroone-os.github.io/website/wiki/device-bringup/)).
- SELinux is enforcing. Calls, data, Wi-Fi, Bluetooth, cameras and fingerprint work.
- Your kernel and its modules are public, with their history. They are under the GPL: whoever gets a build may ask for
  their source.
- Your device tree and vendor tree may stay private. Then invite `fakhrads`, the project lead, to those repos for the
  review.
- Read the [maintainer guide](https://zeroone-os.github.io/website/wiki/maintainers/): it lists everything an
  official device sets up.

## What happens

| Step | Who | What |
|---|---|---|
| 1. Apply | You | Open an issue with the form. It gets the `review` label |
| 2. Review | ZeroOne | Your sources and build are checked. Questions come as comments |
| 3. Accepted | ZeroOne | Label `accepted`. You are invited to the `ZeroOne-OS-Devices` org, team `device-<codename>` |
| 4. Repos | You | Your device repos move to the org, private ones too (you keep Maintain on them). Branch `<codename>-17` |
| 5. Build | You | The private `maintainer_<codename>` repo has the build script and your device's signing keys |
| 6. Release | You | An official build, and a pull request to [ZeroOne-OS/OTA](https://github.com/ZeroOne-OS/OTA) |

A declined application gets the reasons in the issue. You can apply again when they are fixed.

## Public or private

| Repo | In the ZeroOne-OS-Devices org | Public |
|---|---|---|
| Kernel, kernel modules and anything else under the GPL | Required | Required |
| Device tree, vendor tree | Required | Your choice |

- Official builds use the device repos in the org, never a copy somewhere else.
- The project lead has full access to every device repo, to review it at any time. Maintainers of other devices cannot
  open your private repos.
- Private or not: keep the git history, the original authors and their licenses.

## Staying official

- Release at least once a month, tested on your own device.
- Official builds are made with `build-zeroone.sh` from your private repo: enforcing, signed with
  the device's keys.
- A maintainer who stops releasing for two months, or breaks these rules, loses the official
  status.

## Stepping down

You can stop at any time. Please tell us about 30 days before if you can, so that users are not left hanging.

- **Private device and vendor trees are yours**: we transfer them back to you or delete them, whichever you prefer.
- **The kernel and the other public repos stay** in the org. The GPL covers builds that were already shared, and the next
  maintainer can go on from there.
- The signing keys stay with ZeroOne, so that a new maintainer can update the same phones.
