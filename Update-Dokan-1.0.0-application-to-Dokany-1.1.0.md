#### Moving from Dokan 1.0.0 to 1.1.0:
`DokanMapStandardToGenericAccess` and `DokanMapKernelToUserCreateFileFlags` are now merged together.

`DesiredAccess` from `DokanMapStandardToGenericAccess` has been moved to `DokanMapKernelToUserCreateFileFlags` and can be retrieved with a pointer on the new `outDesiredAccess`.

See commit: https://github.com/dokan-dev/dokany/commit/0da77870161c101d3133fd76938951c200f12868