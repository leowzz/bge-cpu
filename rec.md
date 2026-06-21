uv run hf download BAAI/bge-m3 \
    --local-dir ./models/bge-m3 \
    --include "*.json" \
    --include "*.txt" \
    --include "*.model" \
    --include "*.safetensors"

uv run hf download BAAI/bge-m3 pytorch_model.bin  --local-dir ./models/bge-m3


