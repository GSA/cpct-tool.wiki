### Latest Release: CPCT Tool v2.0.1

The Certificate Profiles used by the CPCT Tool have updated to Common SSP (v2.5) and FBCA (v3.2), users are required to update any local copies of the CPCT Tool they have previously installed to the latest release of the CPCT Tool (CPCT). First, by removing the old version, then downloading and installing the latest release version, see the latest release link below.

- [CPCT Tool latest release](https://github.com/GSA/cpct-tool/releases)

New Certificate Profile updates include:

- (NEW) Common SSP (v2.5) Profiles
- (NEW) FBCA (v3.2) Profiles
- (NEW) Merging of the PIV-I Profiles into the FBCA (v3.2) Profiles.
- PIV-I Profiles v1.2 and v1.3 remain unchanged for legacy and backwards compatibility.

**Updates:**
- Updated start.exe to v2.0.1 (no code changes)
- Security update: Django from 3.2.23 to 3.2.24
- Version Bump: Django from 3.2.24 to 3.2.25
- Version Bump: gunicorn from 20.1.0 to 22.0.0
- Mac and Linux installer: mac-linux.sh (provided but unsupported)
- Updated README.md for Mac and Linux

> CPCT use can enhance detection of certificate profile issues during FPKI development and maintenance phases.

**Mac and Linux**
- Try running the `mac-linux.sh` in the main directory
- Make sure Docker is running
- Remove or simply stop the previous running version of the CPCT Tool in Docker before running the `mac-linux.sh`script.
- You may have to run the `chmod +x` command on the script to run it.
> Note: the `mac-linux.sh` script is provided as a convenience and is unsupported. See the `Mac and Linux` section of the [README.md](https://github.com/GSA/cpct-tool/blob/main/README.md) file. 

## Removal and Installation Instructions
1. [Updating the CPCT Tool](https://github.com/GSA/cpct-tool/wiki/Updating-the-CPCT-Tool)
2. [Remove the current Docker image](https://github.com/GSA/cpct-tool/wiki/Removing-Docker-Images)
3. [Installing the CPCT Tool](https://github.com/GSA/cpct-tool/wiki/Installing-the-CPCT-Tool)

