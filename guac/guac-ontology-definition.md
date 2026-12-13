---
layout: page
title: GUAC ontology definition
permalink: /guac/guac-ontology-definition/
redirect_from: /guac-ontology-definition/
parent: How GUAC works
nav_order: 3
---

# GUAC Ontology Definitions

This document provides some insights into how the GUAC ontology was defined.

For a comprehensive and up-to-date listing of the GUAC ontology, please refer to
the [GraphQL documentation]({{ site.baseurl }}{%link guac/graphql.md %}).

## Overview

The [GUAC Onlotogy]({{ site.baseurl }}{%link guac/guac-ontology.md %}) document
defines the 3 structures as the software tree, evidence tree, and actor tree.

- **Software Tree:** A factual structure that describes software entities. They
  communicate both physical (e.g. artifact and hashes) and logical (e.g. pURL)
  views, and are an extension of the idea of factual software identifiers nodes
  as described in
  [GUAC Identity Problem Design Doc](https://docs.google.com/document/d/1BUEi7q2i-KXlAhsh1adYvL1fkWN-q8FrgLyEre7c5kg/edit?resourcekey=0-02sC5-9IbTfwJckze_CDQw)(Issue
  [#217](https://github.com/guacsec/guac/issues/217)).
- **Evidence Tree:** A structure to communicate claims about nodes in a software
  tree and tie them to the actor tree. All claims are considered skeptical and
  need to be evaluated based on observing their evidence (through linking with
  the actor tree).
- **Actor Tree:** A structure to model trust and trust relationships.

## GUAC software tree

We first have to define the software tree and components. This can be broken
into: pURL, source, artifact, builder, OSV, GHSA, and CVE.

For a comprehensive and up-to-date listing of the GUAC ontology, please refer to
the [GraphQL documentation]({{ site.baseurl }}{%link guac/graphql.md %}).

### Package (Pkg)

This is based on the [purl-spec](https://github.com/package-url/purl-spec) and
defined as: **scheme:type/namespace/name@version?qualifiers#subpath**. The
definition for each component is:

- **Scheme** (Required): The URL scheme with the constant value of "pkg". One of
  the primary reasons for this single scheme is to facilitate the future
  official registration of the "pkg" scheme for package URLs.
- **Type** (Required): The package "type" or package "protocol" such as maven,
  npm, nuget, gem, pypi, etc.
- **Namespace** (Optional): Type-specific, name prefix such as a Maven groupid,
  a Docker image owner, a GitHub user, or an organization.
- **Name** (Required): Name of the package.
- **Version** (Optional): Version of the package.
- **Qualifiers** (Optional): Type-specific, extra qualifying data for a package
  such as an OS, architecture, a distro, etc.
- **Subpath** (Optional): Extra subpath within a package, relative to the
  package root.

It was decided that mapping to hashes as leaf nodes should not be part of the
software tree and should be linked via an attestation/evidence tree. This is due
to the fact that saying a package has an occurrence of an artifact with hash is
an opinion, and software trees need to remain factual. For example, an SBOM may
contain an entry that says "pkg://abc" has hash "sha256:def", however, this may
be incorrect - and thus GUAC providing the ability to raise counterfactuals
becomes important _if_ there is a conflict of two trusted document metadata.

### Source

Source is used to define the location of the software artifact. Similar to the
purl spec this is defined as:

- **Type:**: Version control system type (git/svn/cvs).
- **Namespace**: Location of the repo (github/gitlab/bitbucket).
- **Name**: URL to the repo.
- **Qualifier**: Tag or commit.

### Artifact

Artifact contains the hash of the software component.

### Builder

Builder is the component that built the artifact (for example GitHub actions,
FRSCA). This contains the URI of the builder.

### [OSV](https://osv.dev/) or Open Source Vulnerability

OSVs contain the OSV ID that can be mapped to a GHSA or CVE.

### GHSA - GitHub Security Advisory

GHSA contains a GHSA ID that maps to the
[GitHub Advisory Database](https://github.com/advisories).

### CVE - Common Vulnerabilities and Exposures

CVE contains a CVE ID.

A visualization of some of the above software trees would look like:

![Visualization of software trees](../assets/images/softwaretreevis.png)

## GUAC Evidence Tree

An evidence tree would then create attestations/actions against nodes of a
software tree and link them to each other and to nodes in the actor tree. We
note that attestations/actions represented as evidence trees can be overlaid not
only on leaf nodes. For example, an attestation may be on all software versions,
and thus may be applied upon the software tree representation of the pURL:
pkg://pypi/requests, instead of doing it on a particular version number. This
also applies to the representation of the source where the name and qualifier
(containing the tag/commit) may be used for the attestation.

The evidence tree predicates include:

**IsDependency:**

- **Description**: Attestation that a package depends on another package
- **Subject**:
  - pkg
- **Object**:
  - dependencyPackage ( pkg, must be a PackageVersion )
- **Properties**:
  - dependencyType ( enum: DIRECT, INDIRECT, UNKNOWN )
  - justification ( string )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**IsOccurrence:**

- **Description**: Attestation that links an artifact to a package or source it
  originates from
- **Subject**:
  - pkg or source
- **Object**:
  - artifact
- **Properties**:
  - justification ( string )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**HasSourceAt:**

- **Description**: Attestation that a package is built from a given source
  repository
- **Subject**:
  - pkg
- **Object**:
  - source
- **Properties**:
  - knownSince ( time )
  - justification ( string )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**HasSBOM:**

- **Description**: Attestation that a package or artifact has an SBOM
- **Subject**:
  - pkg or artifact
- **Properties**:
  - uri ( string )
  - algorithm ( string )
  - digest ( string )
  - downloadLocation ( string )
  - knownSince ( time )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )
  - includedSoftware ( list of packages or artifacts )
  - includedDependencies ( list of IsDependency )
  - includedOccurrences ( list of IsOccurrence )

**HasSLSA:**

- **Description**: Attestation that an artifact has a SLSA provenance
  attestation, including the builder and the materials it was built from
- **Subject**:
  - artifact
- **Object**:
  - builtBy ( builder )
  - builtFrom ( list of artifacts )
- **Properties**:
  - buildType ( string )
  - slsaPredicate ( list of key/value pairs )
  - slsaVersion ( string )
  - startedOn ( time, optional )
  - finishedOn ( time, optional )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**CertifyScorecard:**

- **Description**: Attestation attaching an OpenSSF Scorecard analysis to a
  source repository
- **Subject**:
  - source
- **Properties**:
  - checks ( list of check/score pairs )
  - aggregateScore ( float )
  - timeScanned ( time )
  - scorecardVersion ( string )
  - scorecardCommit ( string )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**CertifyVuln:**

- **Description**: Attestation attaching vulnerability scan information to a
  package. If no vulnerability was detected, the vulnerability is recorded with
  the NoVuln type
- **Subject**:
  - pkg
- **Object**:
  - vulnerability ( or NoVuln )
- **Properties**:
  - metadata ( ScanMetadata )

**ScanMetadata:**

- **Description**: Metadata attached to a CertifyVuln attestation, describing
  the scanner process that created it
- **Properties**:
  - timeScanned ( time )
  - dbUri ( string )
  - dbVersion ( string )
  - scannerUri ( string )
  - scannerVersion ( string )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**VulnerabilityMetadata:**

- **Description**: Attestation that a vulnerability has a related score. A
  vulnerability can have multiple scores in various frameworks
- **Subject**:
  - vulnerability
- **Properties**:
  - scoreType ( enum: CVSSv2, CVSSv3, CVSSv31, CVSSv4, EPSSv1, EPSSv2, OWASP,
    SSVC )
  - scoreValue ( float )
  - timestamp ( time )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**CertifyVEXStatement:**

- **Description**: Attestation attaching a VEX statement to a package or
  artifact to clarify the impact of a specific vulnerability. The NoVuln type is
  not valid for VEX statements
- **Subject**:
  - pkg or artifact
- **Object**:
  - vulnerability
- **Properties**:
  - status ( enum: NOT_AFFECTED, AFFECTED, FIXED, UNDER_INVESTIGATION )
  - vexJustification ( enum: COMPONENT_NOT_PRESENT, VULNERABLE_CODE_NOT_PRESENT,
    VULNERABLE_CODE_NOT_IN_EXECUTE_PATH,
    VULNERABLE_CODE_CANNOT_BE_CONTROLLED_BY_ADVERSARY,
    INLINE_MITIGATIONS_ALREADY_EXIST, NOT_PROVIDED )
  - statement ( string )
  - statusNotes ( string )
  - knownSince ( time )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**CertifyGood:**

- **Description**: Attestation that a package, source, or artifact is considered
  good
- **Subject**:
  - pkg, source, or artifact
- **Properties**:
  - justification ( string )
  - knownSince ( time )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**CertifyBad:**

- **Description**: Attestation that a package, source, or artifact is considered
  bad
- **Subject**:
  - pkg, source, or artifact
- **Properties**:
  - justification ( string )
  - knownSince ( time )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**CertifyLegal:**

- **Description**: Attestation attaching legal information (declared and
  discovered licenses) to a package or source
- **Subject**:
  - pkg or source
- **Object**:
  - declaredLicenses ( list of licenses )
  - discoveredLicenses ( list of licenses )
- **Properties**:
  - declaredLicense ( string )
  - discoveredLicense ( string )
  - attribution ( string )
  - justification ( string )
  - timeScanned ( time )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**PkgEqual:**

- **Description**: Attestation claiming that two packages are similar
- **Subject**:
  - pkg ( two packages )
- **Properties**:
  - justification ( string )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**HashEqual:**

- **Description**: Attestation claiming that two artifacts are identical
- **Subject**:
  - artifact ( two artifacts )
- **Properties**:
  - justification ( string )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**VulnEqual:**

- **Description**: Attestation linking two vulnerabilities together as being
  equal. The NoVuln type is not valid for VulnEqual
- **Subject**:
  - vulnerability ( two vulnerabilities )
- **Properties**:
  - justification ( string )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**PointOfContact:**

- **Description**: Attestation recording how to get in touch with the person or
  people responsible for a package, source, or artifact
- **Subject**:
  - pkg, source, or artifact
- **Properties**:
  - email ( string )
  - info ( string )
  - since ( time )
  - justification ( string )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

**HasMetadata:**

- **Description**: Attestation that a package, source, or artifact has a certain
  attested property (key) with a value
- **Subject**:
  - pkg, source, or artifact
- **Properties**:
  - key ( string )
  - value ( string )
  - timestamp ( time )
  - justification ( string )
  - origin ( string )
  - collector ( string )
  - documentRef ( string )

For a list of all predicates, please refer to the [GraphQL
documentation]({{ site.baseurl }}{%link guac/graphql.md %}).

## GUAC Actor Tree (Not in v0.1 BETA)

The structure of the trust ontology is one of either delegation (e.g.
certificate authorities), or one of a web of trust (e.g. pgp). These were the
two topologies of trust that encapsulate the most common trust models.

We determined there to be 3 different dimensions of trust of action:

- **Identity**: Do I trust verification of the entity that has made this claim?
- **Capability**: Do I trust the entity to assert that claim?
- **Subject**: Do I trust that the entity is an authority to such a claim?

Then we decided to start with the following:

- **Structure:** Only interested in the leaf nodes of a trust ontology.
- **Reasoning:** We only care about the identity for the GUAC BETA, and
  capabilities as far as intrinsic protocols allow the expressiveness of (x509
  expiry and key capabilities).

The way to do this is to have identity nodes as part of the "Actor Tree" be
singletons represented by a URI with information on whether or not they've been
verified. These URIs would be validated with the root of trust via trust oracle,
which would use a trust config per GUAC instance to verify the signatures and
provide a URI that can be used to make trust decisions. This is building upon
the proposal as in the "Trust Policy" section of this document:
[GUAC Identity Problem Design Doc](https://docs.google.com/document/d/1BUEi7q2i-KXlAhsh1adYvL1fkWN-q8FrgLyEre7c5kg/edit?resourcekey=0-02sC5-9IbTfwJckze_CDQw#heading=h.h9kfextfhlqn),
and discussed as part of
[this issue](https://github.com/guacsec/guac/issues/75).

This would look like the following from a topological perspective. However,
since they are singleton nodes, they can be stored as URIs in each evidence node
and can be de-normalized if there is a need to optimize queries.

![Actor tree diagram](../assets/images/3trees.png)
