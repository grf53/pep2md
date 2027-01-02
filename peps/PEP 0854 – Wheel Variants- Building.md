---
pep: 854
title: 'Wheel Variants: Building'
author:
- Michał Górny <mgorny@quansight.com>
- Jonathan Dekhtiar <jonathan@dekhtiar.com>
- Konstantin Schütze <konstin@mailbox.org>
- Ralf Gommers <ralf.gommers@gmail.com>
status: Draft
type: Standards Track
topic: Packaging
requires:
- '825'
- '850'
created: 31-Dec-2026
post_history:
- Pending
python_status: Draft
url: https://peps.python.org/pep-0854/
source_path: https://github.com/python/peps/blob/main/peps/pep-0854.rst
source_commit: f70f24d75fb87469a219ae102c57b7eebec5272c
---

# Abstract

This PEP extends `825`{.interpreted-text role="pep"} and
`850`{.interpreted-text role="pep"} by specifying how variant wheels are
built. The recommended approach is to store variant configuration,
including definitions of supported variants, in `pyproject.toml`. The
recommended build backend interface accepts a `variant-label`
configuration setting to select the variant to build. The plugin API is
extended to support validating variant properties and populating
`static-properties` from plugins invoked at build time.

# Motivation

`825`{.interpreted-text role="pep"} and `850`{.interpreted-text
role="pep"} introduced variant wheels while focusing on the file format
and installation process. These specifications provide enough
information for tools to build variant wheels, but do not define a
common build interface. Without one, tools are likely to adopt different
interfaces, leading to an inconsistent user experience.

This PEP considers a variety of possible tools that may emit variant
wheels, including build backends, build frontends and tools dedicated to
converting regular wheels into variant wheels. It proposes a standard
format for storing variant configuration in `pyproject.toml` and a
common interface for requesting variant builds from build backends.

# Overview

In the recommended workflow, the package author declares the available
variants and their providers in the `[variant]` table in
`pyproject.toml`. The user requests a particular variant by passing its
label to the build frontend, which forwards that request to the backend.
Without an explicit variant request, the backend builds a non-variant
wheel.

The frontend installs the build dependencies requested by the backend,
including any provider plugins needed for the build. The backend can
query plugins to validate the requested properties, and it queries all
plugins specified via `build-requires` to generate static compatibility
data. It then builds the requested variant and writes its label and
variant metadata into the resulting wheel\'s filename and contents.

Translating the requested properties into compiler options, library
choices, and other build actions is specific to the backend and project
configuration. Provider plugins supply information about valid and
compatible properties; this PEP does not define an interface for them to
configure compilation.

<figure class="invert-in-dark-mode">
<img src="pep-0817/conceptual_diagram_wheel_building.png"
class="invert-in-dark-mode"
alt="A diagram showing a variant wheel being built from source with build isolation. It is split into four columns: Developer, Build frontend, Build backend, and Provider plugins. The developer initiates a variant build. The frontend prepares the build environment and requests additional build requirements from the backend, which determines the provider build requirements. The frontend installs the additional requirements and calls the build_wheel interface. The backend selects the requested variant properties. An optional validation step uses lists of valid properties supplied by provider plugins. For providers supplying static compatibility data, the backend obtains ordered compatibility lists and generates static provider metadata. The backend generates variant.json and configures and executes the build, then creates the variant wheel. The frontend reports success. A conceptual diagram of building a variant wheel from source with build isolation." />
</figure>

`850`{.interpreted-text role="pep"} defines three ways to provide
variant compatibility data: static lists embedded in wheel metadata,
provider plugins, and builtin providers. This PEP adds a way to generate
the static lists by querying a plugin at build time, using
`build-requires`. The resulting wheel contains ordinary static provider
metadata as defined in `850`{.interpreted-text role="pep"}.

