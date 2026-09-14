# Terraform root deprecations in native tests

**Status**: blocked
**Started**: 2026-09-14
**Updated**: 2026-09-14
**Branch**: `agents/azure-avm-test-issue-investigation`

## Outcome

#121 cannot be resolved safely in Avm.Authoring without changing the
configuration Terraform evaluates. The work is blocked on:

- [hashicorp/terraform#39207](https://github.com/hashicorp/terraform/issues/39207),
  which asks `terraform test` to allow deprecated outputs when the selected root
  is a reusable module under test.
- [hashicorp/terraform#39208](https://github.com/hashicorp/terraform/issues/39208),
  which asks `terraform validate` for an explicit reusable-module context.

Until Terraform provides those semantics, modules whose root-oriented tests
need locals, resources, output sensitivity, or root variable
`expect_failures` must keep output deprecation in documentation rather than the
native `deprecated` argument.

## Checklist

- [x] Reproduce the root-module deprecation failure without a tools workaround.
- [x] Exercise root variable `expect_failures`, root local/resource assertions,
      output sensitivity, and a child consumer receiving native warnings.
- [x] Evaluate the isolated shadow-root hypothesis with the pinned HCL-aware
      transform instead of regex editing.
- [x] Reject the shadow-root implementation and remove the experimental code.
- [x] Record the upstream Terraform capabilities required to resume.
- [ ] Resume only after hashicorp/terraform#39207 and #39208 provide supported
      reusable-module behavior.

## Validation

- Terraform 1.15.8 negative control: direct root tests fail with
  `Root module output deprecated`.
- A child wrapper emits native input and output warnings, but does not preserve
  the root-only test surfaces described in #121.
- An experimental parser-backed shadow copy made the representative tests pass,
  but only by evaluating rewritten module source. That is not an acceptable
  equivalence guarantee for Avm.Authoring:
  - staging an individual submodule severs valid relative references to sibling
    modules, the repository root, and shared fixtures outside that submodule;
  - removing an attribute shifts later source lines, so Terraform diagnostics
    can point at temporary-copy coordinates rather than the checkout.
  The implementation and tests were therefore removed.
- The existing repository unit and component suites passed while evaluating the
  prototype. The focused real-Terraform integration reproduction also passed
  under the prototype and failed in the native negative control. These results
  support the boundary analysis; they do not justify shipping the workaround.

## Blockers or dependencies

Blocked on hashicorp/terraform#39207 and hashicorp/terraform#39208. The narrow
upstream requirement is an explicit reusable-module mode for `terraform test`
and `terraform validate` that permits deprecated outputs while preserving all
other validation, addressing, diagnostics, and warning behavior.
