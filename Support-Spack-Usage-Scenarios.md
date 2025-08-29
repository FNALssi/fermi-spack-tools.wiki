This page provides descriptions of a variety of Spack usage scenarios that CSAID intends to support.
They are grouped by role.
We do not attempt to list every possible task for each role.
Our goal is to provide enough scenarios that the way to work on other scenarios is clear by analogy.

# Experiment developer

These means a member an experiment, working on code from the experiment and possibly other code upon which the experiment's code depends.

## 1. Development of new experiment code (only).

## 2. Development of new experiment code and *larsoft* code.

# *larsoft* developer

This means someone working *larsoft* code and possibly other code upon which *larsoft* depends, but not working on experiment code.

## 1. Development of new *larsoft* code (only)

## 2. Development of new *larsoft* and *art* code

# *art* developer

This means someone working on *art* code and possibly other code upon which *art* depends, but not code from higher-level layers of the system.

## 1. Development of *art* code (only)

## 2. Development of *art* code *root* code.

# Experiment release manager

## 1. Building and distributing a new experiment release based upon an existing *larsoft* release

## 2. Distributing a new config file release (I.e. ifdh_config) that _overrides_ the one shipped with existing installs

# SciSoft release manager

## 1. Building and distributing of a new *larsoft* release based on an existing *art* release

- LArSoft's `larsoft_specs.yaml` and `larsoft_packages.yaml` files reside in a repository
    - When creating a new LArSoft release, the release manager will use a tagged version of those files
    - The release manager will also use tagged versions of lower-down configurations (e.g. `art_specs.yaml` and `art_packages.yaml`)

- LArSoft's `larsoft_packages.yaml` includes tagged versions of LArSoft packages
- Each experiment's `<exp>_package.yaml` file includes only `@develop` versions

## 2. Building and distributing of a new *art* release based on an existing *fife* release

## 3. Building and distributing a new *substrate* release

# Data Management Tool Developer

## 1. Building and distributing a new DM tool release (I.e. sam-web-client, metacat) compatible with an existing experiment code release

## 2. Distributing a new config file package (I.e. ifdhc_config) that _overrides_ the existing installation
(aka "Fun with `spack deprecate`")
***

# DAQ roles?

Should we add some DAQ-related roles and scenarios here, at a similar level of details to what is above?
Anything that makes use of the releases of shared infrastructure code we will be making with Spack is reasonable to include.
