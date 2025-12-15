<div align="center">


<h1> SVTR-X: Enhanced Scene Text Recognition via Self-Distilled Mixture-of-Experts </h1>


</div>

## Dataset Source

The datasets used in this project are obtained from publicly available benchmarks for Chinese scene text recognition. We follow the dataset organization and evaluation protocols provided by the **Benchmarking Chinese Text Recognition** project released by Fudan University.

These datasets cover diverse real-world scenarios, including natural scenes, documents, signs, and complex backgrounds, and are widely adopted for evaluating Chinese text recognition models.

For detailed dataset descriptions, download links, and usage instructions, please refer to the original repository:

- Benchmarking Chinese Text Recognition (FudanVI):  
  https://github.com/FudanVI/benchmarking-chinese-text-recognition

All datasets are used for research purposes only. Please comply with the licenses and terms specified in the original repository.


## Quick Start



### Installation

- [PyTorch](http://pytorch.org/) version >= 1.13.0
- Python version >= 3.7

```shell
git clone https://github.com/lingyurou/svtrx
cd OpenOCR
# Ubuntu 20.04 Cuda 11.8
conda create -n openocr python==3.8
conda activate openocr
conda install pytorch==2.2.0 torchvision==0.17.0 torchaudio==2.2.0 pytorch-cuda=11.8 -c pytorch -c nvidia
pip install -r requirements.txt
```

### Training

```shell
# Multi GPU training
CUDA_VISIBLE_DEVICES=0,1,2,3 python -m torch.distributed.launch --nproc_per_node=4 tools/train_rec.py --c configs/rec/svtrv2/svtrv2_smtr_gtc_rctc_ch_jmsdmoe.yml
```

### Evaluation

```shell
python tools/eval_rec_all_en.py --c configs/rec/svtrv2/svtrv2_smtr_gtc_rctc_ch_jmsdmoe.yml
```

After a successful run, the results are saved in a csv file in `output_dir` in the config file.

### Inference

```shell
python tools/infer_rec.py --c configs/rec/svtrv2/svtrv2_smtr_gtc_rctc_ch_jmsdmoe.yml --o Global.infer_img=/path/img_fold or /path/img_file
```

______________________________________________________________________

## Citation

If you find our method useful for your reserach, please cite:

```bibtex
@inproceedings{Jian2025SVTRX,
      title={SVTR-X: Enhanced Scene Text Recognition via Self-Distilled Mixture-of-Experts},
      author={Jian Guo and Hanxin Cui and Wengang Tang and Xuehai Zhou and Xing Xu and Qianqian Cheng},
      booktitle={The Visual Computer},
      year={2025}
}
```

# Acknowledgement

This codebase is built based on the [OpenOCR](https://github.com/Topdu/OpenOCR). Thanks for their awesome work!
