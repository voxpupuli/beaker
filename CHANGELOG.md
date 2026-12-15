# Changelog

All notable changes to this project will be documented in this file.

## [7.10.0](https://github.com/voxpupuli/beaker/tree/7.10.0) (2026-12-15)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/v7.9.0...7.10.0)

**Implemented enhancements:**

- Use systemctl to restart sshd on SUSE 12+ and opensuse 16 [\#2067](https://github.com/voxpupuli/beaker/pull/2067) ([bwitt](https://github.com/bwitt))
- net-ssh: Allow  8.x [\#2053](https://github.com/voxpupuli/beaker/pull/2053) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v7.9.0](https://github.com/voxpupuli/beaker/tree/v7.9.0) (2026-11-16)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/v7.8.4...v7.9.0)

**Implemented enhancements:**

- test\(acceptance\): support multi-platform hosts and current deps [\#2061](https://github.com/voxpupuli/beaker/pull/2061) ([alaunay](https://github.com/alaunay))

**Fixed bugs:**

- Various fixes for Windows and MacOS SUTs [\#2062](https://github.com/voxpupuli/beaker/pull/2062) ([nmburgan](https://github.com/nmburgan))

## [v7.8.4](https://github.com/voxpupuli/beaker/tree/v7.8.4) (2026-11-11)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/v7.8.3...v7.8.4)

**Fixed bugs:**

- Restart Cygwin's sshd under its current service name [\#2059](https://github.com/voxpupuli/beaker/pull/2059) ([nmburgan](https://github.com/nmburgan))

## [v7.8.3](https://github.com/voxpupuli/beaker/tree/v7.8.3) (2026-09-17)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/v7.8.2...v7.8.3)

**Fixed bugs:**

- Fix Solaris sshd\_config editing in ssh\_permit\_user\_environment [\#2029](https://github.com/voxpupuli/beaker/pull/2029) ([shubhamshinde360](https://github.com/shubhamshinde360))

## [v7.8.2](https://github.com/voxpupuli/beaker/tree/v7.8.2) (2026-09-09)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/v7.8.1...v7.8.2)

**Fixed bugs:**

- Create root's dotfiles on EL 8+ hosts \(the other half of \#2033\) [\#2037](https://github.com/voxpupuli/beaker/pull/2037) ([silug](https://github.com/silug))
- Fix NTP on Ubuntu 26.04 by using chrony [\#2036](https://github.com/voxpupuli/beaker/pull/2036) ([bwitt](https://github.com/bwitt))
- Install iproute on EL 8+ hosts [\#2035](https://github.com/voxpupuli/beaker/pull/2035) ([silug](https://github.com/silug))
- Fix Debian 13 NTP setup by using chrony [\#1996](https://github.com/voxpupuli/beaker/pull/1996) ([treydock](https://github.com/treydock))

## [v7.8.1](https://github.com/voxpupuli/beaker/tree/v7.8.1) (2026-09-04)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/v7.8.0...v7.8.1)

**Fixed bugs:**

- Install rootfiles on EL 8+ hosts [\#2033](https://github.com/voxpupuli/beaker/pull/2033) ([silug](https://github.com/silug))

## [v7.8.0](https://github.com/voxpupuli/beaker/tree/v7.8.0) (2026-09-02)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/6.9.0...v7.8.0)

**Implemented enhancements:**

- Install iproute for ss for serverspec on Fedora [\#2031](https://github.com/voxpupuli/beaker/pull/2031) ([traylenator](https://github.com/traylenator))

**Fixed bugs:**

- rsync: improve argument logging [\#2030](https://github.com/voxpupuli/beaker/pull/2030) ([bastelfreak](https://github.com/bastelfreak))

## [6.9.0](https://github.com/voxpupuli/beaker/tree/6.9.0) (2026-08-14)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/v7.7.0...6.9.0)

## [v7.7.0](https://github.com/voxpupuli/beaker/tree/v7.7.0) (2026-08-14)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/v7.6.0...v7.7.0)

**Implemented enhancements:**

- Add Ruby 4.0 support [\#2015](https://github.com/voxpupuli/beaker/pull/2015) ([dependabot[bot]](https://github.com/apps/dependabot))

**Fixed bugs:**

- Stop Logger\#convert allocating a String per character [\#2021](https://github.com/voxpupuli/beaker/pull/2021) ([joshcooper](https://github.com/joshcooper))
- Reduce Result allocations [\#2020](https://github.com/voxpupuli/beaker/pull/2020) ([joshcooper](https://github.com/joshcooper))
- Reduce string allocations for junit results [\#2019](https://github.com/voxpupuli/beaker/pull/2019) ([joshcooper](https://github.com/joshcooper))

## [v7.6.0](https://github.com/voxpupuli/beaker/tree/v7.6.0) (2026-07-13)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/v7.5.0...v7.6.0)

**Implemented enhancements:**

- Update puppet\_configprint helper [\#2008](https://github.com/voxpupuli/beaker/pull/2008) ([Sharpie](https://github.com/Sharpie))

**Fixed bugs:**

- Ensure verify\_host\_key is symbolized before use [\#2010](https://github.com/voxpupuli/beaker/pull/2010) ([Sharpie](https://github.com/Sharpie))
- Ensure .beaker dir exists before writing options [\#2009](https://github.com/voxpupuli/beaker/pull/2009) ([Sharpie](https://github.com/Sharpie))

## [v7.5.0](https://github.com/voxpupuli/beaker/tree/v7.5.0) (2026-07-01)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/v7.4.1...v7.5.0)

**Implemented enhancements:**

- \(maint\) Add Ubuntu 26.04 \(resolute\) codename mapping [\#2002](https://github.com/voxpupuli/beaker/pull/2002) ([SugatD](https://github.com/SugatD))

## [v7.4.1](https://github.com/voxpupuli/beaker/tree/v7.4.1) (2026-01-31)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/v7.4.0...v7.4.1)

**Fixed bugs:**

- Gracefully handle rspec-github not being present [\#1990](https://github.com/voxpupuli/beaker/pull/1990) ([ekohl](https://github.com/ekohl))

## [v7.4.0](https://github.com/voxpupuli/beaker/tree/v7.4.0) (2026-01-22)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/7.3.0...v7.4.0)

**Implemented enhancements:**

- Respect no\_color [\#1980](https://github.com/voxpupuli/beaker/pull/1980) ([bwitt](https://github.com/bwitt))

**Fixed bugs:**

- Avoid duplicating PermitUserEnvironment [\#1954](https://github.com/voxpupuli/beaker/pull/1954) ([kajinamit](https://github.com/kajinamit))

**Merged pull requests:**

- Add rspec annotations to GitHub CI [\#1986](https://github.com/voxpupuli/beaker/pull/1986) ([bastelfreak](https://github.com/bastelfreak))

## [7.3.0](https://github.com/voxpupuli/beaker/tree/7.3.0) (2026-01-06)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/7.2.2...7.3.0)

**Implemented enhancements:**

- Remove `--force-yes` from apt commands [\#1982](https://github.com/voxpupuli/beaker/pull/1982) ([bwitt](https://github.com/bwitt))
- Lazily create options and state storage [\#1977](https://github.com/voxpupuli/beaker/pull/1977) ([ekohl](https://github.com/ekohl))
- Add Ruby 4.0 support [\#1976](https://github.com/voxpupuli/beaker/pull/1976) ([bastelfreak](https://github.com/bastelfreak))

**Fixed bugs:**

- Allow `retry_on` to work for host array [\#1983](https://github.com/voxpupuli/beaker/pull/1983) ([bwitt](https://github.com/bwitt))

## [7.2.2](https://github.com/voxpupuli/beaker/tree/7.2.2) (2025-12-19)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/7.2.1...7.2.2)

**Merged pull requests:**

- allow minitest 6.x [\#1974](https://github.com/voxpupuli/beaker/pull/1974) ([rwaffen](https://github.com/rwaffen))

## [7.2.1](https://github.com/voxpupuli/beaker/tree/7.2.1) (2025-10-25)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/7.2.0...7.2.1)

**Fixed bugs:**

- gemspec: Add Vox Pupuli as author [\#1963](https://github.com/voxpupuli/beaker/pull/1963) ([bastelfreak](https://github.com/bastelfreak))

## [7.2.0](https://github.com/voxpupuli/beaker/tree/7.2.0) (2025-10-24)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/7.1.0...7.2.0)

**Implemented enhancements:**

- benchmark: Allow 0.5 [\#1960](https://github.com/voxpupuli/beaker/pull/1960) ([bastelfreak](https://github.com/bastelfreak))
- Remove default use of wmic to determine arch [\#1958](https://github.com/voxpupuli/beaker/pull/1958) ([silug](https://github.com/silug))

## [7.1.0](https://github.com/voxpupuli/beaker/tree/7.1.0) (2025-10-01)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/7.0.1...7.1.0)

**Implemented enhancements:**

- \(\#1955\) Implement the powershell tmpfile method with extensions [\#1956](https://github.com/voxpupuli/beaker/pull/1956) ([michael-riddle](https://github.com/michael-riddle))

**Closed issues:**

- The tmpfile method in pswindows needs to implement the use of the extension parameter [\#1955](https://github.com/voxpupuli/beaker/issues/1955)

## [7.0.1](https://github.com/voxpupuli/beaker/tree/7.0.1) (2025-08-15)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/7.0.0...7.0.1)

**Fixed bugs:**

- Update verify\_host\_key usage to :never, fixes deprecation warning [\#1945](https://github.com/voxpupuli/beaker/pull/1945) ([silug](https://github.com/silug))
- Merge ssh settings [\#1944](https://github.com/voxpupuli/beaker/pull/1944) ([silug](https://github.com/silug))

## [7.0.0](https://github.com/voxpupuli/beaker/tree/7.0.0) (2025-08-07)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/6.8.1...7.0.0)

**Breaking changes:**

- Require Ruby 3.2 [\#1906](https://github.com/voxpupuli/beaker/pull/1906) ([bastelfreak](https://github.com/bastelfreak))

**Implemented enhancements:**

- beaker-hostgenerator: Switch to 3.x [\#1937](https://github.com/voxpupuli/beaker/pull/1937) ([bastelfreak](https://github.com/bastelfreak))

## [6.8.1](https://github.com/voxpupuli/beaker/tree/6.8.1) (2025-06-16)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/6.8.0...6.8.1)

**Fixed bugs:**

- Use systemd to reload ssh during host prebuilt on RHEL10 [\#1933](https://github.com/voxpupuli/beaker/pull/1933) ([matejzero](https://github.com/matejzero))

## [6.8.0](https://github.com/voxpupuli/beaker/tree/6.8.0) (2025-06-15)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/6.7.0...6.8.0)

**Implemented enhancements:**

- base64: Allow \<1 [\#1931](https://github.com/voxpupuli/beaker/pull/1931) ([bastelfreak](https://github.com/bastelfreak))

**Fixed bugs:**

- \(\#1928\) Prevented regex meant for EOL OS flavors matching el-10 [\#1929](https://github.com/voxpupuli/beaker/pull/1929) ([michael-riddle](https://github.com/michael-riddle))

## [6.7.0](https://github.com/voxpupuli/beaker/tree/6.7.0) (2025-05-28)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/6.6.0...6.7.0)

**Implemented enhancements:**

- Add `benchmark` dependency for Ruby 3.5 support [\#1920](https://github.com/voxpupuli/beaker/pull/1920) ([bastelfreak](https://github.com/bastelfreak))
- fakefs: Allow 3.x [\#1918](https://github.com/voxpupuli/beaker/pull/1918) ([bastelfreak](https://github.com/bastelfreak))
- Add Ruby 3.4 support [\#1917](https://github.com/voxpupuli/beaker/pull/1917) ([bastelfreak](https://github.com/bastelfreak))
- Fix some doc issues [\#1916](https://github.com/voxpupuli/beaker/pull/1916) ([lbetz](https://github.com/lbetz))

**Fixed bugs:**

- Fix wrong parameter assignment in multiple places [\#1926](https://github.com/voxpupuli/beaker/pull/1926) ([bastelfreak](https://github.com/bastelfreak))
- Fix macOS package installation when DMG content differs from filename [\#1915](https://github.com/voxpupuli/beaker/pull/1915) ([gavindidrichsen](https://github.com/gavindidrichsen))

## [6.6.0](https://github.com/voxpupuli/beaker/tree/6.6.0) (2025-03-27)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/6.5.0...6.6.0)

**Implemented enhancements:**

- Changes to add powershell commands as wmic is deprecated in windows 2025 [\#1907](https://github.com/voxpupuli/beaker/pull/1907) ([skyamgarp](https://github.com/skyamgarp))

## [6.5.0](https://github.com/voxpupuli/beaker/tree/6.5.0) (2025-03-18)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/6.4.1...6.5.0)

**Implemented enhancements:**

- \(\#1896\) Allow minitar 1.x [\#1910](https://github.com/voxpupuli/beaker/pull/1910) ([bastelfreak](https://github.com/bastelfreak))
- \(PA-7210\) Add support for amazonfips [\#1908](https://github.com/voxpupuli/beaker/pull/1908) ([shubhamshinde360](https://github.com/shubhamshinde360))

## [6.4.1](https://github.com/voxpupuli/beaker/tree/6.4.1) (2024-08-27)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/6.4.0...6.4.1)

**Fixed bugs:**

- platform: don't install `curl-minimal` on EL family [\#1902](https://github.com/voxpupuli/beaker/pull/1902) ([kenyon](https://github.com/kenyon))

## [6.4.0](https://github.com/voxpupuli/beaker/tree/6.4.0) (2024-08-27)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/6.3.0...6.4.0)

**Implemented enhancements:**

- Only install timesync packages if needed [\#1853](https://github.com/voxpupuli/beaker/pull/1853) ([ekohl](https://github.com/ekohl))

**Merged pull requests:**

- Avoid mocking stdout on host and use explicit hosts in host\_prebuilt\_steps\_spec.rb [\#1900](https://github.com/voxpupuli/beaker/pull/1900) ([ekohl](https://github.com/ekohl))
- Ensure platform is Beaker::Platform in tests [\#1855](https://github.com/voxpupuli/beaker/pull/1855) ([ekohl](https://github.com/ekohl))

## [6.3.0](https://github.com/voxpupuli/beaker/tree/6.3.0) (2024-08-13)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/6.2.0...6.3.0)

**Fixed bugs:**

- Arch Linux: Generate keyring before installing packages [\#1897](https://github.com/voxpupuli/beaker/pull/1897) ([bastelfreak](https://github.com/bastelfreak))

**Merged pull requests:**

- build\(deps\): update minitar requirement from ~\> 0.6 to ~\> 0.12 [\#1895](https://github.com/voxpupuli/beaker/pull/1895) ([dependabot[bot]](https://github.com/apps/dependabot))

## [6.2.0](https://github.com/voxpupuli/beaker/tree/6.2.0) (2024-08-03)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/6.1.0...6.2.0)

**Implemented enhancements:**

- Debian: Replace apt-get with apt for updates [\#1890](https://github.com/voxpupuli/beaker/pull/1890) ([bastelfreak](https://github.com/bastelfreak))

**Fixed bugs:**

- EL8/9 & Fedora: Install iputils [\#1893](https://github.com/voxpupuli/beaker/pull/1893) ([bastelfreak](https://github.com/bastelfreak))

**Merged pull requests:**

- CI: Update CentOS7-\>CentOS9 [\#1891](https://github.com/voxpupuli/beaker/pull/1891) ([bastelfreak](https://github.com/bastelfreak))

## [6.1.0](https://github.com/voxpupuli/beaker/tree/6.1.0) (2024-06-04)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/6.0.0...6.1.0)

**Implemented enhancements:**

- Add full Amazon 2 support [\#1887](https://github.com/voxpupuli/beaker/pull/1887) ([joshcooper](https://github.com/joshcooper))

## [6.0.0](https://github.com/voxpupuli/beaker/tree/6.0.0) (2024-05-28)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/5.8.1...6.0.0)

**Breaking changes:**

- Drop EoL netscaler support [\#1876](https://github.com/voxpupuli/beaker/pull/1876) ([bastelfreak](https://github.com/bastelfreak))
- drop validate\_setup method [\#1875](https://github.com/voxpupuli/beaker/pull/1875) ([bastelfreak](https://github.com/bastelfreak))
- Drop EoL Arista EOS support [\#1874](https://github.com/voxpupuli/beaker/pull/1874) ([bastelfreak](https://github.com/bastelfreak))
- Drop Fedora \< 22 support [\#1873](https://github.com/voxpupuli/beaker/pull/1873) ([ekohl](https://github.com/ekohl))
- Drop EoL cisco support [\#1872](https://github.com/voxpupuli/beaker/pull/1872) ([bastelfreak](https://github.com/bastelfreak))
- Drop support for EoL Debian/Ubuntu versions [\#1871](https://github.com/voxpupuli/beaker/pull/1871) ([bastelfreak](https://github.com/bastelfreak))
- Drop EoL EL4 support [\#1870](https://github.com/voxpupuli/beaker/pull/1870) ([bastelfreak](https://github.com/bastelfreak))
- Drop EoL huaweios support [\#1869](https://github.com/voxpupuli/beaker/pull/1869) ([bastelfreak](https://github.com/bastelfreak))
- drop sys-v leftovers; assume systemctl is available for unknown platforms [\#1868](https://github.com/voxpupuli/beaker/pull/1868) ([bastelfreak](https://github.com/bastelfreak))
- Drop EoL cumulus support  [\#1867](https://github.com/voxpupuli/beaker/pull/1867) ([bastelfreak](https://github.com/bastelfreak))
- Drop EoL F5 support [\#1866](https://github.com/voxpupuli/beaker/pull/1866) ([bastelfreak](https://github.com/bastelfreak))

**Implemented enhancements:**

- Add package logic for Amazon Linux 2 [\#1884](https://github.com/voxpupuli/beaker/pull/1884) ([mhashizume](https://github.com/mhashizume))

**Fixed bugs:**

- Add ssh restart for Ubuntu [\#1885](https://github.com/voxpupuli/beaker/pull/1885) ([skyamgarp](https://github.com/skyamgarp))

## [5.8.1](https://github.com/voxpupuli/beaker/tree/5.8.1) (2024-05-06)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/5.8.0...5.8.1)

**Fixed bugs:**

- Add extension parameter to parent tmpfile method signature [\#1863](https://github.com/voxpupuli/beaker/pull/1863) ([ekohl](https://github.com/ekohl))

## [5.8.0](https://github.com/voxpupuli/beaker/tree/5.8.0) (2024-03-22)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/5.7.0...5.8.0)

**Implemented enhancements:**

- Add Ruby 3.3 support [\#1859](https://github.com/voxpupuli/beaker/pull/1859) ([bastelfreak](https://github.com/bastelfreak))
- PE-37978: Add 'amazon' to \#repo-filename method [\#1858](https://github.com/voxpupuli/beaker/pull/1858) ([span786](https://github.com/span786))
- Do not attempt to install curl on DNF-based distros [\#1854](https://github.com/voxpupuli/beaker/pull/1854) ([ekohl](https://github.com/ekohl))

**Fixed bugs:**

- CLI: Fix typo: opton-\>option [\#1849](https://github.com/voxpupuli/beaker/pull/1849) ([bastelfreak](https://github.com/bastelfreak))

## [4.38.1](https://github.com/voxpupuli/beaker/tree/4.38.1) (2022-09-21)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/4.38.0...4.38.1)

**Fixed bugs:**

- Arch Linux: Ensure keyring is up2date [\#1755](https://github.com/voxpupuli/beaker/pull/1755) ([bastelfreak](https://github.com/bastelfreak))

## [4.38.0](https://github.com/voxpupuli/beaker/tree/4.38.0) (2022-08-11)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/4.37.2...4.38.0)

**Implemented enhancements:**

- Drop pry dependency, allow using debug gem [\#1737](https://github.com/voxpupuli/beaker/pull/1737) ([ekohl](https://github.com/ekohl))

## [4.37.2](https://github.com/voxpupuli/beaker/tree/4.37.2) (2022-07-29)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/4.37.1...4.37.2)

**Fixed bugs:**

- Use the new scheme for agent versions \>= 6.28 and \< 7 [\#1749](https://github.com/voxpupuli/beaker/pull/1749) ([joshcooper](https://github.com/joshcooper))

## [4.37.1](https://github.com/voxpupuli/beaker/tree/4.37.1) (2022-07-27)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/4.37.0...4.37.1)

**Fixed bugs:**

- macOS PE tarballs include arch now [\#1747](https://github.com/voxpupuli/beaker/pull/1747) ([joshcooper](https://github.com/joshcooper))

## [4.37.0](https://github.com/voxpupuli/beaker/tree/4.37.0) (2022-06-28)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/4.36.1...4.37.0)

**Implemented enhancements:**

- Add support for Win32-OpenSSH [\#1744](https://github.com/voxpupuli/beaker/pull/1744) ([joshcooper](https://github.com/joshcooper))

**Fixed bugs:**

- Create ~/.ssh on Windows if it doesn't exist [\#1745](https://github.com/voxpupuli/beaker/pull/1745) ([joshcooper](https://github.com/joshcooper))

## [4.36.1](https://github.com/voxpupuli/beaker/tree/4.36.1) (2022-06-16)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/4.36.0...4.36.1)

**Implemented enhancements:**

- \(maint\) Remove /etc/environment file for ubuntu2204 [\#1742](https://github.com/voxpupuli/beaker/pull/1742) ([cthorn42](https://github.com/cthorn42))

## [4.36.0](https://github.com/voxpupuli/beaker/tree/4.36.0) (2022-05-30)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/4.35.0...4.36.0)

**Implemented enhancements:**

- \(PE-33493\) Add Ubuntu 2204 codename [\#1740](https://github.com/voxpupuli/beaker/pull/1740) ([cthorn42](https://github.com/cthorn42))

## [4.35.0](https://github.com/voxpupuli/beaker/tree/4.35.0) (2022-05-13)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/4.34.0...4.35.0)

**Implemented enhancements:**

- Build gem during CI runs [\#1738](https://github.com/voxpupuli/beaker/pull/1738) ([bastelfreak](https://github.com/bastelfreak))
- Add Ruby 3.1 support [\#1736](https://github.com/voxpupuli/beaker/pull/1736) ([ekohl](https://github.com/ekohl))

## [4.34.0](https://github.com/voxpupuli/beaker/tree/4.34.0) (2022-01-27)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/4.33.0...4.34.0)

**Implemented enhancements:**

- Extract a host\_packages method from validate\_host [\#1729](https://github.com/voxpupuli/beaker/pull/1729) ([ekohl](https://github.com/ekohl))
- Reduce duplication in ssh\_permit\_user\_environment [\#1728](https://github.com/voxpupuli/beaker/pull/1728) ([ekohl](https://github.com/ekohl))

**Fixed bugs:**

- Do not install curl on EL9 [\#1732](https://github.com/voxpupuli/beaker/pull/1732) ([ekohl](https://github.com/ekohl))
- Drop old Ruby 1.8 compatibility code [\#1730](https://github.com/voxpupuli/beaker/pull/1730) ([ekohl](https://github.com/ekohl))

## [4.33.0](https://github.com/voxpupuli/beaker/tree/4.33.0) (2022-01-21)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/4.32.0...4.33.0)

**Implemented enhancements:**

- Add ed25519 as runtime dependency [\#1726](https://github.com/voxpupuli/beaker/pull/1726) ([bastelfreak](https://github.com/bastelfreak))

## [4.32.0](https://github.com/voxpupuli/beaker/tree/4.32.0) (2021-12-06)

[Full Changelog](https://github.com/voxpupuli/beaker/compare/4.31.0...4.32.0)

**Implemented enhancements:**

- Initial EL9 support [\#1719](https://github.com/voxpupuli/beaker/pull/1719) ([ekohl](https://github.com/ekohl))

**Fixed bugs:**

- Arch Linux: install net-tools and openssh [\#1722](https://github.com/voxpupuli/beaker/pull/1722) ([bastelfreak](https://github.com/bastelfreak))

## [4.31.0](https://github.com/voxpupuli/beaker/tree/4.31.0) (2021-11-02)

### Fixed

- (BKR-1690) Fix localhost logging ([#1691](https://github.com/voxpupuli/beaker/pull/1691))

### Added

- Made fips_check? more generally applicable ([#1717]https://github.com/voxpupuli/beaker/pull/1717))

## [4.30.0](https://github.com/voxpupuli/beaker/tree/4.30.0) (2021-07-21)

### Fixed

- Fix Platform version string comparison for install_local_package ([#1712](https://github.com/voxpupuli/beaker/pull/1712))

### Added

- Add initial opensuse support ([#1697](https://github.com/voxpupuli/beaker/pull/1697))
- Implement codecov reporting ([#1710](https://github.com/voxpupuli/beaker/pull/1710))

### Changed

- beaker-abs: allow latest releases ([#1706](https://github.com/voxpupuli/beaker/pull/1706))
- Align release setup with other gems ([#1707](https://github.com/voxpupuli/beaker/pull/1707))

## [4.29.1](https://github.com/voxpupuli/beaker/tree/4.29.1) (2021-05-26)

### Fixed

- Fixed `vagrant*` matching in the unix `get_ip()`

# [4.29.0](https://github.com/voxpupuli/beaker/compare/4.28.1...4.29.0) - 19-05-2021

### Added

- Ruby 3.0 support

# [4.28.1](https://github.com/voxpupuli/beaker/compare/4.28.0...4.28.1) - 03-10-2021

### Fixed

- Updated the ssh_preference example
- Fixed various spec tests
- Updated the `which` command to try `type -P` before falling back to `which`
  for systems that may not have `which` installed

# [4.28.0](https://github.com/voxpupuli/beaker/compare/4.27.1...4.28.0) - 12-21-2020

### Changed

- Arch Linux: Update box before installing packages ([#1688](https://github.com/voxpupuli/beaker/pull/1688))
- Move the entire workflow to Github Actions ([#1678](https://github.com/voxpupuli/beaker/pull/1678))
- Allow fakefs dependency in version >= 1 < 2 ([#1687](https://github.com/voxpupuli/beaker/pull/1687))

### Fixed

- Fix License text and SPDX code ([#1681](https://github.com/voxpupuli/beaker/pull/1678))

# [4.27.1](https://github.com/voxpupuli/beaker/compare/4.27.0...4.27.1) - 09-29-2020

### Changed

- Update net-scp requirement from "~> 1.2" to ">= 1.2, < 4.0"

### Fixed

- Handle systems going back in time after reboot
- Enhanced error handling during the reboot sequence
- Fixed time check logic during reboot
- Wrap paths around "" on pswindows

# [4.27.0](https://github.com/voxpupuli/beaker/compare/4.26.0...4.27.0) - 07-24-2020

### Changed

- Updated dependency versions and minimum Ruby version in gemspec to Ruby 2.4, which is the minimum
  version Beaker will run with.
- Added Travis unit testing and disabled Jenkins integrations in preparation for transferring the
  repo to Vox Pupuli


# [4.26.0](https://github.com/voxpupuli/beaker/compare/4.25.0...4.26.0)

### Changed

- Fixed deprecated SSH option handling for `verify_ssh_key` being passed into Net::SSH. #1655

### Removed

- Removed deprecated use of `paranoid` flag with Net::SSH. #1655

# [4.25.0](https://github.com/voxpupuli/beaker/compare/4.24.0...4.25.0)

### Added

- Execution of Beaker directly through ruby on localhost #1637 ([#1637](https://github.com/voxpupuli/beaker/pull/1637))

### Fixed

- Reliability improvements to the `Host#reboot` method ([#1656](https://github.com/voxpupuli/beaker/pull/1656)) ([#1659](https://github.com/voxpupuli/beaker/pull/1659))

# [4.24.0](https://github.com/voxpupuli/beaker/compare/4.23.0...4.24.0) - 2020-06-05

### Added

- Host method which ([#1651](https://github.com/voxpupuli/beaker/pull/1651))

### Fixed

- Fixed implementation for cat and file_exists? host methods for PSWindows ([#1654](https://github.com/voxpupuli/beaker/pull/1654))
- Fixed implementation for mkdir_p host method for PSWindows ([#1657](https://github.com/voxpupuli/beaker/pull/1657))

# [4.23.2](https://github.com/voxpupuli/beaker/compare/4.23.1...4.23.2)

### Fixed

- Fixed Beaker's behavior when the `strict_host_key_checking` option is
  provided in the SSH config and Net-SSH > 5 is specified. (#1652)

# [4.23.1](https://github.com/voxpupuli/beaker/compare/4.23.0...4.23.1)

### Changed/Removed

- Reversed the quoting changes on Unix from #1644 in favor of only quoting on Windows. (#1650)

# [4.23.0](https://github.com/voxpupuli/beaker/compare/4.22.1...4.23.0)

### Added

- Relaxed dependency on `net-ssh` to `>= 5` to support newer versions. (#1648)
- `cat` DSL method added. Works on both Unix and Windows hosts. (#1645)

### Changed

- The `mkdir_p` and `mv` commands now double quote their file arguments. (#1644) If you rely on file globbing in these methods or elsewhere, please open an issue on the BEAKER project.
- Change `reboot` method to use `who -b` for uptime detection (#1643)

### Fixed

- Use Base64 UTF-16LE encoding for commands (#1626)
- Fix `tmpdir` method for Powershell on Windows (#1645)

# [4.22.1](https://github.com/voxpupuli/beaker/compare/4.22.0...4.22.1)

### Fixed

- Removed single quotes around paths for file operation commands on `Host` https://github.com/voxpupuli/beaker/pull/1642

# [4.22.0](https://github.com/voxpupuli/beaker/compare/4.21.0...4.22.0) - 2020-05-08

### Added

- Host methods chmod and modified_at. ([#1638](https://github.com/voxpupuli/beaker/pull/1638))

### Removed

- Support for EL-5. ([#1639](https://github.com/voxpupuli/beaker/pull/1639)) ([#1640](https://github.com/voxpupuli/beaker/pull/1640))

# [4.21.0](https://github.com/voxpupuli/beaker/compare/4.20.0...4.21.0) - 2020-03-31

### Added

- Empty file `/etc/environment` while preparing ssh environment on Ubuntu 20.04 to keep the current behavior and consider all variables from `~/.ssh/environment`. ([#1635](https://github.com/voxpupuli/beaker/pull/1635))

# [4.20.0](https://github.com/voxpupuli/beaker/compare/4.19.0...4.20.0) - 2020-03-19

### Added

- Vagrant RSync/SSH settings will now be picked up if set via beaker-vagrant ([#1634](https://github.com/voxpupuli/beaker/pull/1634) and [beaker-vagrant#28](https://github.com/voxpupuli/beaker-vagrant/pull/28))

# [4.19.0](https://github.com/voxpupuli/beaker/compare/4.18.0...4.19.0) - 2020-03-13

### Added

- `apt-transport-https` package will now be installed on Debian-based systems as part of the prebuilt process. ([#1631](https://github.com/voxpupuli/beaker/pull/1631))
- Ubuntu 19.10 and 20.04 code name handling. ([#1632](https://github.com/voxpupuli/beaker/pull/1632))

### Changed

- The `wait_time`, `max_connection_tries`, and `uptime_retries` parameters have been added to `Host::Unix::Exec.reboot`. This allows for more fine-grained control over how the reboot is handled. ([#1625](https://github.com/voxpupuli/beaker/pull/1625))

### Fixed

- In `hosts.yml`, `packaging_platform` will now default to `platform` if unspecified. This fixed a bug where beaker would fail unless you specified both values in your config, even if both values were identical. ([#1628](https://github.com/voxpupuli/beaker/pull/1628))
- `version_is_less` will now correctly handle builds and RCs when used in version numbers. ([#1630](https://github.com/voxpupuli/beaker/pull/1630))

### Security
- Update `rake` to `~> 12.0`, which currently resolves to `12.3.3` to remediate [CVE-2020-8130](https://nvd.nist.gov/vuln/detail/CVE-2020-8130)

# [4.18.0](https://github.com/voxpupuli/beaker/compare/4.17.0...4.18.0) - 2020-02-26
### Changed
- Thor dependency bumped to >=1.0.1 <2.0

# [4.17.0](https://github.com/voxpupuli/beaker/compare/4.16.0...4.17.0) - 2020-02-20

### Added

- Windows support in `host_helpers` ([#1622](https://github.com/voxpupuli/beaker/pull/1622))
- EL 8 support ([#1623](https://github.com/voxpupuli/beaker/pull/1623))

# [4.16.0](https://github.com/voxpupuli/beaker/compare/4.15.0...4.16.0) - 2020-02-05

### Added

- release section to README ([#1618](https://github.com/voxpupuli/beaker/pull/1618))
- false return if `link_exists?` raises an error ([#1613](https://github.com/voxpupuli/beaker/pull/1613))

### Fixed

- `host.reboot` uses `uptime` rather than `ping` to check host status ([#1619](https://github.com/voxpupuli/beaker/pull/1619))

# [4.15.0](https://github.com/voxpupuli/beaker/compare/4.14.1...4.15.0) - 2020-01-30

### Added

- macOS 10.15 Catalina support (BKR-1621)

# [4.14.1](https://github.com/voxpupuli/beaker/compare/4.14.0...4.14.1) - 2019-11-18

### Fixed

- `fips_mode?` detection (#1607)

# [4.14.0](https://github.com/voxpupuli/beaker/compare/4.13.1...4.14.0) - 2019-11-12

### Added

- Pre-built steps output stacktraces when aborted (QENG-7466)

# [4.13.1](https://github.com/voxpupuli/beaker/compare/4.13.0...4.13.1) - 2019-10-07

### Fixed

- Use correct platform variant for FIPS repo configs download (BKR-1616)

# [4.13.0](https://github.com/voxpupuli/beaker/compare/4.12.0...4.13.0) - 2019-09-16

### Added

- Host `enable_remote_rsyslog` method (QENG-7466)

# [4.12.0](https://github.com/voxpupuli/beaker/compare/4.11.1...4.12.0) - 2019-08-14

### Added

- redhatfips as a recognized platform (PE-27037)

# [4.11.1](https://github.com/voxpupuli/beaker/compare/4.11.0...4.11.1) - 2019-08-13

### Changed

- `host.down?`'s wait from a fibonacci to a constant wait (BKR-1595)

# [4.11.0](https://github.com/voxpupuli/beaker/compare/4.10.0...4.11.0) - 2019-07-22

### Added

- FIPS detection host method (BKR-1604)
- PassTest exception catching for standard reporting

# [4.10.0](https://github.com/voxpupuli/beaker/compare/4.9.0...4.10.0) - 2019-07-01

### Added

- Down & Up Checking to Host#reboot (BKR-1595)

# [4.9.0](https://github.com/voxpupuli/beaker/compare/4.8.0...4.9.0) - 2019-06-19

### Changed

- SSH Connection failure backoff shortened (BKR-1599)

# [4.8.0](https://github.com/voxpupuli/beaker/compare/4.7.0...4.8.0) - 2019-04-17

### Added

- Support for Fedora >= 30 (BKR-1589)
- Codenames for Ubuntu 18.10, 19.04, and 19.10

### Changed

- Remove "repos-pe" prefix for repo filenames

# [4.7.0](https://github.com/voxpupuli/beaker/compare/4.6.0...4.7.0) - 2019-04-17

### Added

- Provide for OpenSSL 1.1.x+ support
- enable Solaris10Sparc pkgutil SSL CA2 (IMAGES-844)

### Changed

- update pry-byebug dependency 3.4.2->3.6 (BKR-1568)
- disabling hostkey checks for cisco hosts (QENG-7108)
- Change behavior of ruby versioning to accept job-parameter RUBY\_VER
- Change subcommand pre-suite to install ruby 2.3.1

# [4.6.0](https://github.com/voxpupuli/beaker/compare/4.5.0...4.6.0) - 2019.03.07

### Added

- Codename for Debian 10 'Buster'

# [4.5.0](https://github.com/voxpupuli/beaker/compare/4.4.0...4.5.0) - 2019.01.23

### Changed

- Do not mirror profile.d on Debian (BKR-1559)

# [4.4.0](https://github.com/voxpupuli/beaker/compare/4.3.0...4.4.0) - 2019.01.09

### Added

- Return root considerations for appending on nexus devices (BKR-1562)
- Permit user environment on osx-10.14 (BKR-1534)
- Add host helpers for working with files (BKR-1560)

### Changed

- Replace ntpdate with crony on RHEL-8 (BKR-1555)

# [4.3.0](https://github.com/voxpupuli/beaker/compare/4.2.0...4.3.0) - 2018.12.12

### Added

- Use zypper to install RPM packages on SLES (PA-2336)
- Add only-fails capability to beaker (BKR-1523)

# [4.2.0](https://github.com/voxpupuli/beaker/compare/4.1.0...4.2.0) - 2018.11.28

### Added

- `BEAKER_HYPERVISOR` environment variable to choose the beaker-hostgenerator hypervisor

### Changed

- Handling of vsh appended commands for cisco_nexus (BKR-1556)
- Acceptance tests: Add backoffs to other create_remote_file test

### Fixed

- Don't always start a new container with docker (can be reused between invocations of the provision and exec beaker subcommands) (BKR-1547)
- Recursively remove unpersisted subcommand options (BKR-1549)


# [4.1.0](https://github.com/voxpupuli/beaker/compare/4.0.0...4.1.0) - 2018.10.25

### Added

- `--preserve-state` flag will preserve a given host options hash across subcommand runs(BKR-1541)

### Changed

- Added additional tests for EL-like systems and added 'redhat' support where necessary
- Test if puppet module is installed in '/' and avoid stripping of path seperator

# [4.0.0](https://github.com/voxpupuli/beaker/compare/3.37.0...4.0.0) - 2018-08-06

### Fixed

- `host.rsync_to` throws `Beaker::Host::CommandFailure` if rsync call fails (BKR-463)
- `host.rsync_to` throws `Beaker::Host::CommandFailure` if rsync does not exist on remote system (BKR-462)
- `host.rsync_to` now check through configured SSH keys to use the first valid one
- Updated some `Beaker::Host` methods to always return a `Result` object

### Added

- Adds `Beaker::Host#chown`, `#chgrp`, and `#ls_ld` methods (BKR-1499)
- `#uninstall_package` host helper, to match `#install_package`
- `Host.uninstall_package` for FreeBSD
- Now easily check a command's exit status by calling `Result.success?()` for a simple, truthy result. No need to validate the exit code manually.

### Changed

- `#set_env` no longer calls `#configure_type_defaults_on`
- `beaker-puppet` DSL Extension Library has been formally split into a standard DSL Extension Library and removed as a dependency from Beaker. Please see our [upgrade guidelines](docs/how_to/upgrade_from_3_to_4.md).
- Beaker's Hypervisor Libraries have been removed as dependencies. Please see our [upgrade guidelines](docs/how_to/upgrade_from_3_to_4.md).

### Removed

- `PEDefaults` has been moved to `beaker-pe`

# [3.37.0](https://github.com/voxpupuli/beaker/compare/3.36.0...3.37.0) - 2018-07-11

### Fixed

- Exit early on --help/--version/--parse-only arguments instead of partial dry-run

### Added

- `Beaker::Shared::FogCredentials.get_fog_credentials()` to parse .fog credential files

### Changed

- `beaker-pe` is no longer automagically included. See [the upgrade guide](/docs/how_to/upgrade_from_3_to_4.md}) for more info
- `beaker-puppet` is no longer required as a dependency

# [3.36.0](https://github.com/voxpupuli/beaker/compare/3.35.0...3.36.0) - 2018-06-18

### Fixed

- Raise `ArgumentError` when passing `role = nil` to `only_host_with_role()` or `find_at_most_one_host_with_role()`
- Use `install_package_with_rpm` in `add_el_extras`

### Added

- Installation instructions for contributors
- Markdown formatting guidelines for `docs/`
- Glossary for project jargon in [`docs/concepts/glossary.md`](docs/concepts/glossary.md)
- Use AIX 6.1 packages everywhere for puppet6

# [3.35.0](https://github.com/voxpupuli/beaker/compare/3.34.0...3.35.0) - 2018-05-16

### Fixed

- Report accurate location of generated smoke test
- Accept comma-separated tests for exec subcommand

### Added

- Added optional ability to use ERB in nodeset YAML files

# [3.34.0](https://github.com/voxpupuli/beaker/compare/3.33.0...3.34.0) - 2018-03-26

### Fixed

- Recursively glob the tests directory

### Added

- Codename for Ubuntu 18.04 'Bionic'

# [3.33.0](https://github.com/voxpupuli/beaker/compare/3.32.0...3.33.0) - 2018-03-07

### Changed

- Use relative paths for beaker exec

# [3.32.0](https://github.com/voxpupuli/beaker/compare/3.31.0...3.32.0) - 2018-02-22

### Changed

- Fully qualify sles ssh restart cmd
- Deprecated deploy_package_repo methods
- Configuration of host type in host_prebuilt_steps

### Added

- Added missing beaker options for subcommand passthorugh

# [3.31.0](https://github.com/voxpupuli/beaker/compare/3.30.0...3.31.0) - 2018-01-22

### Changed

- Clean up ssh paranoid setting deprecation warnings

### Added

- Add macOS 10.13 support

# [3.30.0](https://github.com/voxpupuli/beaker/compare/3.29.0...3.30.0) - 2018-01-10

### Changed

- Use `host.hostname` when combining options host_hash with host instance options

### Removed

- `amazon` as a platform value

### Added

- Load project options from .beaker.yml

# [3.29.0](https://github.com/voxpupuli/beaker/compare/3.28.0...3.29.0) - 2017-11-16

### Added

- Adding default to read fog credentials

# [3.28.0](https://github.com/voxpupuli/beaker/compare/3.27.0...3.28.0) - 2017-11-01

### Fixed

- corruption of `opts[:ignore]` when using `rsync`

# [3.27.0](https://github.com/voxpupuli/beaker/compare/3.26.0...3.27.0) - 2017-10-19

### Added

- support amazon as a platform
- add codenames for MacOS 10.13 and Ubuntu Artful

# [3.26.0](https://github.com/voxpupuli/beaker/compare/3.25.0...3.26.0) - 2017-10-05

### Added

- concept of `manual_test` and `manual_step`

# [3.25.0](https://github.com/voxpupuli/beaker/compare/3.24.0...3.25.0) - 2017-09-26



\* *This Changelog was automatically generated by [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator)*
