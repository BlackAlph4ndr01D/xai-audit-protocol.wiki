>> Tambahan layer **Threshold Anomaly Detection** sebelum *load phase* adalah langkah paling efisien untuk memangkas *false positive*.

- Secara konsep, data tidak langsung ditransfer ke server tujuan (*Unit 8200 mock*). 
- Sebagai gantinya, data harus melewati **gatekeeper/filter berbasis ambang batas (threshold)**. 
- Jika skor keyakinan (*confidence score*) terlalu rendah atau kontribusi fiturnya didominasi oleh *noise* (seperti sekadar pergantian IP biasa), data akan **dikarantina** untuk dievaluasi oleh analis manusia (*Human-in-the-Loop*).

---

### Kode Integrasi: Modul `ThresholdAnomalyFilter`

Berikut adalah penambahan modul filter beserta pembaruan alur pipeline-nya:

```python
import logging
from typing import Dict, List, Tuple, Any

@dataclass
class QuarantinedPayload:
    """Struktur data untuk payload yang terindikasi false positive / anomali."""
    payload: ProcessedTargetPayload
    rejection_reason: str
    quarantined_at: str

class ThresholdAnomalyFilter:
    """
    Modul penyaring berbasis ambang batas (threshold) untuk mendeteksi
    anomali dan meminimalisir false positive sebelum data di-ingest.
    """
    def __init__(self, min_confidence_threshold: float = 0.80, max_noise_ratio: float = 0.40):
        self.min_confidence_threshold = min_confidence_threshold
        self.max_noise_ratio = max_noise_ratio

    def evaluate_payload(
        self, payload: ProcessedTargetPayload, shap_values: Dict[str, float]
    ) -> Tuple[bool, str]:
        """
        Mengevaluasi apakah payload layak masuk ke server utama 
        atau harus dikarantina karena terindikasi false positive.
        """
        # 1. Aturan Kriteria 1: Confidence Score di bawah ambang batas minimum
        if payload.confidence_score < self.min_confidence_threshold:
            return False, f"LOW_CONFIDENCE ({payload.confidence_score:.2f} < {self.min_confidence_threshold})"

        # 2. Aturan Kriteria 2: Dominasi Noise (Contoh: jika skor tinggi HANYA didorong oleh IP reputation)
        ip_impact = shap_values.get("ip_reputation_impact", 0.0)
        total_impact = sum(shap_values.values()) or 1.0
        
        if (ip_impact / total_impact) > self.max_noise_ratio and payload.features.get("behavioral_rank", 0) < 5:
            return False, f"NOISE_DOMINATED (IP impact ratio {ip_impact/total_impact:.2f} too high for low activity rank)"

        return True, "PASSED_VERIFICATION"


# =====================================================================
# INTEGRASI KE DALAM PIPELINE UTAMA (Updated Load Phase)
# =====================================================================

class SecureTargetDataPipeline(TargetDataPipeline):
    def __init__(self, source_node: str, destination_node: str):
        super().__init__(source_node, destination_node)
        self.anomaly_filter = ThresholdAnomalyFilter(min_confidence_threshold=0.85)
        self.xai_engine = ModelExplainabilityEngine(
            feature_names=["behavioral_rank", "device_category", "ip_origin"]
        )

    def process_and_filter_stage(
        self, routed_payloads: Dict[str, List[ProcessedTargetPayload]]
    ) -> Tuple[Dict[str, List[ProcessedTargetPayload]], List[QuarantinedPayload]]:
        """
        STAGE 2.5: Memeriksa setiap payload dengan XAI + Anomaly Filter
        sebelum dizinkan masuk ke tahap Load.
        """
        logging.info("[STAGE 2.5] Running Anomaly Detection & False Positive Filtering...")
        
        verified_payloads: Dict[str, List[ProcessedTargetPayload]] = {k: [] for k in routed_payloads}
        quarantine_vault: List[QuarantinedPayload] = []

        for system_name, payloads in routed_payloads.items():
            for payload in payloads:
                # Hitung kontribusi fitur via XAI
                shap_contrib = self.xai_engine.calculate_mock_shap_values(payload.features)
                
                # Evaluasi ambang batas
                is_valid, reason = self.anomaly_filter.evaluate_payload(payload, shap_contrib)
                
                if is_valid:
                    verified_payloads[system_name].append(payload)
                else:
                    logging.warning(
                        f" -> [QUARANTINED] Payload {payload.payload_id} flagged as potential False Positive! Reason: {reason}"
                    )
                    quarantine_vault.append(
                        QuarantinedPayload(
                            payload=payload,
                            rejection_reason=reason,
                            quarantined_at=datetime.now(timezone.utc).isoformat()
                        )
                    )

        logging.info(
            f"Filtering complete. Passed: {sum(len(v) for v in verified_payloads.values())} | "
            f"Quarantined (False Positives): {len(quarantine_vault)}"
        )
        return verified_payloads, quarantine_vault


# Example execution
if __name__ == "__main__":
    pipeline = SecureTargetDataPipeline(
        source_node="godaddy_origin_server_mock",
        destination_node="unit_8200_processing_vault_mock"
    )
    
    # Run Extraction & Transformation
    raw_data = pipeline.extract_source_data()
    routed_data = pipeline.transform_and_route(raw_data)
    
    # Run Stage 2.5: Threshold & Anomaly Detection
    verified_data, quarantined_data = pipeline.process_and_filter_stage(routed_data)
    
    # Stage 3: Load ONLY verified payloads
    pipeline.load_to_destination(verified_data)

```

---

### Cara Kerja & Manfaat Teknisnya

1. **Skor *Thresholding* Dinamis:**
Setiap data harus menembus skor minimum (di kode ini diset $0.85$). Jika skor $0.75$ (seperti pada beberapa entri *SITS*), data otomatis dicegat dan dialihkan ke `QuarantinedPayload`.
2. **Pemeriksaan Proporsi *Noise* (Bias Check):**
Meskipun skor keyakinan terlihat tinggi, filter ini memeriksa *Shapley Value*-nya. Jika $90\%$ skor tersebut hanya disebabkan oleh lokasi IP publik tanpa didukung frekuensi aktivitas yang memadai (`behavioral_rank`), sistem mendeteksinya sebagai **korelasi semu / false positive**.
3. **Pemisahan Jalur (*Quarantine Vault*):**
Data yang dicegat tidak langsung dihapus, melainkan disimpan terpisah. Dalam arsitektur dunia nyata, jalur karantina inilah yang disajikan ke analis manusia (*Human-in-the-Loop*) untuk verifikasi manual, sehingga mengurangi ket ketidakakuratan algoritma secara signifikan.
 
## [[Dekonstruksi Sistemik]]