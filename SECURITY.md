#OpenAMP Security Policy

## Purpose
This policy outlines how security issues in repos of the OpenAMP GitHub organization should be
reported, how they are handled, and what users can expect from the OpenAMP Project.

## Scope

OpenAMP does not ship products or deployable binaries; it supplies source code and reference
implementations only. 

Because the project team has very limited visibility into how the code is incorporated downstream
and very limited maintainer time, consumers of the OpenAMP code are responsible for implementing
any security fixes, mitigations, or processes that meet their own regulatory or product-specific
requirements. Organisations placing devices or software on the EU market under the CRA remain
accountable for performing their own risk and conformity assessments, generating and maintaining
any required SBOMs, and any other EU CRA compliance.

Fixes contributed for reported issues will be evaluated and merged on a reasonable-effort basis.
The OpenAMP project welcomes patches that improve CRA alignment, provided they do not impose an
unsustainable maintenance burden on the community.

Security support is limited to the next release: fixes will be added to the main branch of the
relevant repositories. Earlier versions remain available as-is, but do NOT receive security updates.

##Response targets 

Acknowledgement, assessment & publishing of advisories will occur on a reasonable-effort basis.
If you need a faster turnaround, please consider contributing a fix or maintaining a downstream fork.

##Reporting a Vulnerability
If you discover a security vulnerability in OpenAMP, please report it privately and responsibly:
open a confidential security issue on at https://github.com/OpenAMP/open-amp/security/advisories

Please include:
* If you/your company is reporting this issue under embargo so that you have time to provide a fix.
  If reported under embargo, OpenAMP will respect the reporter’s request for a limited time (up to 90 days),
  after which public disclosure may occur.
* A clear description of the vulnerability.
* Steps to reproduce the issue.
* Any relevant details (affected components and versions, possible impact, etc.)
* If an AI tool was used to discover the issue (Assisted-by: [Agent Name]:[Model Version] [Tool1] [Tool2])

GitHub How-to documentation on privately reporting a security vulnerability can be found [here](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately).

To keep this process safe and productive for everyone, all reports and related activities must comply
with the OpenAMP [Project code of conduct](https://www.openampproject.org/conduct).

## No Pre-disclosure List
OpenAMP does not maintain a pre-disclosure list or offer embargoed advisories to downstream users.

## Publication of Security Advisories

Advisories will be published at https://github.com/OpenAMP/open-amp/security/advisories.

Reported issues that are assessed to be purely theoretical and not applicable in any real hardware system
will be documented as “[Fix not planned]”.

## Limitations of Liability & No Legal Advice
This document is provided “AS IS” and does not constitute legal advice.  The OpenAMP project members make
no warranties regarding compliance with any law or regulation.  Use at your own risk.
