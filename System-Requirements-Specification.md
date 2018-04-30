# System Requirements Specification

## Table of Contents

1. [Introduction](#introduction)
2. [Purpose](#purpose)
3. [Scope](#scope)
4. [Glossary](#glossary)
5. [User Requirements](#user-requirements)
6. [System Architecture](#system-architecture)
7. [Core Modules Requirements](#core-modules-requirements)
8. [Client API Specification](#client-api-specification)
9. [System Evaluation](#system-evaluation)


***


## Introduction

Tesserae v5 is an update to the [Tesserae](http://tesserae.caset.buffalo.edu/) project that aims to position Tesserae as a general platform for intertext studies. The main goals of this update are:

1. Rewrite the existing code base in a modular form
2. Address shortcomings in the existing code (ex. dual-text only, bigrams only, multi-text performance, persistence)
3. Create a standard interface for both local and remote interactions.


## Purpose

This document describes the major components of the Tesserae v5 system and their interactions internally, as well as interfaces to external systems.

## Scope



## Glossary

Term | Definition
--- | ---
feature | Form of a token that has meaning for a match--for example lemmas representing common roots or semantic meaning derived from English definitions.
match | Two or more n-grams from one or more texts that are similar, as determined by a scoring method.
n-gram | Sequences of tokens of length _n_ within a single unit.
text | A literary work made up of tokens grouped by units.
token | An atomic component of meaning within a unit or n-gram.
type | The standard form of a token.
unit | Sequences of tokens created by splitting a text at some delimiter (e.g., line break, punctuation, etc.)

## User Requirements

## System Architecture

## Core Modules Requirements

## Client API Specification

## System Evaluation