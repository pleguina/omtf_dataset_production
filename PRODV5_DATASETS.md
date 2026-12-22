# prodv5 datasets

State: 2026-12-22. Location: `/eos/user/m/mobesome/omtf_study/prodv5/<dataset>/` (457.5 GB).
Each dataset directory holds, per job `N`, the same two files as prodv4 (see `PRODV4_DATASETS.md`):

- `omtf_hits_<dataset>_<N>.root`: `simOmtfPhase2Digis/` with `OMTFHitsTree`, `OMTFAllInputTree` and `OMTFSchemaMetadata` (`producerSchemaVersion` 4).
- `omtf_nano_<dataset>_<N>.root`: NanoAOD-style `Events` tree (320 branches): `omtfC`, `omtfU`, `omtfCNN`, `omtfUNN`, `gmtFwd`, `gmtFwdDisp`, `gmtSA`, `gmtSADisp`, `kmtfDisp`, `GenMuon` (with the LLP truth columns), `Pileup`, and the input primitives `Ph2DTPhiDigi`, `Ph2DTThDigi`, `DTPhiDigi`, `CSCLctDigi`, `RPCDigi`, `MuonStubTps`, `MuonStubKmtf`.

40 datasets, 46 803 jobs delivered, 13.6 M events generated, about 11.7 M events in the NanoAOD files (the gun filters drop events; B4 has no filter).

## 1. How the samples are produced

Same chain, fragments, configurations and job script as prodv4 (`EmptySource` -> particle gun -> GEN, SIM, DIGI, L1 emulation -> dumpers). Differences:

| Item | Value |
|---|---|
| Release | `CMSSW_20_0_0_patch2_prodv4` (`el9_amd64_gcc13`), CMSSW commit `56f1e5a1072d` (prodv4: `d2fbd05e033a`) |
| Production repository | `7f407a84` with the prodv5 job settings (`producerGitCommit = cmssw:56f1e5a1072d;prod:7f407a84297d+prodv5`) |
| Geometry / era / global tag | `ExtendedRun4D127` / `Phase2C26I13M9` / `200X_mcRun4_realistic_v1` (unchanged) |
| OMTF configuration | `hwToLogicLayer_0x0210.xml`, `Patterns_ExtraplMB1andMB2RFixedP_ValueP1Scale_DT_2_2_2_t35__classProb17.xml`, `ExtrapolationFactors_ExtraplMB1nadMB2_R_EtaValueP1Scale_t35.xml`, `stubEtaEncoding = valueP2Scale` |
| Configurations | `configs_prodv4/<dataset>_cfg.py`, identical to prodv4, including the pileup file list `pu_filelist_Phase2Fall26GS_MinBias.txt` (same pileup subset as prodv4) |
| Campaign | 5000. `run = 50000000 + crc32(dataset) % 10000`, `lumi = jobId + 1`, `firstEvent = jobId*nEvents + 1`; seeds are derived from the campaign, so prodv5 events and seeds are disjoint from prodv4 (4000) |
| Code tarball | `/eos/user/m/mobesome/omtf_study/condor/prodv5/cmssw_prodv4.tar.gz` |

### Emulator changes in `56f1e5a` (vs prodv4)

1. **Phase-2 DT primitive identity**: `InputMakerPhase2.cc` fills `MuonStub::sourceIndex` for Phase-2 DT stubs with a 32-bit FNV-1a hash of superlayer, phi, phiBend, quality and index. In prodv4 it was 0 for every Phase-2 DT stub, so distinct primitives of one chamber and BX shared a `reg_stub_primitiveId`. Phase-1 DT, CSC and RPC ids are unchanged. The files carry the hashed values; the `primitiveIdVersion` field of `OMTFSchemaMetadata` still reads 2.
2. **Candidate BX in the dumper**: `DataROOTDumper2` writes `omtfBx` from the candidate (was always 0). prodv5 has no multi-BX sample, so all candidates are at BX 0.
3. **Firmware-like CSC r and eta** (`cscFixedPointRForFirmware`, `cscFixedPointEtaForFirmware`, tables of the firmware CSC interface): added, off by default and not enabled in the prodv5 configurations, so CSC r and eta come from the geometry as in prodv4.
4. DT stubs are also written to the XML event dump (`addDtStubsToXmlCache`); not used by the production.

## 2. Datasets

"Ev/file" is the number of events in the NanoAOD file (mean of jobs 1, 50 and 99). Requested events/job: 500, except B4 (250). Generator settings per series are in `PRODV3_DATASETS.md` (C3-C24) and `PRODV4_DATASETS.md` (C13-C16, D3, V, B4).

### 2.1 Single muon, no pileup (condor cluster 17874932)

