<div align="center">

# FabricVision

Finds defects in fabric photos.

![YOLO26](https://img.shields.io/badge/YOLO26-0b193c?style=for-the-badge)
![PyTorch](https://img.shields.io/badge/PyTorch-ee4c2c?style=for-the-badge&logo=pytorch&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005ced?style=for-the-badge&logo=onnx&logoColor=white)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-ffd21e?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/momererkoc/FabricVision)

[Demo](https://fabricvision-iota.vercel.app) | [Video](docs/FabricVision_Prototype.mp4) | [Model](https://huggingface.co/momererkoc/FabricVision) | [Notebook](main.ipynb)

</div>

![Demo](docs/img/upload.png)

<p align="center"><img src="docs/img/demo.png" width="48%"> <img src="docs/img/scores.png" width="48%"></p>
<p align="center"><img src="docs/img/curves.png" width="60%"></p>

## What it does

- Finds needle marks, missing yarn, dirty spots, oil marks and holes.
- Runs in your browser.
- Shows the defect count, area and speed.

## Run

```bash
git clone https://github.com/momererkoc/FabricVision.git
cd FabricVision
pip install -r requirements.txt
hf download momererkoc/FabricVision best.pt --local-dir web
yolo export model=web/best.pt format=onnx imgsz=512 dynamic=True opset=17
python -m http.server -d web
```

Then open http://localhost:8000.

I used Python 3.11.

## Results

Test set, 204 images.

| | Precision | Recall | F1 | mAP50 | mAP50-95 |
|---|---|---|---|---|---|
| Mask | 0.881 | 0.873 | 0.875 | 0.901 | 0.520 |
| Box | 0.828 | 0.837 | 0.831 | 0.849 | 0.546 |

Pixel IoU is 0.703 and Dice is 0.796.

Needle marks are the worst class (mask mAP50 0.662, IoU 0.394).

## Data

I used the [FDSD dataset](https://doi.org/10.21227/bfz8-ks22) by Hashan et al.

| Train | Val | Test |
|---|---|---|
| 929 | 197 | 204 |

The dataset is not in this repo.

To train, put `Fabric Defect Segmentation Dataset (FDSD).zip` next to `main.ipynb` and run the notebook.

## Files

| Path | |
|---|---|
| `web/` | Browser demo |
| `main.ipynb` | Training and tests |
| `docs/` | Video, screenshots, scores |

## Notes

- The video and screenshots show the first version, made with Streamlit.
- The notebook needs an NVIDIA GPU.
- This is a prototype.

## License

[AGPL-3.0](LICENSE)

## Developer

<table align="center">
<tr>
<td align="center" width="220"><a href="https://github.com/momererkoc"><img src="https://github.com/momererkoc.png?size=160" width="110"><br><b>momererkoc</b></a></td>
</tr>
</table>
