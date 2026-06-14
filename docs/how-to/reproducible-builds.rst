#####################
 Reproducible Builds
#####################

This guide shows how to produce `reproducible <https://reproducible-builds.org/>`_ source distributions and wheels with
build: builds whose artifacts are byte-for-byte identical when run again from the same source.

Because build is a `build frontend <https://packaging.python.org/en/latest/glossary/#term-Build-Frontend>`_, it does not
write the bytes of your sdist or wheel — your **build backend** (setuptools, hatchling, flit-core, …) does. build's role
is to create a clean environment, forward the right inputs, and invoke the backend. Reproducibility is therefore a shared
responsibility:

- **build** gives you a reproducible *environment* (isolation), forwards ``SOURCE_DATE_EPOCH`` and other variables to the
  backend unchanged, and reports the hashes of what was produced.
- **your backend** is responsible for reproducible *output* — stable file ordering, normalised permissions, and honouring
  ``SOURCE_DATE_EPOCH`` for embedded timestamps.

.. note::

    "Reproducible" has two senses. Isolation makes builds reproducible in the sense that they no longer depend on whatever
    happens to be installed in your environment. Byte-for-byte reproducibility across time and machines is stronger: it
    also needs pinned build dependencies, a backend that normalises timestamps, and a consistent Python version and
    platform. This guide covers both.

See :doc:`../explanation/how-it-works` for the underlying model.

*********************************
 Configuring reproducible builds
*********************************

Normalising timestamps with SOURCE_DATE_EPOCH
=============================================

`SOURCE_DATE_EPOCH <https://reproducible-builds.org/docs/source-date-epoch/>`_ is a standardised environment variable
holding a Unix timestamp. It is **not** consumed by build — build forwards it unchanged to the backend subprocess (see
:doc:`../explanation/how-it-works`), and backends that implement the convention use it to stamp files inside the archive
instead of the current time. Without it, archives embed "now", so two builds from identical source differ.

Set it from your version control system so the value is deterministic and tied to the commit:

.. code-block:: console

    $ export SOURCE_DATE_EPOCH=$(git log -1 --pretty=%ct)
    $ python -m build

On Windows, use ``set SOURCE_DATE_EPOCH=...`` in ``cmd`` or, in PowerShell:

.. code-block:: console

    > $env:SOURCE_DATE_EPOCH = git log -1 --pretty=%ct
    > python -m build

.. note::

    Whether the variable has any effect depends on the backend. setuptools, hatchling and flit-core all honour
    ``SOURCE_DATE_EPOCH``; for other backends, check their documentation. build itself never reads or modifies the value.

Pinning build dependencies
==========================

By default build runs in an `isolated environment
<https://packaging.python.org/en/latest/glossary/#term-Isolated-Build>`_ and installs the dependencies listed in
``[build-system] requires``. Those entries are *specifiers*, so the installer resolves each one to the newest compatible
release **at build time**. A backend release between two builds can change the output even when your source has not.

For reproducible output, pin the backend (and any build-time plugins) to exact versions:

.. code-block:: toml

    [build-system]
    requires = ["hatchling == 1.27.0"]
    build-backend = "hatchling.build"

build prints the resolved versions it installed after each isolated build, so you can confirm what was used:

.. code-block:: console

    $ python -m build --wheel
    * Installed build dependency versions:
      - hatchling==1.27.0
    ...

.. tip::

    To pin *transitive* build dependencies without editing ``requires``, point the installer at a constraints file. With
    the default pip installer build forwards ``PIP_*`` variables, so ``PIP_CONSTRAINT`` applies to the isolated install:

    .. code-block:: console

        $ PIP_CONSTRAINT=build-constraints.txt python -m build

    With ``--installer=uv`` use ``UV_CONSTRAINT`` instead. See :doc:`../reference/environment-variables`.

Per-backend reproducibility settings
====================================

Anything beyond environment and dependencies — file ordering, timestamps, permissions — is the backend's job and is
configured in *its* section of ``pyproject.toml``, not by build. Consult your backend:

.. tab:: setuptools

    Honours ``SOURCE_DATE_EPOCH`` for sdist and wheel timestamps. See the `setuptools documentation
    <https://setuptools.pypa.io/en/latest/userguide/index.html>`_.

.. tab:: hatchling

    Produces reproducible builds by default and reads ``SOURCE_DATE_EPOCH``; the behaviour is configurable under
    ``[tool.hatch.build]``. See the `Hatch documentation <https://hatch.pypa.io/latest/config/build/>`_.

.. tab:: flit-core

    Normalises file metadata to produce reproducible archives. See the `Flit documentation
    <https://flit.pypa.io/en/stable/>`_.

*****************************
 Verifying artifact hashes
*****************************

build can emit a machine-readable description of what it produced, including a SHA-256 hash of each artifact, with
``--report PATH``. This is the supported way to obtain hashes — the filenames encode version and tags and are not known
ahead of time.

.. code-block:: console

    $ python -m build --report build-report.json
    $ jq -r '.artifacts[] | "\(.hashes.sha256)  \(.name)"' build-report.json

Each entry records the artifact ``name``, ``path``, ``kind`` (``sdist`` or ``wheel``), ``size`` and ``hashes``. See
:doc:`../reference/cli` for the full schema.

