# Docs: Working Group Charter

## Mission

To document the Cloud Foundry user experience.

## Goals

- Make a plan for regular reviews and updates
- Update and maintain READMEs for all docs repos
- Update and maintain CF book repo/Table of Contents
- Update and maintain contribution guidelines


## Scope

- Merge and edit all doc changes
- Update with the latest best practices for SEO and inclusive language
- Maintain internal consistency of doc style, including Notes and tables, for example
- Remove out-dated information (ongoing)
- Advise contributors on best practices

## Non-Goals

- Be responsible for component level documentation (e.g. Cloud Controller v3 docs).

## Roles & Technical Assets

```yaml
name: Documentation
execution_leads:
- name: Norman Abramovitz
  github: norman-abramovitz
- name: Katharina Przybill
  github: kathap
technical_leads:
- name: Norman Abramovitz
  github: norman-abramovitz
- name: Katharina Przybill
  github: kathap
bots: []
areas:
- name: Docs
  approvers:
  - name: Anita Flegg
    github: anita-flegg
  - name: Norman Abramovitz
    github: norman-abramovitz
  - name: Katharina Przybill
    github: kathap
  repositories:
  - cloudfoundry/docs-book-cloudfoundry
  - cloudfoundry/docs-cf-admin
  - cloudfoundry/docs-loggregator
  - cloudfoundry/docs-running-cf
  - cloudfoundry/docs-bbr
  - cloudfoundry/docs-credhub
  - cloudfoundry/docs-uaa
  - cloudfoundry/docs-buildpacks
  - cloudfoundry/docs-cf-cli
  - cloudfoundry/docs-cloudfoundry-concepts
  - cloudfoundry/docs-dev-guide
  - cloudfoundry/docs-services
  - cloudfoundry/docs-deploying-cf
  - cloudfoundry/docs-dotnet-core-tutorial
- name: Cloud Foundry Tutorials
  approvers:
  - name: Steve Greenberg
    github: spgreenberg
  - name: Norman Abramovitz
    github: norman-abramovitz
  - name: Anita Flegg
    github: anita-flegg
  - name: Katharina Przybill
    github: kathap
  reviewers:
  - name: Benjamin Guttmann
    github: benjaminguttmann-avtq
  - name: Maurice Brinkmann
    github: mauricebrinkmann
  - name: Andreas Koppenhöfer
    github: akop
  - name: Jovan Kostovski
    github: chombium
  - name: Arsalan Khan
    github: asalan316
  repositories:
  - cloudfoundry/cf-samples
  - cloudfoundry/cf4devs
  - cloudfoundry/edx
  - cloudfoundry/fake-mysql-broker
  - cloudfoundry/intro-to-korifi
  - cloudfoundry/korifi-sample-app
  - cloudfoundry/sample-app
  - cloudfoundry/tutorials
  - cloudfoundry/unhappy-appy
  - cloudfoundry/what-is-cf
- name: Operations
  approvers:
  - name: Norman Abramovitz
    github: norman-abramovitz
  - name: Katharina Przybill
    github: kathap
  repositories:
  - cloudfoundry/docs-wg-private
```
