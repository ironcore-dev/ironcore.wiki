## 10.09.2024

* Use Wiki in `ironcore` project for architecture call minutes
  - AI: Andreas will fix the permission issues for the wiki access
* Stable `ironcore` component versions (ongoing)
  - How can OCM (Open Component Model) help us build and deliver the `ironcore` components
* Work on e2e test scenarios have bas been started
* Are we missing anybody in this call? e.g. somebody from networking team?
* Present metal automation next month
* Central place for documentation and other documents
  - AI: Setup call on documentation setup and next steps
* Contribution Guide
  - AI: Andreas contacts OSPO team regarding those topics
  - need further refinement what we want to put into the document
  - other OSS projects utilize some kind of [DCO](http://developercertificate.org/), do we need this as well? An [example](https://github.com/prometheus-operator/prometheus-operator/blob/main/DCO).
  - most OSS projects describe their workflow how a feature makes it into the codebase
    1. create an issue. We require a proper issue template with descriptions what goes into the body, how should it be labelled properly (automation for release notes)
    2. Further descriptions vary in level of detail. Some describe the process step-by-step, others more globally. What level do we prefer?
    3. The most elaborate one is the kubernetes contribution guide (https://www.kubernetes.dev/docs/guide/#contributor-guide), especially https://www.kubernetes.dev/docs/guide/first-contribution/ and https://www.kubernetes.dev/docs/guide/contributing/. 
    4. In the general guide they point forward to the SIGs and more specialized guides. We should as well define smaller topics of interest here which make up the ironcore stack (e.g. API, Brokering, Poollets, Providers - may be broken down to ceph and libvirt, Network, ...)


##  13.08.2024 

* Central tests aka end to end tests
  - Define end to end test scenarios: e.g. create VM + disk + NIC + ignition
  - Create GH repo define sample scenearios like https://github.com/ironcore-dev/tutorials AI: define name + create repo (Lukas)
  - Define process how to run periodically those tests (decide later)
* Stable versions
  - `ironcore` + `ironcore-net` + `*-provider` create releases
  - Think about moving to release branches + backporting fixes in the future
  - Define release strategy (later)
  - We need a central contribution guide: AI: Benjamin makes a proposal
* Docs
  - Next call
* VM resource manager / Goal: Feature gates -> we need pinned versions across the components (show casing the release tool) -> consistent release for IronCore
  - Align with core API concepts -> Scheduling
  - AI: Lukas, Malte, Andreas: Write down new scheduling concept and present it to the team.