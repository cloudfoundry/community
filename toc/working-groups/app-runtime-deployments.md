# App Runtime Deployments: Working Group Charter

## Mission

Provide reference deployments of the CF App Runtime to CF community end users, CF community contributors, and CF commercial vendors.


## Goals

- Community end users can install, evaluate, and operate the CF App Runtime on their preferred infrastructure targets.
- Community end users can understand clear limits of operational scope for reference deployments.
- Community contributors can integrate their component changes into the appropriate reference deployments and verify correct behavior for both new and existing CF App Runtime functionality.
- Vendors and service providers can base their own commercial distributions and offerings of the CF App Runtime on a common starting point for the applicable infrastructure.


## Scope

- Package and release reference CF App Runtime deployments for different platforms, such as BOSH and, maybe in future, Kubernetes.
- Maintain public roadmaps for each reference deployment.
- Collaborate with other Working Groups to ensure that App Runtime components are integrated regularly into the community deployments.
- Provide the community with tooling and reference pipelines needed to build and release the CF reference deployments.
- Provide the community with test suites to assess functionality and behavioral compatibility of a CF deployment. Collaborate with other Working Groups on the test suites.
- Publicly operate the tooling and reference pipelines to build and release CF reference deployments regularly.
- Provide sensible defaults and sufficient configurability in the reference deployments for the needs of the community, contributors, and commercializing vendors while maintaining reasonable scope for the working group operation.
- Ensure upgrade pathways for reference deployments, with disruptive changes communicated clearly.


## Non-Goals

- Provide significant extensions or other major projects in the CF App Runtime reference deployments, such as managed services or extension clients.

## Roles & Technical Assets
Existing CF App Runtime deployments, namely cf-deployment.

```yaml
name: App Runtime Deployments
execution_leads:
- name: Jochen Ehret
  github: jochenehret
technical_leads:
- name: Jochen Ehret
  github: jochenehret
bots:
- name: ard-wg-gitbot
  github: ard-wg-gitbot
areas:
- name: CF Deployment
  reviewers:
  - github: oliver-heinrich
    name: Oliver Heinrich
  - github: dtasSap
    name: Deniz Tas
  - github: AttilaAlmasi
    name: Attila Almasi
  approvers:
  - github: davewalter
    name: Dave Walter
  - github: ctlong
    name: Carson Long
  - github: philippthun
    name: Philipp Thun
  - github: johha
    name: Johannes Haass
  - github: svkrieger
    name: Sven Krieger
  - github: iaftab-alam
    name: Aftab Alam
  - github: dimivel
    name: Dimitar Velinov
  - github: Milena-Encheva
    name: Milena Encheva
  - github: hamideh-amini-khezrabad
    name: Hamideh Amini Khezrabad 
  repositories:
  - cloudfoundry/app-runtime-deployments-infrastructure
  - cloudfoundry/cf-acceptance-tests
  - cloudfoundry/cf-deployment
  - cloudfoundry/cf-deployment-concourse-tasks
  - cloudfoundry/cf-relint-ci-semver
  - cloudfoundry/cf-smoke-tests
  - cloudfoundry/cf-smoke-tests-release
  - cloudfoundry/cf-test-helpers
  - cloudfoundry/disaster-recovery-acceptance-tests
  - cloudfoundry/honeycomb-ginkgo-reporter
  - cloudfoundry/relint-ci-pools
  - cloudfoundry/relint-envs
  - cloudfoundry/relint-team
  - cloudfoundry/runtime-ci
  - cloudfoundry/uptimer
- name: Kind Deployment
  bots:
  - name: ard-wg-k8s-gitbot
    github: ard-wg-k8s-gitbot
  reviewers: []
  approvers:
  - name: Jan von Löwenstein
    github: loewenstein-sap
  - name: Pavel Busko
    github: pbusko
  - name: Johannes Dillmann
    github: modulo11
  - name: Ralf Pannemans
    github: c0d1ngm0nk3y
  - name: Nicolas Bender
    github: nicolasbender
  - name: Matthias Vach
    github: mvach
  repositories:
  - cloudfoundry/k8s-garden-client
  - cloudfoundry/k8s-policy-agent
  - cloudfoundry/k8s-route-registration
  - cloudfoundry/k8s-deployment
  - cloudfoundry/cf-k8s-releases
```
