---
uid: sds-resolved-streams
---

# Resolved streams

A resolved stream combines a stream's definition with the definition of its associated type. Use the resolved stream endpoint to inspect both together and understand the type information and settings SDS applies to that stream.

For endpoint details, request parameters, and resolved-stream response property definitions, see the [Get Resolved Stream API reference](xref:sds-streams#get-resolved-stream).

The resolved representation is especially useful when stream behavior is influenced by settings defined in multiple places. Instead of manually comparing the stream and type definitions, the resolved response shows the effective configuration SDS will use at read time.

Stream and type definitions can each contribute to behavior such as interpolation, extrapolation, and property-level rules. The resolved stream endpoint helps you verify the final result after SDS combines:

- Type-level defaults
- Stream-level settings
- Property-level overrides

This makes resolved streams a practical verification tool during design, troubleshooting, and migration.

## When to use a resolved stream

Use a resolved stream when you need to confirm how SDS will actually behave for a stream. This section highlights when checking the resolved view is faster than reviewing type and stream definitions separately.

- Inspect a stream and its associated type in one response.
- Check the effective type settings after type-level settings and stream or property overrides are applied.
- Troubleshoot unexpected stream configuration by reviewing the resolved representation.

## Common use cases

These examples show common moments where checking the resolved response can reduce guesswork and speed up validation.

- Validate effective behavior before querying data from a newly created stream.
- Confirm that a stream-specific override is applied as expected.
- Compare two streams that share a type to understand why they behave differently.
- Verify configuration after type updates, stream edits, or migration/import operations.
- Use the resolved response as part of interpolation and extrapolation analysis (see [Interpolation and extrapolation](xref:sds-interpolation-extrapolation)).

## Typical workflow

Use this workflow to move from configured intent to confirmed effective behavior. It provides a repeatable pattern for validating settings, identifying mismatches, and confirming that updates are applied correctly.

1. Retrieve the stream definition with [Get Stream](xref:sds-streams#get-stream).

    Use it to establish a baseline and confirm which settings were explicitly configured on the stream.

2. Retrieve the resolved definition with [Get Resolved Stream](xref:sds-streams#get-resolved-stream).

    Review the effective settings SDS applies after combining type defaults and overrides.

3. Compare the resolved settings with the expected behavior to identify mismatches before they appear in queries or interpolation.

4. If you find a mismatch, adjust the type-level settings using the appropriate endpoint in the [Types API reference](xref:sds-types), or update the stream with [Create Or Update Stream](xref:sds-streams#create-or-update-stream). Then retrieve the resolved definition again with [Get Resolved Stream](xref:sds-streams#get-resolved-stream) to confirm that the effective configuration reflects the change.

