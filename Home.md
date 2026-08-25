Welcome to the infrastructure-ezmlm-idx wiki!

This repository holds the ezmlm code as it's used for some ASF services. It is a fork of https://github.com/bruceg/ezmlm-idx . It avoids some in-progress work that was committed to that upstream's main branch but never released, and adds some changes that are relevant to our situation.

# Branching

This repository's 'main' branch holds the current version of the code. Changes should be proposed as pull requests to the 'main' branch, and are deployed to production after being merged to the main branch.

# Testing

Ideally proposed changes should come with changes to the ezmlm test suite.

# Integration testing and deploying

ASF-internal documentation on integration testing and deployment can be found at https://cwiki.apache.org/confluence/spaces/INFRA/pages/449285354/ezmlm-idx+patches+updates+testing+framework (private).