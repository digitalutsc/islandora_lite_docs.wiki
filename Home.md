# The following documentation is incomplete! 

## Introduction

* [Old Documentation Notes](https://docs.google.com/document/d/1ySjZnlgS10byo_3IR429Vg3CKRboeLpjJ0NQqh7VVv0/edit?usp=sharing)
* Development tasks are being migrated to [a Github Project](https://github.com/orgs/digitalutsc/projects/1)
* [Small videos of different features from Summer 2021](https://www.youtube.com/channel/UCCcG29LsfnAum2_A6ucEQWA/videos)
* [Islandora Online presentation from August 2021](https://docs.google.com/presentation/d/1Z3QLMzcm9494G-veF8Z9bTYMqwrv5n_u5p7vZkEnQNY/edit#slide=id.gec7cb1f519_5_31)

This documentation pertains to the UTSC-specific implementation of Islandora 2.0. The full documentation for that project available [on the Islandora Foundation github pages site](https://islandora.github.io/documentation/). We are prioritizing migration of content from existing Islandora 7 sites in early 2022 into this system. 

## Target Systems Diagram

![High level systems diagram](https://github.com/digitalutsc/islandora_lite_docs/blob/main/Islandora%20Lite%20System.svg)

## Values/Goals/Strategies

* Adhere to Drupal’s way of doing things & write Drupal modules.
* Prefer modular to monolithic.
* Consider accessibility first.
* Prioritize and test for multilingual support.
* Preservation is practice: We will monitor the health of content in the system using checksum checking and will serialize to a OCFL object that complies with the bagit specification. These will be stored and monitored in a separate system.
* We will maintain a playbook to simplify deployment and testing for us and others.

## Proposed Migration path

In this first phase (2021) we are focused on how to bring content from an Islandora 7 repository into Drupal 9 starting with Fedora 3.x’s native atom.zip exports, processing them using Python in Jupyter Notebooks, and then importing them using the Islandora Workbench integration into our implementation of Islandora. 



