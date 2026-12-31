# Security Policy

## Introduction

AI has made it extremely easy to discover and report software bugs, which has
unfortunately created a perverse incentive for security researchers to promote
themselves or their specific LLMs by using AI with minimal effort to discover
and report issues (often pedantic, esoteric ones) in popular open source
software.  However, processing those reports still requires human labor, and
the asymmetry of labor between security researchers and open source maintainers
has become difficult or impossible for many projects, including this one, to
manage.

We care deeply about the security of libjpeg-turbo, but we also care deeply
about our ability to continue producing it and making it available for free.  A
security-related bug in a JPEG codec isn’t automatically exploitable and should
not be treated as such.  The flood of AI-generated, overly verbose, alarmist
security reports— the vast majority of which describe false positives or
incredibly pedantic issues that could never be encountered by a real
application— has overwhelmed our project’s resources.  Thus, we have had to
strike a balance with regard to vulnerability risk management.

This policy may not be consistent with some industry best practices, but
unfortunately, it is the only way our project can defend against the spate of
security researchers who treat every issue with libjpeg-turbo as a zero-day
emergency, irrespective of context.  That is the security equivalent of crying
“wolf.”  If everything is an emergency, then nothing is.

## Disclaimer

This security policy makes it possible to manage libjpeg-turbo on a limited
budget in the age of AI-assisted vulnerability discovery and reporting.  It is
not a guarantee of quality or an assumption of risk.  Per the
[libjpeg-turbo licenses](https://github.com/libjpeg-turbo/libjpeg-turbo/blob/main/LICENSE.md),
the authors and distributors do not warrant libjpeg-turbo to be free of
defects, nor do we accept any liability for undesirable consequences resulting
from your use of the software.

## Supported Versions

Fixes for security vulnerabilities are proactively applied to any applicable
branch/release series that is in the
[Next-Gen, Active, Maintenance, or Extended support category](https://libjpeg-turbo.org/DeveloperInfo/Versioning).

## What Is a Security Vulnerability?

A security vulnerability is a bug in an official, supported release of
libjpeg-turbo whereby an otherwise well-behaved calling program (that is, a
program that otherwise generates valid images using a valid API workflow) can
trigger a potentially exploitable failure (such as a buffer overrun or an
uninitialized read) in one of the libraries by passing malformed image data to
a public API function.

- If the calling program itself is malformed and could not work properly with
  any image, then its inevitable failure is not a security vulnerability.  Such
  issues will be investigated as opportunities for API hardening.

- If the issue affects only
  [Alpha/Evolving code](https://libjpeg-turbo.org/DeveloperInfo/Versioning) or
  has otherwise not officially been released, then it is not (yet) a security
  vulnerability.

- If the issue affects only an
  [EOL](https://libjpeg-turbo.org/DeveloperInfo/Versioning) branch/release
  series, then it is not a security vulnerability.  (Per above, fixes for
  security vulnerabilities are not proactively applied to EOL branches/release
  series.)

## What Is a High-Risk Security Vulnerability?

libjpeg-turbo considers a security vulnerability to be high-risk, and thus
worthy of private reporting, if:

- it can be triggered by a supported release of a downstream application, or
- it can be triggered by a common compression or decompression workflow, such
  as a workflow demonstrated by cjpeg or djpeg, that does not involve legacy
  features.

## Reporting a Security Vulnerability

High-risk security vulnerabilities, as defined above, should be reported
through
[private e-mail to the libjpeg-turbo project admin](https://libjpeg-turbo.org/About/Contact)
or through other private means, such as a downstream application’s private bug
tracker.  You can optionally encrypt the e-mail using the provided public GPG
key.

Otherwise, the vulnerability should be reported using a
[GitHub bug report](https://github.com/libjpeg-turbo/libjpeg-turbo/issues/new?template=bug-report.md)
with the provided bug report template.  This ensures that the issue is
searchable.

### Other reporting requirements

- Disclose the AI tools, if any, that were used to discover the issue, write
  the reproducer, and/or write the report.
  * If we know that the reproducer is AI-generated, then we can look for common
    AI hallucinations rather than waste time trying to reproduce the issue
    first.

- If AI was used, then sanity check the results extremely carefully.
  * AI is notorious for generating reproducers that blatantly abuse the libjpeg
    and TurboJPEG APIs, such as by failing to allocate enough buffer space to
    hold the output image.  Per above, if a program can never generate a valid
    output image regardless of input, then its failure is not a security
    vulnerability.  At worst, it is an opportunity for API hardening.

- Attach a minimal, human-readable reproducer that demonstrates how the issue
  can be triggered using public libjpeg-turbo API functions.

- Do not attach, send, or link to patches against libjpeg-turbo without
  discussing them first.
  * Per our project’s
    [contribution policy](https://github.com/libjpeg-turbo/libjpeg-turbo/blob/main/.github/CONTRIBUTING.md),
    we cannot safely accept or even review those patches if they were
    AI-generated.  If suggestions for fixing the issue are needed, then we will
    ask for them.

- Be as succinct as possible.
  * AI has a tendency to beat fifteen dead horses over five pages before
    reaching the point.  All we need is a summary of the symptoms and how to
    reproduce them.  If suggestions for diagnosing and scoping the issue are
    needed, then we will ask for them.
  * Do not use your report to defend your report.

- Security reports must originate from a human.  Automatic reporting from a
  bot/agent account is strictly forbidden and will result in the account being
  banned from our project.

## Disclosure

libjpeg-turbo is an open project.  The details of any issue reported against it
will be made public in the log entry of the commit that fixes the issue.  In
other words, our project does not embargo security reports or coordinate
disclosure.

## Credit

libjpeg-turbo makes every effort to credit significant original human
contributions.  (In fact, our licenses require that for code contributions.)
However, consistent with most other open source projects, no credit for issue
discovery and reporting has ever been provided in our change log or source
tree.

- Providing such credit for AI-assisted vulnerability discovery and reporting
  would support the aforementioned perverse incentive, encouraging security
  researchers to use our project to boost their profiles by being the first to
  disclose a vulnerability.
- In many cases, AI-assisted vulnerability discovery and reporting involves
  little more than writing an AI prompt and reviewing the results.  However,
  the libjpeg-turbo maintainer spends much more labor, usually unpaid labor,
  diagnosing, scoping, fixing, testing, and documenting the issue.
- In many cases, there is nothing novel about AI-assisted vulnerability
  discovery and reporting.  A duplicate security report is often received from
  another researcher before the initial report has even been processed.
- We cannot credit AI-generated patches against libjpeg-turbo because, per our
  project's
  [contribution policy](https://github.com/libjpeg-turbo/libjpeg-turbo/blob/main/.github/CONTRIBUTING.md),
  we cannot safely accept or even review them.
