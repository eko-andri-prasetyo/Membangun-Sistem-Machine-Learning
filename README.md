# SMSML_EkoAndriPrasetyo (Template Full: Kriteria 1-4)

Folder ini adalah **template lengkap** dari awal sampai akhir untuk submission kelas *Membangun Sistem Machine Learning*.

## Yang HARUS kamu ubah sebelum submit
1) Ganti nama folder sesuai format:
   `SMSML_EkoAndriPrasetyo`
2) Isi file tautan:
   - `Eksperimen_SML_EkoAndriPrasetyo.txt` -> link repo public Kriteria 1
   - `Workflow-CI.txt` -> link repo public Kriteria 3
3) Ganti nama dashboard Grafana jadi **ekoandriprasetyo** (penting untuk Kriteria 4)
4) Ganti semua placeholder screenshot di folder:
   - `Membangun_model/screenshoot_dashboard.jpg`
   - `Membangun_model/screenshoot_artifak.jpg`
   - `Monitoring dan Logging/1.bukti_serving/*`
   - `Monitoring dan Logging/4.bukti monitoring Prometheus/*`
   - `Monitoring dan Logging/5.bukti monitoring Grafana/*`
   - `Monitoring dan Logging/6.bukti alerting Grafana/*`

## Catatan penting tentang repo
- Kriteria 1 dan Kriteria 3 biasanya diminta sebagai **repo terpisah** dan **public**.
  Template folder repo Kriteria 3 disediakan di `Workflow-CI_template_repo/`.
  Kamu tinggal copy folder itu ke repo baru.

## Jalankan cepat (local)
### Kriteria 1
```bash
cd Eksperimen_SML_EkoAndriPrasetyo
python preprocessing/automate_EkoAndriPrasetyo.py --input namadataset_raw/credit_scoring_raw.csv --output preprocessing/namadataset_preprocessing/credit_scoring_preprocessed.csv
```

### Kriteria 2
```bash
cd Membangun_model
pip install -r requirements.txt
python modelling.py
mlflow ui --port 5000
```

### Kriteria 4
Ikuti README di `Monitoring dan Logging/` atau jalankan docker compose di `Monitoring dan Logging/extras_docker_grafana/`.
