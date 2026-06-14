######################
 Reproducible Builds
######################

A `reproducible build <https://reproducible-builds.org/>`_ produces byte-for-byte identical artifacts given the same
source code, build environment, and inputs. Reproducibility is important for supply-chain security: it allows independent
verification that a published package was built from the claimed source, and it makes builds predictable across machines
and over time.

build provides the frontend machinery — isolated environments, dependency installation, and :PEP:`517` hook invocation —
but full reproducibility also depends on the **build backend** (which creates the actual sdist and wheel files) and on
controlling external sources of non-determinism such as timestamps, file ordering, and the host environment. This guide
covers both sides.

*********************************************
 Enabling Reproducible Builds: Configuration
*********************************************

``SOURCE_DATE_EPOCH``
=====================

`SOURCE_DATE_EPOCH <https://reproducible-builds.org/specs/source-date-epoch/>`_ is the standard mechanism for
eliminating timestamp-based variation in build artifacts. When set, cooperating backends clamp file modification times
inside sdist tarballs and wheel zip files to the specified Unix epoch value, producing deterministic archive headers.

Set it before invoking build:

.. code-block:: console

    $ SOURCE_DATE_EPOCH=1700000000 python -m build

A common choice is the timestamp of the commit being built. In a Git checkout:

.. code-block:: console

    $ SOURCE_DATE_EPOCH=$(git log -1 --pretty=%ct) python -m build

On Windows (PowerShell):

.. code-block:: console

    $ $env:SOURCE_DATE_EPOCH = (git log -1 --pretty=%ct); python -m build

.. note::

    ``SOURCE_DATE_EPOCH`` only affects backends that honour it. hatchling, setuptools (≥ 63.1), flit-core (≥ 3.7), and
    pdm-backend all read the variable. Check your backend's documentation for version requirements.

Backend-specific reproducibility settings
=========================================

Some backends expose explicit reproducibility toggles via :doc:`config-settings`. hatchling, for example, supports a
``reproducible`` flag:

.. code-block:: console

    $ python -m build -Creproducible=true

This can also be expressed in ``pyproject.toml`` so it applies to every build without needing a CLI flag:

.. code-block:: toml

    [tool.hatch.build]
    reproducible = true

Other backends rely on ``SOURCE_DATE_EPOCH`` alone. Consult your backend's documentation:

- `hatchling build configuration <https://hatch.pypa.io/latest/config/build/>`_
- `setuptools reproducibility notes <https://setuptools.pypa.io/en/latest/userguide/pyproject_config.html>`_
- `flit-core <https://flit.pypa.io/>`_ (honours ``SOURCE_DATE_EPOCH`` since 3.7)
- `pdm-backend <https://pdm-backend.fming.dev/>`_ (honours ``SOURCE_DATE_EPOCH``)
- `scikit-build-core <https://scikit-build-core.readthedocs.io/>`_ (passes ``SOURCE_DATE_EPOCH`` to CMake)

Pinning build dependencies
==========================

Reproducibility requires that the same backend version is used every time. Pin build dependencies in
``pyproject.toml``:

.. code-block:: toml

    [build-system]
    requires = ["hatchling==1.25.0"]
    build-backend = "hatchling.build"

Or, without modifying ``pyproject.toml``, use ``--dependency-constraints-txt`` to pin versions externally:

.. code-block:: console

    $ python -m build --dependency-constraints-txt constraints.txt

where ``constraints.txt`` contains exact pins (``hatchling==1.25.0``, etc.).

******************************************
 Hash Verification of Build Artifacts
******************************************

Every reproducible build workflow should verify artifact checksums. build's ``--report`` flag produces a JSON file
containing the SHA-256 hash of every artifact, which is the recommended starting point.

Using ``--report``
==================

.. code-block:: console

    $ python -m build --report build-report.json

The report contains SHA-256 hashes for each artifact:

.. code-block:: console

    $ jq -r '.artifacts[] | "\(.hashes.sha256)  \(.name)"' build-report.json
    dbd5486e6e893663263caf84a4b87d67cc28f6963b6650f69eaa54b78e42ece4  mypackage-1.0.0.tar.gz
    ef460897fdce998634efc3385aa4261b4280a2fe2ab0e08ddcacc8496658465d  mypackage-1.0.0-py3-none-any.whl

See :doc:`../reference/cli` for the full report schema.

Manual SHA-256 checksums
========================

Use ``sha256sum`` (Linux/macOS) or ``Get-FileHash`` (Windows PowerShell) to compute checksums independently:

.. code-block:: console

    $ sha256sum dist/mypackage-1.0.0.tar.gz dist/mypackage-1.0.0-py3-none-any.whl

