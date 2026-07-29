# Tổng hợp mô hình TTS & ASR tiếng Việt — cập nhật đến 25/07/2026

## PHẦN 1: TTS (Text-to-Speech) tiếng Việt

### A. Model chuyên tiếng Việt, mới nhất (khuyên dùng)

| # | Model | Phát hành | Params | License | Voice cloning | Deploy | Ghi chú |
|---|-------|-----------|--------|---------|---------------|--------|---------|
| 1 | **VieNeu-TTS-v3-Turbo** ⭐ | ~11/07/2026 | 0.1B | Apache-2.0 | Có (3–5s) | CPU (ONNX/GGUF), GPU | **Được dùng nhiều nhất: 318k downloads/tháng**. 48kHz, code-switch Việt–Anh, emotion cues `[cưởi]` `[thở dài]` |
| 2 | VieNeu-TTS-v2 | 05/2026 | 0.5B/0.3B | Apache-2.0 | Có | CPU real-time 24kHz, GGUF Q4/Q8 | Podcast mode multi-speaker, giọng Bắc + Nam |
| 3 | **Valtec-TTS** | 04/2026 | 74.8M | CC BY-NC 4.0 (không TM) | Có (3–10s) | CPU, ONNX, Docker, app .exe | Nhẹ nhất, RTF ~0.24, 5 giọng Bắc/Nam, prosody transfer |
| 4 | **Kokoro-Vietnamese** | 06/2026 | 82M | Apache-2.0 (base) | Không | Python/ONNX, sherpa-onnx (sắp) | 14 giọng, RTF ~0.03, 26.9k downloads/tháng |
| 5 | **gwen-tts-0.6B** (G-Group AI Lab) | 04/2026 | 0.6B | MIT | Có | GPU | Fine-tune Qwen3-TTS trên ~1000h audio TikTok tiếng Việt |
| 6 | F5-TTS-Vietnamese (hynt) | 2025, cập nhật 03/2026 | ~0.3B | CC BY-NC-SA | Có | GPU, Gradio Spaces | "Chuẩn cộng đồng": 54 likes, 21 Spaces tái sử dụng |
| 7 | zalopay/vietnamese-tts | 04/2025 | F5-TTS | CC-BY-4.0 | Có | GPU | ZaloPay fine-tune 200+h, license thoáng |
| 8 | ViZipvoice / KhanhTTS-OmniVoice | 06–09/2026 | ~123M | Apache-2.0 (base) | Có | ONNX, sherpa-onnx | ZipVoice/OmniVoice fine-tune tiếng Việt |
| 9 | viXTTS (CapLeaf) | 2024 | XTTS-v2 | CPML (không TM) | Có (6s) | GPU ≥4GB VRAM | Baseline lâu đời, lỗi câu ngắn <10 từ |
| 10 | Piper vi_VN | lâu đời | chục MB | CC-BY-4.0 (vais1000) | Không | ONNX, CPU/RPi/điện thoại | Siêu nhẹ cho edge, chất lượng trung bình |

**Links:** VieNeu: github.com/pnnbao97/VieNeu-TTS · Valtec: github.com/tronghieuit/valtec-tts · Kokoro-Vi: github.com/iamdinhthuan/Kokoro-Vietnamese · Gwen-TTS: huggingface.co/g-group-ai-lab/gwen-tts-0.6B

### B. Model đa ngôn ngữ có tiếng Việt

- **Chatterbox Multilingual v3** (Resemble AI, 06/2026): 25 ngôn ngữ gồm **tiếng Việt**, zero-shot cloning 10s, **MIT license**, chạy CPU/GPU. Đáng chú ý nhất nhóm multilingual.
- **Qwen3.5-Omni** (04/2026): speech output 29 ngôn ngữ **đã có tiếng Việt**.
- **Fish Audio S2 / s2-pro**: được tag `vi` trên HF (252k downloads/tháng) nhưng chưa có benchmark riêng cho tiếng Việt — cần tự test.
- API trả phí chất lượng cao: **Google Chirp 3 HD vi-VN** (6 giọng, near-human), **ElevenLabs v3** (74 ngôn ngữ), **MiniMax Speech-02**, và các dịch vụ Việt: FPT.AI, Zalo AI (Kiki), Vbee, Viettel AI.
- **Edge-TTS**: 2 giọng vi-VN miễn phí (HoaiMy, NamMinh) — nhanh nhất cho demo, nhưng API không chính thức.

### ⚠️ Kết quả âm tính (đừng nhầm)
**Qwen3-TTS, CosyVoice 2/3, VibeVoice TTS, IndexTTS2, XTTS v2 gốc, MeloTTS, Orpheus, Dia** — KHÔNG hỗ trợ tiếng Việt natively (phải dùng bản fine-tune cộng đồng).

---

## PHẦN 2: ASR (Speech-to-Text) tiếng Việt

### Bảng xếp hạng theo WER (benchmark gipformer 03/2026 trên 12 test set tiếng Việt)

