# GeoCroissant-Hazards (`hazcr`)

**Version 0.1 (draft for community review)** — a small extension vocabulary for describing geohazard machine-learning datasets in [Croissant](https://docs.mlcommons.org/croissant/docs/croissant-spec.html) / [GeoCroissant](https://github.com/mlcommons/croissant/blob/main/docs/croissant-geo-spec.md) metadata.

Namespace IRI: `https://gaia-hazlab.github.io/geocroissant-hazards/`
Prefix: `hazcr`

Maintained by the [GAIA Hazlab](https://gaia-hazlab.github.io) (University of Washington and collaborators). Developed for proposal to the [MLCommons GeoCroissant workstream](https://mlcommons.org/working-groups/data/croissant/).

## Why this extension

GeoCroissant 1.0 (published 2026-01-29) gives geospatial ML datasets a shared vocabulary for CRS, spatial/temporal extent and resolution, sampling strategy, and spectral bands. It grew out of Earth observation use cases, and three things that geohazard ML pipelines depend on are missing:

1. **Seismic and geophysical waveform metadata.** Datasets such as STEAD, ETHZ, and the community benchmarks served by [SeisBench](https://github.com/seisbench/seisbench) pair a `waveforms.hdf5` store with a `metadata.csv` whose columns follow the `category_parameter_unit` schema (`trace_*`, `station_*`, `source_*`, `path_*`). Croissant has no terms for network/station/channel codes, sampling rate, or component order, so these datasets cannot be described losslessly.
2. **Hazard events as ML labels.** Landslide, debris-flow, lahar, and earthquake catalogs are the label sets for hazard detection models. Croissant's `cr:Label` marks *that* a field is a label; nothing records what kind of event it is, where and when it happened, how it was labeled (manual pick, model detection, field survey), or what triggered it.
3. **Multi-sensor datacubes.** Hazard analysis fuses seismic, hydrologic, meteorologic, and geodetic sensors clipped to an area of interest — in our case Zarr stores holding an `xarray.DataTree` with per-sensor groups and possibly distinct time dimensions. GeoCroissant describes one gridded product well; it has no terms for the group structure, per-group modality, or time alignment of a fused cube.

`hazcr` adds ~25 terms covering these three gaps, and nothing else. Everything already expressible in Croissant core, RAI, or GeoCroissant stays in those namespaces.

## Conformance

A dataset using this vocabulary declares:

```json
"dct:conformsTo": [
  "http://mlcommons.org/croissant/1.1",
  "http://mlcommons.org/croissant/geo/1.0",
  "https://gaia-hazlab.github.io/geocroissant-hazards/0.1"
]
```

and includes the namespace in its `@context`:

```json
"hazcr": "https://gaia-hazlab.github.io/geocroissant-hazards/"
```

## Vocabulary

### Classes

| Term | Applied to | Description |
|---|---|---|
| `hazcr:SeismicWaveformSet` | `cr:RecordSet` dataType | A collection of waveform traces with station and trace metadata, typically a SeisBench-format `metadata.csv` + `waveforms.hdf5` pair. |
| `hazcr:HazardEvent` | `cr:RecordSet` dataType | A catalog of hazard occurrences (earthquakes, landslides, debris flows, ...) usable as ML labels. |
| `hazcr:SensorDatacube` | `sc:FileObject` / `sc:FileSet` | A multi-sensor datacube for an area of interest, e.g. a Zarr store holding an `xarray.DataTree` with one group per sensor product. |

### Waveform and station properties (SeisBench-aligned)

Each property notes the corresponding SeisBench metadata column where one exists, so a SeisBench dataset can be described mechanically.

| Term | Range | SeisBench column | Description |
|---|---|---|---|
| `hazcr:networkCode` | Text | `station_network_code` | FDSN network code (e.g. `UW`). |
| `hazcr:stationCode` | Text | `station_code` | Station code (e.g. `RATT`). |
| `hazcr:channelCode` | Text | `trace_channel` | SEED channel code (e.g. `HHZ`, `EHZ`). |
| `hazcr:locationCode` | Text | `station_location_code` | SEED location code. |
| `hazcr:samplingRateHz` | Number | `trace_sampling_rate_hz` / `data_format.sampling_rate` | Sampling rate in Hz. |
| `hazcr:componentOrder` | Text | `data_format.component_order` | Component order of multi-component traces (e.g. `ZNE`). |
| `hazcr:dimensionOrder` | Text | `data_format.dimension_order` | Array dimension order (e.g. `CW` for channel × sample). |
| `hazcr:traceCategory` | Text | `trace_category` | What the trace records: `earthquake`, `landslide`, `debris_flow`, `noise`, ... |
| `hazcr:instrumentMetadata` | URL | — | Link to instrument/response metadata (FDSN StationXML or equivalent). |
| `hazcr:seisbenchCompatible` | Boolean | — | True if the resource can be opened directly with `seisbench.data.WaveformDataset`. |

### Hazard event (label) properties

Column naming follows the SeisBench `category_parameter_unit` convention where units apply.

| Term | Range | Description |
|---|---|---|
| `hazcr:eventType` | Text (enum) | One of `earthquake`, `landslide`, `debris_flow`, `rockfall`, `lahar`, `avalanche`, `flood`, `thunderquake`, `subsidence`, `other`. |
| `hazcr:originTime` | DateTime | Event origin or onset time (UTC). |
| `hazcr:sourceLatitudeDeg` | Number | Source latitude, decimal degrees (SeisBench `source_latitude_deg`). |
| `hazcr:sourceLongitudeDeg` | Number | Source longitude, decimal degrees (SeisBench `source_longitude_deg`). |
| `hazcr:sourceDepthKm` | Number | Source depth in km, where meaningful (SeisBench `source_depth_km`). |
| `hazcr:magnitude` | Number | Event magnitude or size measure. |
| `hazcr:magnitudeType` | Text | Magnitude scale (`ml`, `mw`, `md`) or size descriptor (volume class for landslides). |
| `hazcr:triggeredBy` | `hazcr:HazardEvent` / URL | The event or forcing that triggered this one (e.g. an atmospheric-river storm triggering a debris flow; an earthquake triggering liquefaction). |
| `hazcr:labelMethod` | Text (enum) | How the label was produced: `manual_pick`, `model_detection`, `field_survey`, `remote_sensing`, `catalog_import`. |
| `hazcr:catalogSource` | URL / CreativeWork | The authoritative catalog the events came from (e.g. USGS ComCat, GLC). |

### Multi-sensor datacube properties

| Term | Range | Description |
|---|---|---|
| `hazcr:sensorModality` | Text (enum) | Per group: `seismic`, `geodetic`, `hydrologic`, `meteorologic`, `remote_sensing`, `geotechnical`. |
| `hazcr:groupPath` | Text | Path of the group inside the store (e.g. `/prism`, `/synoptic`). |
| `hazcr:timeDimension` | Text | Name of the group's time dimension (`time`, or e.g. `prism_time` when native cadences are preserved). |
| `hazcr:timeAlignment` | Text (enum) | `native` (each sensor keeps its own cadence) or `resampled` (merged onto a common time axis). |
| `hazcr:aoiGeometry` | URL / GeoShape | The area-of-interest polygon the cube was clipped to. |
| `hazcr:stagingTool` | SoftwareApplication / Text | Tool and version that produced the cube (e.g. `gaia-cli 0.1`). |
| `hazcr:stagingCommand` | Text | Reproducible invocation (e.g. `gaia stage all -i skagit.json -s 2025-12-01 -e 2025-12-20`). |

## Examples

- [`examples/seismic-waveforms.jsonld`](examples/seismic-waveforms.jsonld) — a SeisBench-format waveform dataset for surface-event (landslide/debris-flow) detection.
- [`examples/multisensor-datacube.jsonld`](examples/multisensor-datacube.jsonld) — a staged multi-sensor Zarr datacube (Skagit basin atmospheric-river event) produced by `gaia stage`.

The machine-readable context is in [`context.jsonld`](context.jsonld); RDF definitions are in [`vocab/hazcr.ttl`](vocab/hazcr.ttl).

## Relationship to other standards

- **Croissant core / RAI / GeoCroissant** — `hazcr` is additive. It never redefines a term that exists upstream; if a future GeoCroissant release adds equivalent terms, the `hazcr` term will be deprecated in favor of the upstream one.
- **SeisBench** — column names and units follow the SeisBench `category_parameter_unit` schema so that description of the ~15 community benchmark datasets is mechanical.
- **FDSN / StationXML / QuakeML** — codes and instrument metadata point at the authoritative FDSN documents rather than duplicating them.
- **STAC / GeoZarr** — a `hazcr:SensorDatacube` will typically also be a STAC asset; Croissant metadata answers "is this ML-ready", STAC answers "what asset exists where/when".

## Status and contributing

This is a 0.1 draft written to seed discussion in the MLCommons GeoCroissant workstream. Issues and PRs welcome — term proposals should state the dataset that needs the term and why no existing Croissant/GeoCroissant term covers it.

## License

Vocabulary and documentation: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Croissant and GeoCroissant are © MLCommons Association and contributors (CC BY-ND 4.0); this repository references them by link and does not modify them.