The following table summarizes how provider configuration is used when
building and installing a variant wheel. The requirements are specified
in the subsequent sections.

  -----------------------------------------------------------------------------------
  Source configuration  Build-time behavior   Provider metadata in  Installation
                                              the wheel             behavior
  --------------------- --------------------- --------------------- -----------------
  `static-properties`   Use the explicitly    `static-properties`   Read the static
                        supplied              and `feature-order`,  compatibility
                        compatibility lists   if present.           data.
                        and optionally                              
                        validate the declared                       
                        properties against                          
                        them.                                       

  `build-requires`      Query the plugin to   Generated             Read the static
                        populate static       `static-properties`   compatibility
                        compatibility data    and, where needed,    data.
                        and validate the      `feature-order`.      
                        declared properties.                        

  `requires`            Optionally query the  Preserve `requires`   Query the plugin
                        plugin to validate    and `plugin-api`, if  or use a trusted
                        the declared          present.              implementation.
                        properties.                                 

  `builtin`             Preserve the builtin  `builtin`.            Use the
                        identifier and                              installer\'s
                        optionally validate                         implementation of
                        the declared                                the builtin
                        properties against                          provider.
                        the builtin                                 
                        provider\'s rules.                          
  -----------------------------------------------------------------------------------

  : Provider configuration from source to installation

The installation behavior remains subject to the user overrides,
provider enablement, and trust rules in `850`{.interpreted-text
role="pep"}. The `optional` flag applies to all provider forms and is
preserved in wheel metadata. A plugin specified by `requires` can also
be used for validation at build time; its use is not restricted to
installation.

# Specification

## Definitions

The key words \"MUST\", \"MUST NOT\", \"REQUIRED\", \"SHALL\", \"SHALL
NOT\", \"SHOULD\", \"SHOULD NOT\", \"RECOMMENDED\", \"MAY\", and
\"OPTIONAL\" in this document are to be interpreted as described in
`2119`{.interpreted-text role="rfc"}.

## Building variant wheels

Tools MAY support building variant wheels. When building variant wheels,
they MUST ensure that the produced wheels conform to
`825`{.interpreted-text role="pep"} and `850`{.interpreted-text
role="pep"}. In particular, tools MUST ensure that:

- the variant metadata conforms to the schema
- there is only a single key in the `variants` dictionary
- the variant label matches that key
- there are entries in the `default-priorities.namespace` list and the
  `providers` dictionary for all namespaces found in variant properties
- when `providers.{namespace}.static-properties` specifies more than one
  feature name, `providers.{namespace}.feature-order` specifies ordering
  for all listed features

Additionally, tools MAY verify that:

