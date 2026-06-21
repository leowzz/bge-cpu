uv run hf download BAAI/bge-m3 \
    --local-dir ./models/bge-m3 \
    --include "*.json" \
    --include "*.txt" \
    --include "*.model" \
    --include "onnx/model.onnx" \
    --include "onnx/model.onnx_data"
