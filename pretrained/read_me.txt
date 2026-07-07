sudo apt update
sudo apt install git-lfs
git lfs install
hf download hfl/chinese-roberta-wwm-ext \
    config.json \
    pytorch_model.bin \
    vocab.txt \
    --local-dir ./chinese-roberta-wwm-ext