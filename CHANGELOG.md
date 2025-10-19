# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.2.0 - 19.10.2025

### Changed

* required python version
    * from `>=3.12` to `>=3.10`
* quartz2unix
    * `DataLossCause`
        * renamed `SECOND_NOT_ZERO` to `SECOND_WAS_NOT_ZERO`
        * renamed `YEAR_DEFINED` to `YEAR_WAS_DEFINED`
    * `Result`
        * renamed `Quartz2UnixResult` to `Result`

### Fixed

* quartz2unix
    * `convert()`
        * If dom is special character "L", `settings["dom_l_replacement"]` will be used for replacements.
        * If dom contains the special character "W", it will be removed.

### Added

*  quartz2unix
    * documentation

## 0.1.0 - 05.10.2025

* Initial version

### Added

* quartz2unix
    *  Converts a quartz cron expression to a unix cron expression.