On Windows:

.. code-block:: console

    $ Get-FileHash dist\mypackage-1.0.0-py3-none-any.whl -Algorithm SHA256

Comparing sdist and wheel across builds
=======================================

To verify reproducibility, build twice under identical conditions and compare the SHA-256 hashes of the resulting
sdist and wheel separately. Matching hashes confirm byte-identical artifacts.

A practical pattern in CI:

.. code-block:: console

    $ SOURCE_DATE_EPOCH=$(git log -1 --pretty=%ct) python -m build --report report1.json
    $ # ...clean dist/ or build on a different runner...
    $ SOURCE_DATE_EPOCH=$(git log -1 --pretty=%ct) python -m build --report report2.json
    $ diff <(jq -S '.artifacts[].hashes.sha256' report1.json) \
           <(jq -S '.artifacts[].hashes.sha256' report2.json)

If the hashes differ, use `diffoscope <https://diffoscope.org/>`_ to identify the source of non-determinism:

.. code-block:: console

    $ diffoscope dist-run1/mypackage-1.0.0.tar.gz dist-run2/mypackage-1.0.0.tar.gz

.. tip::

    For a quick structural comparison without installing diffoscope, ``diff <(tar tzf file1.tar.gz) <(tar tzf
    file2.tar.gz)`` shows differences in sdist contents, and ``unzip -l file.whl`` lists wheel entries.

********************************************************
 Build Consistency Across Systems and Environments
********************************************************

Build output can vary when any of the following differ between runs:

- **Operating system and filesystem** — file permissions, path separators, and default encodings
- **Python version** — bytecode, ``.pyc`` files, and standard-library behaviour
- **Build tool and backend versions** — newer versions may change output format
- **Installed dependencies** — dynamic metadata or version discovery can introduce variation
- **Locale and timezone** — affect string encoding and timestamp formatting

Isolated builds (the default)
=============================

build's default isolated mode addresses several of these. It creates a fresh virtual environment, installs only the
declared ``[build-system] requires`` dependencies, and runs the backend in that controlled environment. This removes
variation from whatever happens to be installed on the host.

.. code-block:: console

    $ python -m build

For maximum consistency across machines, combine isolation with pinned build dependencies (see above) and a fixed
``SOURCE_DATE_EPOCH``.

Non-isolated builds (``--no-isolation``)
========================================

Use ``--no-isolation`` when you must control the environment yourself — for example in air-gapped networks, Linux
distribution packaging, or CI pipelines that pre-install dependencies for performance. Under ``--no-isolation``, build
installs nothing; it validates that the declared build dependencies are present (use ``--skip-dependency-check`` to opt
out) and invokes the backend in the current interpreter.

.. code-block:: console

    $ pip install build hatchling==1.25.0
    $ python -m build --no-isolation

.. warning::

    ``--no-isolation`` places full responsibility for reproducibility on you. Every dependency — including transitive
    ones — must be pinned and pre-installed at exactly the same version on every build machine, or the output may
    differ.

Consistent environments with Docker
===================================

A Docker image fixes the OS, Python version, and system libraries. Combine it with pinned Python dependencies for
fully controlled builds:

.. code-block:: dockerfile

    FROM python:3.12-slim

    WORKDIR /src
    COPY . .

    RUN pip install build==1.2.2 hatchling==1.25.0

    ENV SOURCE_DATE_EPOCH=1700000000

    RUN python -m build --no-isolation

Pin the base image digest (``python:3.12-slim@sha256:…``) for true reproducibility across pulls.

CI considerations
=================

In CI, reproducibility requires controlling every variable:

- **Pin the runner image** (``ubuntu-24.04``, not ``ubuntu-latest``)
- **Pin the Python version** (``3.12.7``, not ``3.12``) via ``actions/setup-python`` or equivalent
- **Pin build and backend versions** in ``pyproject.toml`` or a constraints file
- **Set ``SOURCE_DATE_EPOCH``** explicitly — do not rely on the runner's clock
- **Use the same build command** on every runner; document it or script it

Example GitHub Actions step:

.. code-block:: yaml

    - name: Reproducible build
      env:
        SOURCE_DATE_EPOCH: ${{ github.event.repository.pushed_at }}
      run: |
        pip install build==1.2.2
        python -m build --report build-report.json

********************************************
 Build Artifact Metadata Verification
********************************************

Beyond hashes, inspecting the metadata inside distribution archives confirms that the build produced the expected
package contents and that no unexpected files or fields were introduced.

Wheel metadata: ``METADATA`` and ``RECORD``
===========================================

A wheel (``.whl``) is a zip archive. Its ``.dist-info/`` directory contains:

