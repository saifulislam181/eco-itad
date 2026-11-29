# Eco-ITAD

An on-premise diagnostic and carbon-accounting prototype for IT asset disposition (ITAD). It reads storage-endurance telemetry, installed memory and a short compute benchmark, combines them into a health score, and estimates the embodied carbon avoided by reusing the device. The result is a PDF certificate rendered in memory with a SHA-256 digest.

**Status: research prototype.** The certificate is a self-issued attestation, not third-party verified. Evaluated on three Windows machines only. See [Limitations](#limitations).

## Paper

Md. Saiful Islam and Joyshree Sarkar, *Eco-ITAD: On-Premise Automated Hardware Diagnostics and Scope 3 Carbon Accounting for Sustainable IT Asset Disposition.*

- Earlier preprint (v2): Research Square, DOI 10.21203/rs.3.rs-10500424/v2
- The v3 paper evaluates commit `5f65daa` (tag `v3-paper-build`). Later commits change documentation and repository layout only, unless noted in the changelog.

## How it works

| Piece | What it does |
|---|---|
| `diagnostics.py` | Reads S.M.A.R.T./NVMe telemetry via `smartctl`, memory via `psutil`, and runs a fixed single-threaded benchmark |
| `carbon.py` | Remaining-service-life carbon allocation (pure functions) |
| `ledger.py` | Renders the PDF certificate into an `io.BytesIO` buffer and hashes it |
| `sanitize_safe.py` | Read-only NVMe sanitisation capability probe and an optional file-backed throughput test |
| `app.py` | Local Flask service on `127.0.0.1:5000` |
| `config.py` | All model constants |

Score: `S_health = 0.4*H_s + 0.3*H_m + 0.3*H_c` (storage, memory, compute).
Credit: `C_saved = C_embodied * S_health * R_life * gamma_rec`, with `R_life = max(0, 1 - hours/43800)`.

`C_embodied = 320 kg CO2e` is a representative baseline parameter, not a verbatim published figure. `gamma_rec = 0.6875` is an author-set coefficient, not a DEFRA factor. Both are configurable in `config.py`, and the paper gives a sensitivity table.

## Requirements

- Python 3.11+
- [smartmontools](https://www.smartmontools.org/) (`smartctl` on the PATH)
- Optional: `nvme-cli` for the NVMe capability probe
- Python packages: `pip install -r requirements.txt`

## Run

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Endpoints (local only):

- `GET /health`: JSON diagnostics
- `GET /capability`: read-only sanitisation probe
- `GET /scan-and-certify`: PDF certificate (optional `?virtual=1` runs a file-backed write benchmark, which writes a temporary 256 MiB file)

## Reproducing the paper's checks

- `verify_zero_write.py`: process-level write-byte test for certificate generation (idle, certificate, and a positive control).
- `benchmark.py`: runtime measurements. Raw data are in `results/`.
- The build files hashed in the paper are `app.py`, `config.py`, `diagnostics.py`, `ledger.py`, `benchmark.py` (SHA-256 values are in the paper's appendix).

## Limitations

- The compute term depends on host power mode and thermal state. On one laptop a Windows power setting changed throughput 3.6-fold.
- HDDs expose no endurance attribute, so the verdict is INDETERMINATE and no credit is issued. Reallocated sectors are not yet used in the score.
- The zero-write claim covers only the certificate-building call, measured with a process-level counter.
- The health score has not been validated against post-redeployment failure data.
- Sanitisation is not performed. The tool reports capability only, and it reads NOT ATTESTED when the probe cannot run.
- Three machines, Windows only. Linux and macOS behaviour is untested.

## Licence and citation

GPL-3.0 (see `LICENSE`). If you use this work, please cite the paper above. Add a `CITATION.cff` once the paper has a final reference.
