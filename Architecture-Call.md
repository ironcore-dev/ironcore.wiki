## 27.08.2024

* Use Wiki in `ironcore` project for architecture call minutes
* Stable `ironcore` component versions (ongoing)
  - How can OCM (Open Component Model) help us build and deliver the `ironcore` components
* Work on e2e test scenarios have bas been started
* Are we missing anybody in this call? e.g. somebody from networking team?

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