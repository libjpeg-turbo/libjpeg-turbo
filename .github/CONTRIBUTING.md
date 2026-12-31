Contributing to libjpeg-turbo
=============================

libjpeg-turbo is a stable and mature product with a worldwide reach, it is an
ISO/ITU-T reference implementation of the JPEG standard, and its maintainer
does not earn a salary for maintaining it.  Thus, our project has always had
a limited ability to accept outside code contributions.

However, as of 2027, most of libjpeg-turbo's user-facing feature set, including
its public APIs and the underlying library architecture, has been frozen for
the foreseeable future.  Justifications:

- The flood of AI-generated bug reports— the vast majority of which describe
  false positives or incredibly pedantic issues that could never be encountered
  by a real application— has overwhelmed our project’s resources, and putting
  it into maintenance mode is the only financially and logistically sustainable
  solution.
- The maintenance of libjpeg-turbo has primarily been subsidized by funded
  development of new features, but AI-generated code has undercut the ability
  to secure funded development contracts.
- There is a sense within the community that, in the age of AI-assisted
  vulnerability discovery, it is time to transition away from C data parsers.

We will continue to fix bugs in libjpeg-turbo and, if funding allows, implement
non-disruptive enhancements (including compatibility fixes, SIMD enhancements,
or other changes that are unlikely to introduce new security-related issues.)
However, we feel that the best path forward for our project, given the current
technical and financial realities, is for it to become a hyper-stable reference
codec for existing C/C++ applications and those wishing to build new JPEG
codecs or wrappers in memory-safe languages.

Please file a
[GitHub bug report](https://github.com/libjpeg-turbo/libjpeg-turbo/issues/new?template=bug-report.md)
or a
[GitHub feature request](https://github.com/libjpeg-turbo/libjpeg-turbo/issues/new?template=feature-request.md)
to discuss an issue or proposed enhancement.

Do not attach, send, or link to patches against libjpeg-turbo without
discussing them first.  Per below, we cannot safely accept or even review those
patches if they were AI-generated, but we will consider human-developed patches
that implement bug fixes or non-disruptive enhancements.

Pull Requests
-------------

This project does not allow unsolicited pull requests.  If, after discussing a
proposed code contribution with the project maintainer, a pull request is
warranted, then you will be given access to the pull request system.

Use of AI
---------

No code or other content in the libjpeg-turbo source tree was generated, in
whole or in part, using AI tools.

Because it is impossible to know what source material was used to train a
particular AI model, it is impossible to know whether placing AI-generated code
and other content under libjpeg-turbo's open source licenses would violate
someone else's copyright.  At best, it is a legal gray area.  For that reason
and others, this project does not accept any contributions intended for
inclusion in the libjpeg-turbo source tree that were generated, in whole or in
part, using AI tools.
