# Changelog

## v1.7.0 - 2026-12-11

### Highlights
* Feature: Paginated evaluation of queries via cursors
* Feature: RDFS Inference **_(experimental)_**
* Fix: The debug log does not grow indefinitely and can now be managed by external tools
* Other various fixes and improvements

### Compatibility
This release **is** POBR compatible with the previous release.

### Full Notes

#### frontend

- feat: built-in pagination
- feat: RDFS inferencing
- enhancement: MCP improvements (tool cancellation and removal of 2024 protocol)
- fix: infinite debug log growth
- fix: various kubernetes related issues
- fix: debug-log rotation

#### libtentris

- fix: reject invalid insertions, destruction of node storage  and wrong function name