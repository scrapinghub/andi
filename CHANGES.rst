Changes
=======

0.10.0 (unreleased)
-------------------

* Dropped support for Python 3.10.

0.9.0 (2026-09-17)
------------------

* Switched the license from BSD-3 to Apache 2.0.
* Added support for Python 3.15.
* Dropped support for Python 3.9.
* Added support for ``functools.partial()`` callables.
* Improved support for ``X | Y`` annotations.
* Improved support for unesolvable annotations.
* Type hint improvements.
* Linting and CI improvements.

0.8.0 (2025-10-03)
------------------

* Add support for Python 3.14.
* Move the build system to ``hatchling``.
* Explicitly re-export public names.
* Linting and CI improvements.

0.7.0 (2025-01-30)
------------------

* Drop support for Python 3.8, add support for Python 3.13.
* Non-typed and non-injectable parameters with a default value no longer
  trigger an error when building a plan.

0.6.0 (2023-12-26)
------------------

* Drop support for Python 3.5-3.7.
* Add support for dependencies that need to be built using custom callables.

0.5.0 (2023-12-12)
------------------

* Add support for dependency metadata via ``typing.Annotated`` (requires
  Python 3.9+).
* Add docs for overrides.
* Add support for Python 3.10-3.12.
* CI improvements.

0.4.1 (2021-02-11)
------------------

* Overrides support in ``andi.plan``

0.4.0 (2020-04-23)
------------------

* ``andi.inspect`` can handle classes now (their ``__init__`` method
  is inspected)
* ``andi.plan`` and ``andi.inspect`` can handle objects which are
  callable via ``__call__`` method.

0.3.0 (2020-04-03)
------------------

* ``andi.plan`` function replacing ``andi.to_provide``.
* Rewrite README explaining the new approach based in ``plan`` method.
* ``andi.inspect`` return non annotated arguments also.

0.2.0 (2020-02-14)
------------------

* Better attrs support (workaround issue with string type annotations).
* Declare Python 3.8 support.
* More tests; ensure dataclasses support.

0.1 (2019-08-28)
----------------

Initial release.