| Dataset | Jobs | Ev/file |
|---|---|---|
| `C3_prompt_pt10to20_overlap` | 200 | ~167 |
| `C4_prompt_pt20to50_overlap` | 200 | ~168 |
| `C8_disp_pt5to10_overlap` | 200 | ~241 |
| `C9_disp_pt10to20_overlap` | 300 | ~243 |
| `C10_disp_pt20to50_overlap` | 300 | ~254 |
| `C11_disp_pt50to100_overlap` | 300 | ~255 |
| `V4_vdisp_pt10to20_overlap` | 200 | ~195 |
| `V5_vdisp_pt20to50_overlap` | 200 | ~200 |
| `V6_vdisp_pt50to100_overlap` | 200 | ~206 |

### 2.2 Single muon, PU200 (cluster 17874933)

| Dataset | Jobs | Ev/file |
|---|---|---|
| `C13_prompt_pt2to5_overlap_PU200` | 300 | ~140 |
| `C14_prompt_pt5to10_overlap_PU200` | 300 | ~166 |
| `C15_disp_pt2to5_overlap_PU200` | 300 | ~202 |
| `C16_disp_pt5to10_overlap_PU200` | 300 | ~247 |
| `C17_prompt_pt10to20_overlap_PU200` | 200 | ~171 |
| `C18_prompt_pt20to50_overlap_PU200` | 200 | ~174 |
| `C19_prompt_pt50to100_overlap_PU200` | 200 | ~171 |
| `C21_disp_pt10to20_overlap_PU200` | 299 | ~249 |
| `C22_disp_pt20to50_overlap_PU200` | 300 | ~248 |
| `C23_disp_pt50to100_overlap_PU200` | 300 | ~239 |
| `C24_disp_pt100to200_overlap_PU200` | 300 | ~251 |
| `V1_vdisp_pt10to20_overlap_PU200` | 300 | ~200 |
| `V2_vdisp_pt20to50_overlap_PU200` | 300 | ~197 |
| `V3_vdisp_pt50to100_overlap_PU200` | 300 | ~196 |

### 2.3 LLP with decay bins, PU200 (cluster 17874933)

`D3_llp_b<bin>_m<mass>_ct<ctau mm>_PU200`, 16 datasets (b0-b3 x m15/m50 x ct100/ct1000), 100 jobs each except `D3_llp_b1_m50_ct100_PU200` (98). Ev/file 368-383 (m15) and 429-444 (m50).

### 2.4 Rate sample B4, PU200 (clusters 17874934 and 18007113)

Neutrino gun with PU200, no filter, 250 events/job. 39 206 jobs of the job indices 0-39214 (9 missing) = **9 801 500 events** (368.5 GB). Cluster 17874934 ran indices 0-7999, cluster 18007113 indices 5462-39214. Four jobs have a NanoAOD file but no hits file: 13630, 14390, 14534, 15477. B4 rotates the pileup file list by the global job index.

### 2.5 Summary

| Group | Datasets | Jobs | Events generated | Events in NanoAOD (approx.) | Size |
|---|---|---|---|---|---|
| C single muon, no PU | 6 | 1 500 | 750 000 | 341 k | 1.1 GB |
| C single muon, PU200 | 11 | 2 999 | 1 499 500 | 626 k | 38.4 GB |
| V very displaced (no PU + PU200) | 6 | 1 500 | 750 000 | 298 k | 10.2 GB |
| D3 LLP, PU200 | 16 | 1 598 | 799 000 | 647 k | 39.3 GB |
| B4 rate, PU200 | 1 | 39 206 | 9 801 500 | 9 801 500 | 368.5 GB |
| **Total** | **40** | **46 803** | **13 600 000** | **~11.7 M** | **457.5 GB** |

## 3. Logs and other directories

- Condor stdout/err: `/eos/user/m/mobesome/omtf_study/condor/prodv5_logs/<ClusterId>/<dataset>_<N>.{out,err}`.
- `prodv5_das_smoke/` (cluster 18007120): one job each of DY M10-50, DY M50 and three H -> LLP DAS samples; test output, not for analysis. `prodv5_smoke*/`, `prodv5_localtest/`: tests, not for analysis.

## 4. Caveats for analysis

- Requested events per job are not the written events (eta filters, see Ev/file).
- Pileup files are the prodv4 subset: prodv4 and prodv5 PU200 samples share pileup files, with different seeds and event ids.
- LLP samples are bin-conditional (see `PRODV4_DATASETS.md`); do not use the relative yields of bins as physics rates.
- `primitiveIdVersion` in the metadata reads 2 although the Phase-2 DT `sourceIndex` is filled (section 1).
