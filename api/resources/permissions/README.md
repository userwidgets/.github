# Permissions

## Permission tree

Permissions are hierarchical dot-separated paths. A grant at a node grants
that path and every descendant. For example, `document` grants
`document.read`, `document.write`, and other document operations.

Segments are non-empty, at most 64 characters, and paths contain at most 32
segments. Dots separate segments and cannot appear inside a segment.
