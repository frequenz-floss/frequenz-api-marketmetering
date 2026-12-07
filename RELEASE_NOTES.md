# Frequenz Market Metering API Release Notes

## Summary

This release only fixes documentation. No field, enum value, or message changed.

## Upgrading

<!-- Here goes notes on how to upgrade from previous versions, including deprecations and what they should be replaced with -->

## New Features

<!-- Here goes the main new features and examples or instructions on how to use them -->

## Bug Fixes

- Fixed several comments that described old sample revision rules. The service now accepts a sample revision lower than the one already stored, and keeps it in the history instead of rejecting it. `REVISION_TOO_OLD` stays in the API for compatibility, but the service no longer returns it.