.. note::

    ``--report`` cannot be combined with ``--metadata``. Write the report to a path **outside** the output directory so
    tools that upload ``dist/*`` wholesale do not trip over it.

Comparing two builds
====================

To check that a project builds reproducibly, build it twice into separate directories and compare the hashes. Set
``SOURCE_DATE_EPOCH`` so embedded timestamps match:

.. code-block:: console

    $ export SOURCE_DATE_EPOCH=$(git log -1 --pretty=%ct)
    $ python -m build --outdir dist/run1 --report run1.json
    $ python -m build --outdir dist/run2 --report run2.json
    $ jq -rS '.artifacts[] | "\(.hashes.sha256)  \(.name)"' run1.json | sort > run1.sha
    $ jq -rS '.artifacts[] | "\(.hashes.sha256)  \(.name)"' run2.json | sort > run2.sha
    $ diff run1.sha run2.sha && echo "byte-for-byte reproducible"

If the hashes differ, the artifacts are not reproducible yet; the metadata checks below help locate the cause.

Computing hashes manually
=========================

When you already have artifacts and just want their digests, hash them directly. This is portable and needs no extra
tools:

.. code-block:: console

    $ python -c "import hashlib,sys; [print(hashlib.sha256(open(f,'rb').read()).hexdigest(), f) for f in sys.argv[1:]]" dist/*

On systems that provide it, ``sha256sum dist/*`` works too.

*******************************************
 Building consistently across environments
*******************************************

Isolated builds with pinned dependencies
========================================

For most projects the simplest path to consistency is the default isolated build combined with pinned ``requires`` (see
above). Isolation guarantees the build ignores whatever is installed locally, and pinning guarantees the same backend
versions on every machine. This is the recommended approach for CI and releases.

Non-isolated builds against a locked environment
================================================

When you need exact control over every installed version — for example a distribution packager, an air-gapped build, or
a fully locked CI pipeline — pre-install a pinned set of build dependencies and pass ``--no-isolation``:

.. code-block:: console

    $ pip install -r build-requirements.lock
    $ export SOURCE_DATE_EPOCH=$(git log -1 --pretty=%ct)
    $ python -m build --no-isolation

Under ``--no-isolation`` build installs nothing; it verifies the declared dependencies are already present in the
interpreter running it and errors otherwise (pass ``--skip-dependency-check`` to bypass). The whole environment, not just
declared dependencies, is visible to the backend, so the lock file is what makes the build reproducible. See
:doc:`basic-usage` and :doc:`ci-cd` for ready-made CI snippets.

Factors build cannot control
============================

Even with pinned dependencies and ``SOURCE_DATE_EPOCH``, some inputs affect the result and live outside build:

- **Python version** — different interpreters can change bytecode and metadata; pin it in CI.
- **Platform** — wheels with compiled extensions are platform-specific by design; only pure-Python wheels are portable
  across platforms.
- **The backend** — file ordering and permissions inside the archive are the backend's responsibility.
- **Locale and timezone** — some backends are sensitive to these; a fixed ``LC_ALL`` and ``TZ`` removes the variation.

*******************************
 Inspecting artifact metadata
*******************************

The two checks below confirm that a wheel's metadata is what you expect and help explain why two builds differ.

Reading METADATA
================

``--metadata`` prints a wheel's core metadata as JSON. Built from a source tree it prepares metadata without a full
build; pointed at an existing ``.whl`` it reads the ``METADATA`` file straight from the archive without building anything:

.. code-block:: console

    $ python -m build --metadata
    $ python -m build --metadata dist/mypackage-1.0.0-py3-none-any.whl

Chain it with a report to inspect exactly the wheel you just built:

.. code-block:: console

    $ python -m build --report build-report.json
    $ python -m build --metadata "$(jq -r '.artifacts[] | select(.kind=="wheel") | .path' build-report.json)"

Inspecting RECORD
=================

``RECORD`` is the wheel's manifest: one line per installed file with its hash and size. The backend generates it, so
build has no dedicated command for it, but it is a plain file in the ``.dist-info`` directory of the wheel (a zip
archive). List the archive and print ``RECORD`` with the standard library:

.. code-block:: console

    $ python -m zipfile -l dist/mypackage-1.0.0-py3-none-any.whl
    $ python -c "import sys,zipfile; z=zipfile.ZipFile(sys.argv[1]); n=next(x for x in z.namelist() if x.endswith('.dist-info/RECORD')); sys.stdout.write(z.read(n).decode())" dist/mypackage-1.0.0-py3-none-any.whl

When two builds produce different artifact hashes, comparing ``METADATA`` and the per-file hashes in ``RECORD`` between
them pinpoints whether the difference is in the metadata or in a specific shipped file.

Cross-checking with external tools
==================================

These ecosystem tools validate artifacts more thoroughly than build does and pair well with the checks above:

- `twine check dist/* <https://twine.readthedocs.io/>`_ validates that the rendered metadata is well-formed before you
  upload.
- `check-wheel-contents <https://github.com/jwodder/check-wheel-contents>`_ inspects wheel contents and ``RECORD`` for
  common mistakes.

**********
 See also
**********

- :doc:`../explanation/how-it-works` for the build process, isolation, and environment variable handling
- :doc:`../reference/cli` for the ``--report`` schema and ``--metadata`` behavior
- :doc:`../reference/environment-variables` for ``SOURCE_DATE_EPOCH`` and the ``PIP_*`` variables build forwards
- :doc:`ci-cd` for building and verifying packages in CI
- :doc:`basic-usage` for ``--no-isolation`` and other common workflows
- `reproducible-builds.org <https://reproducible-builds.org/>`_ for the cross-ecosystem reproducible-builds effort
