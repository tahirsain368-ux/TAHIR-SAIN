# TAHIR-SAIN

Modular open-source command-line toolkit for OSINT, image metadata & hash inspection, authorized public exposure queries, rate-limited lab authentication testing, and device/account security auditing.

## Ethical Usage & Scope

Use `TAHIR-SAIN` strictly on systems, accounts, files, or lab environments that you own or have explicit written authorization to test. Active commands (`iot-exposure` and `auth-sim`) require `--authorized` and display an authorization notice before running.

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
cp .env.example .env
# Debian/Ubuntu
sudo apt-get install -y libimage-exiftool-perl

# macOS (Homebrew)
brew install exiftool
Module Permissions & RequirementsCommandRequired Tools & LibrariesRequired Permissions & Accessdoctortyper, rich, Pillow, imagehash, httpx, dotenvLocal environment read accessip-geotyper, rich, httpxOutbound network access; optional IPINFO_TOKENreverse-imagetyper, rich, Pillow, imagehashLocal image read permissionexif-inspectortyper, rich, Pillow; optional exiftoolLocal image read permissionfootprinttyper, rich, httpxOutbound network accessiot-exposuretyper, rich, httpxOutbound network access; Shodan or Censys API keys; --authorizedauth-simtyper, rich, httpxAuthorized lab/local endpoint; readable wordlists; --authorizeddevice-audittyper, richLocal account/device audit context
tahir-sain doctor
tahir-sain ip-geo 8.8.8.8 --json reports/ip.json --md reports/ip.md
tahir-sain reverse-image sample.jpg --json reports/rev.json
tahir-sain exif-inspector photo.jpg --md reports/exif.md
tahir-sain footprint octocat --json reports/footprint.json
tahir-sain iot-exposure "port:554" --provider shodan --authorized --json reports/iot.json
tahir-sain auth-sim [http://127.0.0.1:8080/login](http://127.0.0.1:8080/login) wordlists/sample_users.txt wordlists/sample_passwords.txt --authorized --md reports/auth.md
tahir-sain device-audit --profile mobile --md reports/audit.md
---

## Wordlists

### `wordlists/sample_users.txt`

```text
# Sample usernames for authorized local lab testing only
admin
testuser
operator
demo