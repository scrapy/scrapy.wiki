# Best Practices

This page documents suggested best-practices for developers.

## Committing

To keep the commit history cleaner, it would be desirable to separate code-cleanups from actual new functionality:

1. a commit that adds the new functionality along with its new test,
1. a commit that improves the code styling (pep8, blank lines, line continuations, etc), and ideally do it for the whole module (if not done already).