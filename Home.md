Welcome to the infrastructure-ezmlm-idx wiki!

This repository holds the ezmlm code as it's used for some ASF services. It is a fork of https://github.com/bruceg/ezmlm-idx . It avoids some in-progress work that was committed to that upstream's main branch but never released, and adds some changes that are relevant to our situation.

# Branching

This repository's 'main' branch holds the current version of the code. Changes should be proposed as pull requests to the 'main' branch, and are deployed to production after being merged to the main branch.

# Testing

Ideally proposed changes should come with changes to the ezmlm test suite.

Acceptance testing can be done by building the updated code on the mailserver, and pointing the qmail configurations of specific testing lists to this updated version of ezmlm.

# Deploying

After acceptance testing, the new version can be deployed by updating the version commit in the Puppet configuration of the mailserver.