| Hạng | Model | Params | VIVOS | FLEURS-vi | License | Điểm mạnh |
|------|-------|--------|-------|-----------|---------|-----------|
| 1 | **gipformer-65M-rnnt** (G-Group, 2026) | 65M | **4.12** | 12.92 | MIT | SOTA tổng thể, #1 trên 9/12 bộ test, tốt nhất call-center 3 miền, ONNX edge |
| 2 | **hynt/Zipformer-30M-RNNT-6000h** | 30M | 4.60 | 13.16 | Apache-2.0* | Quán quân VLSP 2025, sherpa-onnx int8 ~67MB, streaming CPU |
| 3 | khanhld/chunkformer-large-vie | 110M | 4.18 | 14.17 | (kiểm tra card) | LSVSC tốt nhất; thiếu dấu câu (O-WER cao) |
| 4 | **PhoWhisper-large** (VinAI) | 1.55B | 4.73 | 12.62 | BSD-3 | Ecosystem lớn nhất, đa vùng miền (26k người, 63 tỉnh) |
| 5 | VietASR (Interspeech 2025) | 68M | 6.92 | 14.76 | Apache-2.0 | SOTA GigaSpeech2-vi (7.68), pre-train 70k giờ YouTube |
| 6 | **Qwen3-ASR-1.7B** (01/2026) | 1.7B | 7.17 | **10.13** | Apache-2.0 | FLEURS tốt nhất, streaming native, 30 ngôn ngữ |
| 7 | Qwen3-ASR-0.6B | 0.6B | 10.23 | 13.11 | Apache-2.0 | Nhẹ + streaming, TTFT ~92ms |
| 8 | Parakeet-CTC-0.6B-Vietnamese (NVIDIA) | 600M | 7.76 | 16.11 | NVIDIA Open | Code-switch Việt–Anh, timestamps native, NeMo |

*license cần kiểm tra lại trên HF card.

### Model đáng chú ý khác

- **NVIDIA Nemotron 3.5 ASR Streaming 0.6B** (06/2026): streaming native (chunk 80ms–1120ms), vi-VN trong nhóm "transcription-ready", OpenMDW-1.1 commercial OK. Chưa có WER riêng cho tiếng Việt.
- **Microsoft VibeVoice-ASR** (03/2026): ~7–9B, transcribe **60 phút một lượt + diarization + timestamps** tích hợp, 50+ ngôn ngữ (được tag `vi`), ~8GB VRAM fp16 / 4-bit ~4GB. Phù hợp xử lý hội họp dài, không realtime.
- **PhoASR** (EACL 2026 Findings): benchmark mới nhất tiếng Việt; model whisper-small-3100h đạt N-WER 8.20, kèm word-level timestamps F1 83.68.
- **Whisper large-v3 / turbo**: baseline đa ngôn ngữ (FLEURS-vi 8.59), ecosystem lớn nhất (faster-whisper, whisper.cpp), nhưng yếu dấu/tone tiếng Việt hơn các model chuyên.
- **Moonshine Vietnamese** (58M): FLEURS-vi 8.82, ONNX siêu nhẹ cho edge.
- **ViStreamASR**: thư viện streaming tiếng Việt chạy CPU (RTF 0.34x), pip install là dùng.

### ⚠️ Kết quả âm tính
**SenseVoice** (chỉ zh/yue/en/ja/ko), **Kyutai STT** (en/fr), **Parakeet-TDT-0.6B-v3** (chỉ châu Âu), **NVIDIA Canary** — KHÔNG có tiếng Việt.

---

## PHẦN 3: GỢI Ý THEO USE-CASE (local AI dev)

| Nhu cầu | TTS | ASR |
|---------|-----|-----|
| Local + commercial + chất lượng cao nhất | **VieNeu-TTS-v3-Turbo** (Apache-2.0, CPU được) | **gipformer-65M** (MIT, ONNX) |
| Streaming realtime | VieNeu (GGUF streaming) | **hynt Zipformer-30M** (sherpa-onnx) / **Qwen3-ASR-0.6B** / Nemotron 3.5 |
| Siêu nhẹ, edge/embedded | Kokoro-Vi / Piper / Valtec | Moonshine-vi / wav2vec2-base-vi |
| Voice cloning | VieNeu-v3 / Valtec / Chatterbox v3 | — |
| Hội họp dài + tách người nói | — | **VibeVoice-ASR** |
| Đa ngôn ngữ (một model cho nhiều thứ tiếng) | Chatterbox v3 (MIT) | Qwen3-ASR-1.7B (Apache-2.0) |
| Dễ tích hợp nhất (ecosystem) | Edge-TTS (nhanh, free) | PhoWhisper + faster-whisper |
| Chất lượng cao nhất, chấp nhận API | Google Chirp 3 HD / ElevenLabs v3 / FPT.AI | FPT.AI / Zalo API |

**Combo đề xuất cho stack local (gắn MCP/tool):** VieNeu-TTS-v3-Turbo (TTS, Apache-2.0, chạy CPU) + gipformer-65M hoặc hynt Zipformer-30M (ASR, ONNX/sherpa-onnx) — toàn bộ chạy local không cần GPU, license thoáng, đều của cộng đồng Việt 2026.

---

## Nguồn tham khảo chính
- Benchmark ASR 12 test set: github.com/ggroup-ai-lab/gipformer (03/2026)
- VieNeu-TTS: github.com/pnnbao97/VieNeu-TTS, huggingface.co/pnnbao-ump
- PhoWhisper: github.com/VinAIResearch/PhoWhisper (arXiv 2406.02555)
- VietASR: github.com/zzasdf/VietASR (arXiv 2505.21527)
- Qwen3-ASR: arXiv 2601.21337
- PhoASR: arXiv 2603.14779 (EACL 2026 Findings)
- Valtec-TTS: github.com/tronghieuit/valtec-tts
- Kokoro-Vietnamese: github.com/iamdinhthuan/Kokoro-Vietnamese

**Lưu ý độ tin cậy:** WER VibeVoice-ASR/Nemotron 3.5 cho riêng tiếng Việt chưa có benchmark độc lập; license Kokoro-Vi weights và hynt Zipformer cần kiểm tra HF card trước khi dùng thương mại; khả năng tiếng Việt của Fish Speech S2 chưa xác nhận chính thức.