- all specified variant properties are valid according to the respective
  providers, using static compatibility data, builtin provider rules, or
  the [extensions to provider plugin
  API](#extensions-to-provider-plugin-api), as appropriate

## Build backend support

Build backends MAY support building variant wheels. However,
`517`{.interpreted-text role="pep"} and `660`{.interpreted-text
role="pep"} hooks MUST NOT build variant wheels, unless they are
explicitly requested by the user. When building non-variant wheels, the
backend MAY skip validation of the variant configuration, and it SHOULD
NOT request installation of provider packages solely because they are
listed in the variant configuration.

For consistency, it is RECOMMENDED that build backends implement the
following interface for building variant wheels:

- Variant configuration is stored in the `pyproject.toml` file, as
  described in [pyproject.toml
  integration](#pyproject.toml-integration).
- The available variants are described in the `variant.variants` table
  in that file, except for the null variant which does not require an
  explicit entry.
- The `config_settings` dictionary of hooks used to build wheels accepts
  a `variant-label` key that enables building a variant wheel with the
  specified label. The corresponding variant properties are obtained
  from the respective entry in the `variant.variants` table in
  `pyproject.toml`, except for the `null` label which corresponds to an
  empty property list.

Backends MAY provide other interfaces for requesting variant builds.
Regardless of the interface used to request the build, a backend that
uses the `[variant]` table MUST follow the rules in [pyproject.toml
integration](#pyproject.toml-integration) and [provider build
dependencies](#provider-build-dependencies).

### Provider build dependencies

When building a variant wheel from `[variant]` configuration, the
backend MUST expose the following requirements as build dependencies:

- the requirements from every `build-requires` entry, including entries
  for namespaces not used by the selected variant
- the requirements from each `requires` entry whose plugin the backend
  will use to validate the selected variant\'s properties

Requirements not already declared in `build-system.requires` MUST be
returned by `get_requires_for_build_wheel()` for `517`{.interpreted-text
role="pep"} builds or `get_requires_for_build_editable()` for
`660`{.interpreted-text role="pep"} builds. The frontend makes these
requirements available before invoking the metadata preparation and
wheel-building hooks, as specified by those PEPs. When invoking the
provider plugins, the backend MUST use the packages made available in
the build environment.

The dependency-discovery hooks run before the additional requirements
are installed. The backend determines the provider requirements from
configuration, without relying on those additional packages being
available during dependency discovery.

These requirements also apply when building the null variant. If the
backend skips optional validation, it need not request the packages
specified by `requires` solely for that validation. Generating static
compatibility data from `build-requires` remains required.

## pyproject.toml integration

This specification extends the `pyproject.toml` file originally defined
in `518`{.interpreted-text role="pep"}. This file MAY contain a
top-level `variant` table that contains variant configuration for the
project. This PEP defines the table, whose structure follows the variant
metadata format in `850`{.interpreted-text role="pep"} or a subsequent
specification, with the extensions listed here and using the respective
TOML types.

The `default-priorities` and `providers` tables are REQUIRED. The
`variants` table lists the available variant labels and their
properties. It MAY be omitted when building the null variant. The null
variant does not require an explicit entry; if `variant.variants.null`
is present, it MUST be an empty table, since `825`{.interpreted-text
role="pep"} reserves this label for the variant with zero properties.

Unlike `variant.json`, this table does not include a `$schema` key. The
tool supplies that key when writing wheel metadata, using the schema URL
for a metadata format it supports, as specified in
`825`{.interpreted-text role="pep"} and `850`{.interpreted-text
role="pep"}.

Tools MAY support other sources of variant configuration. When a tool
uses the `[variant]` table to build a variant wheel, that configuration
is authoritative. The tool MUST preserve explicitly specified values,
except for the transformations required by this PEP,
`825`{.interpreted-text role="pep"}, or `850`{.interpreted-text
role="pep"}.

### Generating wheel metadata

To produce the `*.dist-info/variant.json` file from `[variant]`
configuration, the tool MUST:

1.  Add a `$schema` key identifying the output metadata format. Its
    value is the schema URL for `850`{.interpreted-text role="pep"} or a
    subsequent specification that the tool supports. The schema version
    describes the generated wheel metadata, including provider
    information; it does not describe the source configuration or its
    build-time extensions.
2.  Copy the `default-priorities` dictionary, preserving namespace
    ordering. Namespaces MUST NOT be removed merely because they are
    unused by the selected variant.
3.  Copy the `providers` dictionary, retaining an entry for every
    namespace in `default-priorities.namespace`. Transform every entry
    containing `build-requires` as described in [populating static
    properties from provider
    plugins](#populating-static-properties-from-provider-plugins),
    including entries for namespaces unused by the selected variant.
    Preserve the other entries, including any dependency specifiers and
    their environment markers. The `optional` flag is preserved for all
    provider forms.
4.  Include only the selected variant in the `variants` dictionary. For
    the `null` label, this is `{"null": {}}`. Any other requested label
    MUST have an entry in `variant.variants`; otherwise, the tool MUST
    report an error. Serialize each feature\'s values as a set
    represented by a lexically sorted list, as required by
    `825`{.interpreted-text role="pep"}.

The lexical ordering in the last step applies only to feature values in
`variants`. Lists in `default-priorities` and provider metadata retain
their specified order. In particular, `static-properties` value lists
and `feature-order` express preference order, as defined in
`850`{.interpreted-text role="pep"}, and MUST NOT be sorted lexically
during conversion.

These rules also apply when building a null variant wheel. Retaining the
namespace priorities and provider entries allows its metadata to remain
consistent with other variant wheels for the same package version. In
particular, `default-priorities.namespace` must still be non-empty, and
the keys in `providers` must match those namespaces, as required by
`825`{.interpreted-text role="pep"} and `850`{.interpreted-text
role="pep"}. The metadata consistency requirements in those PEPs still
apply across builds, including when static properties are generated from
provider plugins.

### Extension to provider metadata

The provider information dictionaries used as values in the `providers`
dictionary MAY contain the following key:

- `build-requires: list[str]`: A list of one or more
  `dependency specifiers <dependency-specifiers>`{.interpreted-text
  role="ref"}, same as `requires` but used to populate
  `static-properties` at build time, as explained in the [populating
  static properties from provider
  plugins](#populating-static-properties-from-provider-plugins) section.

The `plugin-api` key can be used with `build-requires` in the same way
that it is used with `requires`.

If the `build-requires` key is specified, then the `builtin`,
`feature-order`, `requires` and `static-properties` keys MUST NOT be
present.

The `build-requires` key is only valid in the `pyproject.toml` file. In
each provider entry containing this key, the `build-requires` and
`plugin-api` keys MUST be removed when generating wheel metadata, and
`static-properties` MUST be added instead. If the resulting
`static-properties` dictionary lists more than one feature, then the
`feature-order` key MUST be added as well. Other keys in the entry, such
as `optional`, are preserved.

Consequently, in addition to the `optional` key, the following key
combinations are valid:

- `requires`, with optional `plugin-api`
- `build-requires`, with optional `plugin-api` (only in
  `pyproject.toml`)
- `static-properties`, with optional `feature-order`
- `builtin`

Further rules governing when the optional keys are required are
specified in `850`{.interpreted-text role="pep"}.

### Example

The `pyproject.toml` file corresponding to the package with variant
metadata equivalent to the one provided in the example in
`850`{.interpreted-text role="pep"} could look like the following:

``` toml
[variant.default-priorities]
# REQUIRED: specifies that x86_64 CPU properties are more important than
# aarch64 CPU properties (both are mutually exclusive, so the exact order
# does not matter), and both are more important than specific BLAS/LAPACK
# library: The "abi" namespace using a builtin provider is listed last,
# it does not influence ordering here.
namespace = ["x86_64", "aarch64", "blas_lapack", "abi"]

# REQUIRED: variant providers
# ---------------------------
# (keys must match default-priorities.namespace)

[variant.providers.aarch64]
# Specifies provider plugin package; the plugin will be queried
# at install time. REQUIRED, mutually exclusive with the other required
# keys.
requires = [
  "provider-variant-aarch64 >=0.0.1",
]
# "plugin-api" is OPTIONAL here. It is inferred from "requires".
# plugin-api = "provider_variant_aarch64"

[variant.providers.abi]
# Specifies that this is a builtin provider. REQUIRED, mutually
# exclusive with the other required keys.
builtin = "abi_dependency"

[variant.providers.blas_lapack]
# Specifies that "static-properties" are to be populated from a provider
# plugin package; it will be queried at build time. REQUIRED, mutually
# exclusive with the other required keys.
build-requires = ["blas-lapack-variant-provider"]

[variant.providers.x86_64]
# Specifies provider plugin package; the plugin will be queried
# at install time. REQUIRED, mutually exclusive with the other required
# keys.
requires = [
  "provider-variant-x86-64 >=0.0.1; python_version >= '3.12'",
  "legacy-provider-variant-x86-64 >=0.0.1; python_version < '3.12'",
]
# Overrides plugin API endpoint. REQUIRED since "requires" may
# evaluate to two different packages depending on Python version.
plugin-api = "provider_variant_x86_64.plugin:X8664Plugin"

# RECOMMENDED: variants that can be built
# ---------------------------------------

# "x86_64_v3_openblas" label corresponds to:
# - blas_lapack :: library :: openblas
# - x86_64 :: level :: v3
[variant.variants.x86_64_v3_openblas]
blas_lapack.library = ["openblas"]
x86_64.level = ["v3"]

# "x86_64_v4_mkl" label corresponds to:
# - blas_lapack :: library :: mkl
# - x86_64 :: level :: v4
[variant.variants.x86_64_v4_mkl]
blas_lapack.library = ["mkl"]
x86_64.level = ["v4"]
```

A build frontend could request the `x86_64_v4_mkl` variant with:

``` console
$ python -m build --wheel -Cvariant-label=x86_64_v4_mkl
```

The resulting wheel\'s filename ends in `-x86_64_v4_mkl.whl`, and its
`*.dist-info/variant.json` file contains only the `x86_64_v4_mkl` entry
in the `variants` dictionary.

Assuming that `blas-lapack-variant-provider` implements the [example
plugin supplying static compatibility
data](#example-plugin-supplying-static-compatibility-data) below, the
file contains:

``` json
{
  "$schema": "https://variants-schema.wheelnext.dev/peps/850/v0.2.0.json",
  "default-priorities": {
    "namespace": ["x86_64", "aarch64", "blas_lapack", "abi"]
  },
  "providers": {
    "aarch64": {
      "requires": ["provider-variant-aarch64 >=0.0.1"]
    },
    "abi": {
      "builtin": "abi_dependency"
    },
    "blas_lapack": {
      "static-properties": {
        "library": ["accelerate", "openblas", "mkl"]
      }
    },
    "x86_64": {
      "requires": [
        "provider-variant-x86-64 >=0.0.1; python_version >= '3.12'",
        "legacy-provider-variant-x86-64 >=0.0.1; python_version < '3.12'"
      ],
      "plugin-api": "provider_variant_x86_64.plugin:X8664Plugin"
    }
  },
  "variants": {
    "x86_64_v4_mkl": {
      "blas_lapack": {"library": ["mkl"]},
      "x86_64": {"level": ["v4"]}
    }
  }
}
```

The schema URL above is the draft URL used in `850`{.interpreted-text
role="pep"}; it will be replaced with the final URL on
`packaging.python.org`.

The `aarch64` and `abi` provider entries remain present even though the
selected variant uses neither namespace. The `blas_lapack` entry
contains the plugin\'s complete compatibility list in preference order,
not just the `mkl` value used by this variant. If the `null` variant
were requested instead, the `variants` dictionary would be
`{"null": {}}`; the rest of this metadata would be the same.

## Extensions to provider plugin API

Provider plugins MAY be used at build time, if the provider metadata
specifies either the `requires` or `build-requires` key, per the
[extension to provider metadata](#extension-to-provider-metadata)
section.

The plugin interface specified in `850`{.interpreted-text role="pep"} is
extended by adding the following REQUIRED function:

- `get_all_configs() -> list[VariantFeatureConfigType]` that returns a
  list of variant feature names and their values that are valid
  according to the provider plugin. The ordering of the lists is
  insignificant. A particular plugin version MUST always return the same
  lists (modulo ordering), irrespective of any runtime conditions.

The value returned by `get_supported_configs()` MUST be a subset of the
feature names and values returned by `get_all_configs()` (modulo
ordering).

`get_all_configs()` provides the valid feature names and values for
property validation, irrespective of the machine running the build. The
properties of the variant being built need not be compatible with that
machine.

Additionally, the following OPTIONAL attribute is added:

- `all_properties_compatible: bool = False`; if it is set to `True`,
  then all valid feature names and values are always compatible. In that
  case, the `get_supported_configs()` function MUST always return the
  same value as `get_all_configs()` (modulo ordering).

For a given plugin version with `all_properties_compatible` set to
`True`, `get_supported_configs()` MUST always return the same feature
configurations, including feature and value ordering, irrespective of
runtime conditions. This ensures that generated `static-properties` and
`feature-order` do not depend on the build environment. The ordering
returned by `get_all_configs()` remains insignificant.

The resulting interface can be described using the following protocol:

``` python
from abc import abstractmethod
from typing import Protocol


class PluginType(Protocol):
    # Note: properties are used here for docstring purposes, these must
    # be actually implemented as attributes.

    @property
    def all_properties_compatible(self) -> bool:
        """
        Is this plugin valid for use with `build-requires`?

        If this is True, then, for a given plugin version,
        `get_supported_configs()` must always return the same feature
        configurations, including feature and value ordering,
        irrespective of runtime conditions.
        This permits the plugin to be used via `build-requires`,
        where the supported properties are recorded at build time.

        If the value of `get_supported_configs()` may change in any way
        depending on runtime conditions, then it must be False
        (the default).
        """
        return False

    @classmethod
    @abstractmethod
    def get_all_configs(cls) -> list[VariantFeatureConfigType]:
        """Get all valid configs for the plugin"""
        raise NotImplementedError

    @classmethod
    @abstractmethod
    def get_supported_configs(cls) -> list[VariantFeatureConfigType]:
        """Get ordered lists of compatible features and their values"""
        raise NotImplementedError
```

### Example implementation

The example plugin implementation from `850`{.interpreted-text
role="pep"} can be extended as follows, using the same
`_get_current_version()` and `_is_gpu_available()` helper functions. On
a runtime newer than the plugin\'s known versions,
`get_supported_configs()` returns only the minimum version values that
the plugin knows about, preserving the subset relationship with
`get_all_configs()`.

``` python
from dataclasses import dataclass


@dataclass
class VariantFeatureConfig:
    name: str
    values: list[str]
    multi_value: bool


# internal -- provided for illustrative purposes
_MAX_VERSION = 4
_ALL_GPUS = ["narf", "poit", "zort"]


def get_supported_configs() -> list[VariantFeatureConfig]:
    current_version = _get_current_version()
    if current_version is None:
        return []

    max_supported_version = min(current_version, _MAX_VERSION)
    configs = [
        VariantFeatureConfig(
            name="min_version",
            values=[str(x) for x in range(max_supported_version, 0, -1)],
            multi_value=False,
        ),
    ]

    supported_gpus = [x for x in _ALL_GPUS if _is_gpu_available(x)]
    if supported_gpus:
        configs.append(
            VariantFeatureConfig(
                name="gpu",
                values=supported_gpus,
                multi_value=True,
            )
        )

    return configs


def get_all_configs() -> list[VariantFeatureConfig]:
    return [
        VariantFeatureConfig(
            name="min_version",
            # [1, 2, 3, 4] (the order does not matter)
            values=[str(x) for x in range(1, _MAX_VERSION + 1)],
            # single-valued, since there is always one minimum
            multi_value=False,
        ),
        VariantFeatureConfig(
            name="gpu",
            # [narf, poit, zort]
            values=_ALL_GPUS,
            # multi-valued, since a package can target multiple GPUs
            multi_value=True,
        ),
    ]
```

### Example plugin supplying static compatibility data

``` python
from dataclasses import dataclass


@dataclass
class VariantFeatureConfig:
    name: str
    values: list[str]
    multi_value: bool


all_properties_compatible = True


def get_supported_configs() -> list[VariantFeatureConfig]:
    return [
        VariantFeatureConfig(
            name="library",
            values=["accelerate", "openblas", "mkl"],
            multi_value=False,
        ),
    ]


def get_all_configs() -> list[VariantFeatureConfig]:
    return get_supported_configs()
```

## Populating static properties from provider plugins

If the variant provider metadata contains the `build-requires` key (as
defined in the [extension to provider
metadata](#extension-to-provider-metadata) section), the specified
provider plugin is used to populate the `static-properties` dictionary
while building the variant wheel.

The packages to install and the plugin interface to use are determined
as specified in `850`{.interpreted-text role="pep"}, except that:

- the `build-requires` key is used in place of the `requires` key
- all providers are assumed to be enabled and trusted

When populating static properties, the tool MUST:

1.  Ensure that the loaded plugin has `all_properties_compatible`
    attribute set to `True`. It is invalid to specify a plugin that
    doesn\'t satisfy that criterion via `build-requires`.
2.  Call `get_supported_configs()` to obtain the ordered lists of
    supported feature names and their values.
3.  Verify that all properties the wheel is built with are compatible
    per `get_supported_configs()`. If that weren\'t the case, the
    resulting wheel would include properties that are not permitted by
    `static-properties`.
4.  Remove the `build-requires` and `plugin-api` keys from the provider
    metadata.
5.  Add the `static-properties` key to the provider metadata, populating
    it using the lists obtained from `get_supported_configs()`.
6.  If `get_supported_configs()` returned more than one feature name,
    set `providers.{namespace}.feature-order` to the ordered list of
    features.

Note that `static-properties` MUST be populated even if no properties
from the provider\'s namespace are used, as otherwise metadata across
different variant wheels would be inconsistent.

# Rationale

The standard `pyproject.toml` file is used to avoid spreading the
project configuration across multiple files. The format used matches the
one used for variant metadata, except for the additions described in
this specification.

Exposing provider plugin dependencies through the `get_requires*()`
hooks allows build frontends to use their existing logic for creating
isolated environments and installing build dependencies.

The provider plugin API is extended to enable verifying whether the
properties specified for a variant are valid. For this purpose, a
`get_all_configs()` function is introduced that is symmetric to
`get_supported_configs()` introduced in `850`{.interpreted-text
role="pep"}. However, while the latter returns features and their values
in preference order, the former is used only for validation, so its
ordering is insignificant. Build tools are not required to perform this
validation, as it requires installing and querying provider plugins.

Furthermore, this PEP permits populating `static-properties` using
provider plugins. The plugin must support this use, and the package
author must explicitly request it by using `build-requires` in place of
`requires`. This facilitates synchronizing the feature names and values
across multiple packages, for example BLAS/LAPACK library names. The
process is handled entirely at build time, and the resulting wheel is
fully compliant with `850`{.interpreted-text role="pep"}.

Since variant property validation is optional, build backends may skip
installing plugins specified by `requires` while building variant
wheels. However, they must install and query the plugins specified by
`build-requires` to populate `static-properties`. This is necessary even
if the variant wheel does not use any properties from that namespace:
the provider metadata must be consistent across the variant wheels. This
is a known limitation. Building non-variant wheels does not involve
`variant.json`, so all provider plugins can be skipped.

Technically, the presence of both `get_supported_configs()` and
`get_all_configs()` when all properties are compatible is redundant:
both must return the same features and values, although their ordering
may differ. However, the specification requires both functions to keep a
single interface for all provider plugins.

# Backwards Compatibility

As noted in `825`{.interpreted-text role="pep"}, variant wheels are
incompatible with the existing tooling. To avoid disrupting existing
workflows, this PEP requires (in [build backend
support](#build-backend-support)) that build backends do not build
variant wheels by default.

The introduction of a new `variant` table (in [pyproject.toml
integration](#pyproject.toml-integration)) follows from
`518`{.interpreted-text role="pep"} specifying that such tables are
\"reserved for future use by other PEPs\". Therefore, introducing the
`[variant]` table is backwards compatible.

For tools consuming variant wheels, there are no backwards compatibility
implications beyond those listed in `825`{.interpreted-text role="pep"}.
Provider plugins implementing this PEP must additionally provide
`get_all_configs()`, as described in [extensions to provider plugin
API](#extensions-to-provider-plugin-api).

# Security Implications

There are no new security implications beyond what is already noted in
`850`{.interpreted-text role="pep"}. In particular, the use of provider
plugins during build time is not seen as an additional risk, given that
the dependencies are specified by the package author directly (in
`pyproject.toml`) and they are treated equivalently to other build
dependencies.

# How to Teach This

This PEP is primarily oriented towards package maintainers. The primary
source of information will be the documentation of build backends and
other tools that support building variant wheels. The documentation
present on `packaging.python.org` will also be updated for the
recommended build backend interface.

# Reference Implementation

The [variantlib](https://github.com/wheelnext/variantlib) project
provides a reference implementation of low-level library functions for
this PEP. The
[pep_817_wheel_variants](https://github.com/wheelnext/pep_817_wheel_variants)
monorepo includes demonstration ports of a few build systems.

# Change History

- 31-Dec-2026
  - Initial version, split from `817`{.interpreted-text role="pep"}
    draft.
  - A specific build backend interface for building variant wheels was
    proposed.
  - The `variants` dictionary is now permitted in `pyproject.toml`
    metadata, and it can be used to define available variants to build.
  - A new `build-requires` key was introduced in provider metadata. It
    can only be used in `pyproject.toml` and it is used to populate
    `static-properties` from a provider plugin at build time. It
    replaced the previous combination of `install-time = false` with
    non-empty `requires`.
  - The `is_aot_plugin` attribute of the plugin interface has been
    renamed to `all_properties_compatible`.

# Copyright

This document is placed in the public domain or under the
CC0-1.0-Universal license, whichever is more permissive.