- **``METADATA``** — the package metadata (name, version, dependencies, classifiers, etc.), following the `core
  metadata specification <https://packaging.python.org/en/latest/specifications/core-metadata/>`_
- **``RECORD``** — a manifest listing every file in the wheel along with its hash and size; used by installers to
  verify integrity at install time
- **``WHEEL``** — wheel-specific metadata (generator, tags)

Use build's ``--metadata`` flag to read the ``METADATA`` from a wheel without extracting it:

.. code-block:: console

    $ python -m build --metadata dist/mypackage-1.0.0-py3-none-any.whl

This prints the metadata as JSON, making it easy to inspect fields programmatically.

To inspect ``METADATA`` and ``RECORD`` directly:

.. code-block:: console

    $ unzip -p dist/mypackage-1.0.0-py3-none-any.whl \
        'mypackage-1.0.0.dist-info/METADATA'

    $ unzip -p dist/mypackage-1.0.0-py3-none-any.whl \
        'mypackage-1.0.0.dist-info/RECORD'

Or with Python:

.. code-block:: python

    import zipfile

    with zipfile.ZipFile("dist/mypackage-1.0.0-py3-none-any.whl") as whl:
        # List all entries
        for info in whl.infolist():
            print(f"{info.filename}  size={info.file_size}  date={info.date_time}")

        # Read METADATA
        metadata = next(n for n in whl.namelist() if n.endswith("/METADATA"))
        print(whl.read(metadata).decode())

        # Read RECORD
        record = next(n for n in whl.namelist() if n.endswith("/RECORD"))
        print(whl.read(record).decode())

The ``RECORD`` file lists each entry with a hash (typically SHA-256) and size:

.. code-block:: text

    mypackage/__init__.py,sha256=abc123...,42
    mypackage-1.0.0.dist-info/METADATA,sha256=def456...,1234
    mypackage-1.0.0.dist-info/RECORD,,

The ``RECORD`` entry itself has no hash (it cannot hash itself). Installers verify every other file against these
digests during installation.

Verifying ``RECORD`` integrity
==============================

You can recompute the hashes listed in ``RECORD`` and compare them against the declared values to detect any
post-build tampering:

.. code-block:: python

    import base64, csv, hashlib, io, zipfile

    with zipfile.ZipFile("dist/mypackage-1.0.0-py3-none-any.whl") as whl:
        record_name = next(n for n in whl.namelist() if n.endswith("/RECORD"))
        record_text = whl.read(record_name).decode()

        for row in csv.reader(io.StringIO(record_text)):
            if not row or not row[1]:
                continue  # skip RECORD's own entry
            filename, declared_hash, _ = row[0], row[1], row[2] if len(row) > 2 else ""
            algo, _, digest = declared_hash.partition("=")
            actual = base64.urlsafe_b64encode(
                hashlib.new(algo, whl.read(filename)).digest()
            ).rstrip(b"=").decode()
            status = "OK" if actual == digest else "MISMATCH"
            print(f"{status}  {filename}")

sdist contents: ``PKG-INFO`` and ``SOURCES.txt``
================================================

An sdist is a gzipped tarball. Key metadata files:

- **``PKG-INFO``** — package metadata (same format as wheel ``METADATA``)
- **``SOURCES.txt``** (setuptools) — list of source files included in the sdist

.. code-block:: console

    $ tar xzf dist/mypackage-1.0.0.tar.gz --to-stdout mypackage-1.0.0/PKG-INFO

Comparing sdist ``PKG-INFO`` with wheel ``METADATA`` should show the same fields (name, version, dependencies).
Differences may indicate a backend bug or dynamic metadata that varies between the two build paths.

Using ``twine check``
=====================

`twine <https://twine.readthedocs.io/>`_ validates distribution files for common packaging issues:

.. code-block:: console

    $ pip install twine
    $ twine check dist/*

``twine check`` verifies that metadata is well-formed, the description renders correctly on PyPI, and no common
errors are present. It does not verify reproducibility, but it catches metadata problems that could cause upload
failures or incorrect package pages.

**********
 See also
**********

- :doc:`../explanation/how-it-works` for how build achieves reproducibility through isolation
- :doc:`config-settings` for passing backend-specific options like ``-Creproducible=true``
- :doc:`../reference/cli` for ``--report``, ``--metadata``, and ``--no-isolation``
- :doc:`../reference/environment-variables` for environment variables that affect build
- :doc:`ci-cd` for integrating reproducible builds into CI pipelines
- `Reproducible Builds project <https://reproducible-builds.org/>`_ for the broader initiative and specifications
- `diffoscope <https://diffoscope.org/>`_ for in-depth comparison of build artifacts
