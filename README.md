# MedPix-VQA-part6（MedPix-VQA，第 6／6 個）

這個 repo 放：`train-00005-of-00006.parquet` part06～part07、`validation-00000-of-00001.parquet` part00～part07。

MedPix-VQA 整份 2.87 GB，分成 6 個 repo，每個約 0.5 GB，給有大小限制的鏡像工具下載。要用某個檔案，放它的 repo 都要下載，對照表在下面。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 醫學影像問答 |
| 訓練步驟 | ⑤ SFT |
| 規模 | 20,500 題 |
| 用到的訓練框架 | NeMo AutoModel（131 份圖文 recipe 裡有 91 份） |
| 授權 | Apache-2.0 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `MedPix-VQA/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[mmoukouba/MedPix-VQA](https://huggingface.co/datasets/mmoukouba/MedPix-VQA)，revision `69eb219d477ab8699296da1fd6b89beb768042d3`，2026-12-18 下載，收錄 8 個檔案、2,866,879,770 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`MedPix-VQA/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 3,001 | part1 |
| `data/train-00000-of-00006.parquet` | 412,558,738 | part1:00-08 |
| `data/train-00001-of-00006.parquet` | 411,501,182 | part1:00,part2:01-08 |
| `data/train-00002-of-00006.parquet` | 412,026,847 | part2:00-01,part3:02-08 |
| `data/train-00003-of-00006.parquet` | 410,770,866 | part3:00-02,part4:03-07 |
| `data/train-00004-of-00006.parquet` | 417,192,978 | part4:00-04,part5:05-08 |
| `data/train-00005-of-00006.parquet` | 409,406,488 | part5:00-05,part6:06-07 |
| `data/validation-00000-of-00001.parquet` | 393,419,670 | part6:00-07 |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。每個 repo 另外都有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。`stored_as` 的 `part2:007-016` 表示 part2 放 `.part007`–`.part016`。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/MedPix-VQA-part1) | `README.md`、`train-00000-of-00006.parquet` part00～part08、`train-00001-of-00006.parquet` part00 | 463.9 MB |
| [part2](https://github.com/chihyu-wang-tsmc/MedPix-VQA-part2) | `train-00001-of-00006.parquet` part01～part08、`train-00002-of-00006.parquet` part00～part01 | 462.9 MB |
| [part3](https://github.com/chihyu-wang-tsmc/MedPix-VQA-part3) | `train-00002-of-00006.parquet` part02～part08、`train-00003-of-00006.parquet` part00～part02 | 463.4 MB |
| [part4](https://github.com/chihyu-wang-tsmc/MedPix-VQA-part4) | `train-00003-of-00006.parquet` part03～part07、`train-00004-of-00006.parquet` part00～part04 | 513.5 MB |
| [part5](https://github.com/chihyu-wang-tsmc/MedPix-VQA-part5) | `train-00004-of-00006.parquet` part05～part08、`train-00005-of-00006.parquet` part00～part05 | 468.6 MB |
| [part6](https://github.com/chihyu-wang-tsmc/MedPix-VQA-part6) | `train-00005-of-00006.parquet` part06～part07、`validation-00000-of-00001.parquet` part00～part07 | 494.5 MB |

## 還原

全部 6 個都下載後，疊到同一個資料夾再合併分割檔：

```bash
for i in $(seq 1 6); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/MedPix-VQA-part$i.git; done
mkdir -p MedPix-VQA-full
for i in $(seq 1 6); do cp -r MedPix-VQA-part$i/MedPix-VQA MedPix-VQA-full/; done
cp MedPix-VQA-part1/{MANIFEST.tsv,SHA256SUMS} MedPix-VQA-full/
cd MedPix-VQA-full
for p in $(find MedPix-VQA -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `MedPix-VQA/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./MedPix-VQA")` 讀，或直接讀裡面的檔案。
