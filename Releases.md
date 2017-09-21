<h1 align="center">
  <br>
  <img src="https://raw.githubusercontent.com/Sailbook/harbour-sailbook/master/icons/256x256/harbour-sailbook.png" width="256px" alt="Sailbook">
  <br>
  <br>
  Releases
  <br>
  <br>
</h1>

Sailbook uses Github as collaboration tool, releases are available from [Github](https://github.com/DylanVanAssche/harbour-sailbook/releases), [Openrepos](https://openrepos.net/content/sailbook/sailbook) and soon the Jolla Store.

## Versioning
Sailbook uses the same version scheme as the open source Linux OS Ubuntu: `YY.MM-BUILD`

## Steps
1. Update translations on [Transifex](https://www.transifex.com/sailbook/sailbook/)
2. Include the release notes in the RPM changelog
3. Increment version
2. Build Release Candidate for both targets (armV7hl and i486) and create a pre-release on Github:
   - Version (tag name): `YY.MM-BUILDNUMBER`
   - Release notes
   - Known issues (if any)
   - RPMs for both targets
3. When translations are ready or after 1 week of testing create a release on Github:
   - Version (tag name): `YY.MM-BUILDNUMBER`
   - Release notes
   - Known issues (if any)
   - RPMs for both targets
4. Release on Openrepos and Jolla Store