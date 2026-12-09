
## Ecodata Client Plugin

### [![Build Status](https://github.com/AtlasOfLivingAustralia/ecodata-client-plugin/actions/workflows/build.yml/badge.svg)](https://github.com/AtlasOfLivingAustralia/ecodata-client-plugin/actions/workflows/build.yml)

### About
The ecodata client plugin is a grails plugin used to generate data entry forms from a metadata definition. It is used by the [MERIT](https://github.com/AtlasOfLivingAustralia/fieldcapture) and [BioCollect](https://github.com/AtlasOfLivingAustralia/biocollect) applications.


### Technologies
* Grails framework 8.0.0
* Java 25
* Groovy 5
* Knockout JS
* Bootstrap 5

### Setup
* Clone the repository to your development machine.
* Install npm and nodejs (see https://www.npmjs.com/get-npm)
* Install the node dependencies (used for building the turf libraries and for running the JavaScript tests):

```
npm install
```
## Testing
* Grails unit, integration and functional (Geb) tests run through the Gradle wrapper:
```
./gradlew check
```
The functional tests use a headless Chrome driver by default. When running locally you can select a different GEB environment, e.g. `-Dgeb.env=chrome`.

* JavaScript unit tests are run with [Vitest](https://vitest.dev/) via npm:
```
npm test
```
To run the JavaScript tests in watch mode use:
```
npm run test:watch
```

## Running
The ecodata client plugin includes a simple servlet that reads a data model and displays a form generated from that model. It is normally consumed in-place by BioCollect/MERIT, but can be run standalone with the Gradle wrapper:

```
./gradlew bootRun
```

### Licences
The plugin fetches `${collectory.service.url}/ws/licence` (production by default) and caches results for a day. Configure Collectory, the default, or the allowlist externally:

```yaml
collectory:
  service:
    url: https://collections.test.ala.org.au
licences:
  default: https://creativecommons.org/licenses/by/4.0/
  allowlist:
    - https://creativecommons.org/licenses/by/4.0/
    - https://creativecommons.org/licenses/by-nc/3.0/au/
```

The default is CC-BY 4.0 and may be a URL or acronym. The default and `licences.fallback` (CC0 and all six CC 4.0 licences: BY, BY-SA, BY-ND, BY-NC, BY-NC-SA, BY-NC-ND) ship in the plugin's `plugin.yml`; host apps can override either. Failed catalogue fetches use the fallback licences, and the allowlist defaults to their URLs; a configured allowlist replaces it. Existing values outside the list are retained and warned about; known historical values use their catalogue name.

`<md:modelView/>` emits the hidden licence config; standalone pages can use `<md:licences/>`. Load `licences.js` and call `ecodataLicences.load()`. Bind selectors through `LicenceViewModel` (`new LicenceViewModel(observable)` for image codes, or add `'url'` for survey URLs) and keep it under `transients`. Show `name` in the options and link the selected licence with `acronym`. New uploads inherit the survey licence; unknown saved values are not replaced.
