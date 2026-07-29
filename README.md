# Vietnamese ASR Model Benchmark

Kho mã nguồn này được thiết kế để benchmark các mô hình Automatic Speech Recognition (ASR) tiếng Việt một cách tái lập được. Mục tiêu là so sánh mô hình trên cùng audio manifest, cùng quy tắc chuẩn hoá transcript và cùng cách đo hiệu năng; đây không phải dịch vụ nhận dạng giọng nói, kho training, hay dự án TTS.

Tài liệu nghiên cứu ban đầu về các model có tại [vietnamese-tts-asr-models-2026.md](vietnamese-tts-asr-models-2026.md). Các số WER trong tài liệu đó là kết quả công bố bên ngoài, không phải kết quả do kho này sinh ra.

## Kiến trúc mục tiêu

```mermaid
flowchart LR
    M[Dataset manifests JSONL] --> R[Benchmark runner]
    C[Experiment config] --> R
    R --> A[ASR adapter]
    A --> P[Raw predictions]
    P --> E[Normalization and scoring]
    M --> E
    E --> O[Reproducible run artifacts]
```

- **Dataset manifests** giữ đường dẫn audio, transcript gốc, split và metadata license. Audio thô không được commit.
- **ASR adapters** gói từng SDK/model riêng biệt sau một giao diện chung. Adapter chỉ trả raw hypothesis, không tự chuẩn hoá text hoặc tính điểm.
- **Evaluation** chuẩn hoá tiếng Việt theo profile có phiên bản và tính WER/CER một cách độc lập với model.
- **Runner** điều phối batch hoặc streaming, đo thời gian, ghi lỗi theo từng utterance và xuất artifacts của lần chạy.
- **Configs** khai báo model revision, device, precision, decoding và scoring profile. Token, key và credential chỉ dùng biến môi trường.

Mỗi lần chạy sẽ tạo `results/<run_id>/run.json`, `predictions.jsonl`, `metrics.json` và `events.jsonl`. Kết quả chỉ có thể so sánh khi manifest checksum, model revision và normalization profile tương thích.

## Cấu trúc dự kiến

```text
configs/                    # experiment and model configuration
datasets/                   # manifests and dataset metadata, no raw audio
src/asr_benchmark/
  adapters/                 # provider/model integrations
  evaluation/               # normalization, WER/CER, reporting
  runner/                   # orchestration and artifact persistence
tests/                      # unit, adapter contract, integration, smoke
results/                    # generated and Git-ignored
reports/                    # curated reports tied to a run artifact
```

## Trạng thái hiện tại

Repository hiện có tài liệu nghiên cứu, kiến trúc và implementation plan; chưa có package Python, dependency, model adapter, dataset, hay benchmark command để chạy. Vì vậy các lệnh dưới đây là mục tiêu thiết kế, chưa thể thực thi:

```bash
asr-bench validate --config configs/experiments/gipformer-vivos.yaml
asr-bench run --config configs/experiments/gipformer-vivos.yaml
```

## Bắt đầu triển khai

Đọc [`.agents/PROJECT_CONTEXT.md`](.agents/PROJECT_CONTEXT.md) để nắm data/output contract, sau đó thực hiện các task theo thứ tự trong [`.agents/plans/asr-benchmark-bootstrap.md`](.agents/plans/asr-benchmark-bootstrap.md). Quy tắc về khả năng tái lập, license và adapter nằm tại [`.agents/AGENT_RULES.md`](.agents/AGENT_RULES.md); chiến lược test ở [`.agents/TESTING_GUIDE.md`](.agents/TESTING_GUIDE.md).

Trước khi chọn model đầu tiên, cần xác minh card của chính weights/revision sẽ dùng, license, khả năng chạy local, và cách cài đặt. Không suy diễn license thương mại từ base model hoặc từ model card ở revision khác.
