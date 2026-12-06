CHANGES
*******

1.0.1 (unreleased)
------------------

- Nothing changed yet.


1.0.0 (2026-12-06)
------------------

- Use ``manager.get().isRetryableError(e)`` method instead of private
  method ``manager.manager._retryable(ex_type, ex_value)``.

- Add ``transaction`` stubs internally under ``stubs/transaction``.

- Check the internal ``transaction`` stubs against the installed ``transaction``
  with ``stubtest``. This runs in CI as an extra ``tox`` env under Python 3.14.

- Add type annotations and integrate ``mypy`` and ``pyright``.

- Switch to ``pyproject.toml`` based project setup.

- Switch to ``src-layout`` based file structure.

- Switch to native namespace package defined in PEP 420.

- Add support for Python 3.11 - 3.15.

- Drop support for Python below 3.11.

- Support Pypy 3.12.

- Switch from black, flake8, isort and pyupgrade to Ruff_ linter and formatter.

  .. _Ruff: https://docs.astral.sh/ruff

- Replace ``pre-commit`` integration with our custom tracked
  pre-commit git hook for Ruff checks on staged Python files.

- Fix linting and formatting errors.

- Update ``README.rst`` and rename ``CHANGES.txt`` to ``CHANGES.rst``.

- Remove coveralls integration.

- Use GitHub Actions for CI.

- Adjust the deployment strategy:
  
  * Move the Pypi upload from ``zest.release`` to ``gh-actions``.

  * Use ``v`` + version as release tags like ``v1.0.0``.

  * So we still use ``zest.release`` but without publishing to Pypi.
    The Pypi upload is triggered by pushing the new release tag to GitHub.
    This happens in the Release workflow in ``.github/workflows/release.yml``.
    With this workflow we get Trusted Publishing with short-lived OIDC tokens
    that PyPI issues to one specific repository, workflow file and environment (``pypi``).
    We also get PEP 740 provenance and can set required reviewers for the environment
    and a ruleset who can create release tags and trigger releases.

- Make an overall cleanup.


0.9 (2018-10-29)
================

- Fixes incompatibility with transaction 2.4.0.

  In transaction 2.4.0 some internal APIs we use have changed. As a result,
  we've hade to make a small change. As there's probably no need to keep
  an old transaction release around we dropped support for transaction < 2.4.0.

  If you have a good reason why we should support an old transaction release
  with the latest more.transaction, let us know - it could be done, though
  there should be tests verifying multiple transaction releases against
  more.transaction.

  See https://github.com/zopefoundation/transaction/pull/68

0.8 (2016-12-28)
================

- Fixes incompatibility with latest transaction release in combination with
  Python 2.7. See https://github.com/morepath/more.transaction/issues/8

- Add Python 3.5 and make it the default test environment.

- Clean up meta data.

- Fix `#6`_: ``userid`` not taken properly.

.. _#6: https://github.com/morepath/more.transaction/issues/6


0.7 (2016-07-18)
================

- Use a new ``request.reset`` API introduced by Morepath 0.15 to reset
  the request so that a transaction can be properly
  retried. Previously ``more.transaction`` was using internal Morepath
  APIs to reset the request, which failed after a change in Morepath
  0.15.

- Discovered a bug: request resetting wasn't working properly with
  mounted applications. This is fixed in Morepath's new
  ``request.reset`` method, which we now use.

- Replaced custom exception re-raise machinery with a ``raise``
  statement with no arguments.  That was legacy code from
  ``pyramid_tm`` when they were using a context manager instead of a
  ``try...except`` statement.

  See https://github.com/morepath/more.transaction/issues/7

- Update test suite to take advantage of Morepath 0.15.

- Remove Python 2.5 syntax.

0.6 (2016-04-06)
================

- Adds compatibility with Morepath 0.13.

0.5 (2015-08-17)
================

- Fixes transaction retries not working for paths with more than one variable.

  This bug had no effect on applications using the default more.transaction
  settings. The bug only concerned applications using an ``attempts`` setting
  greater than 1.

  See https://github.com/morepath/more.transaction/issues/3

0.4 (2015-01-06)
================

- Rename ``transaction_app`` to ``TransactionApp`` to be consistent
  with modern class naming in Morepath. Still provide
  ``transaction_app`` for backwards compatibility.

- Modify ``setup.py`` to use ``io.open`` instead of ``open`` to
  include the README and the CHANGELOG and hardcode UTF-8 so it works
  on all versions of Python with all default encodings.

0.3 (2014-11-03)
================

- Compatibility fixes for Morepath 0.7.

0.2 (2014-11-01)
================

- Adjustments to work with Morepath 0.4 and later. (long overdue release,
  thanks Denis Krienbühl for helping me find out!)

0.1 (2014-04-08)
================

- Initial public release.
