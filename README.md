<p align="center">
  <img src="assets/pspace_logo.png" height="110" alt="P-Space">
</p>

<h2 align="center">P-Space: Can Post-Training Teach World Models Physics?</h2>

<p align="center">
  Wenzhen Li<sup>1,*</sup> · Xiaofang Wu<sup>2,*</sup> · Weitao Ma<sup>3,*</sup> · Haojian Huang<sup>4,5,*</sup> · Yunlong Jia<sup>6,*</sup> ·
  Chenxu Zhang<sup>7,*</sup> · Qiang Huang<sup>8</sup> · Qichao Zhao<sup>9</sup> · Chenpeng Wang<sup>10</sup> · Peiwen Wu<sup>11</sup> ·
  Ming Li<sup>12</sup> · Lei Zhang<sup>13</sup> · Xinjie Zhi<sup>11</sup> · Wei Zhai<sup>8,†</sup> · Dongfu Yin<sup>14,†</sup>
</p>

<p align="center">
  <sup>1</sup>University of Macau · <sup>2</sup>Hunan University · <sup>3</sup>City University of Hong Kong (Dongguan) ·
  <sup>4</sup>The University of Hong Kong · <sup>5</sup>The Hong Kong University of Science and Technology (Guangzhou) · <sup>6</sup>University of Southern California · <sup>7</sup>Imperial College London ·
  <sup>8</sup>Fudan University · <sup>9</sup>Tsinghua University · <sup>10</sup>Yixin · <sup>11</sup>Southern University of Science and Technology ·
  <sup>12</sup>The Hong Kong University of Science and Technology · <sup>13</sup>X Star Technology ·
  <sup>14</sup>Guangdong Laboratory of Artificial Intelligence and Digital Economy (SZ)
  <br>
  <sup>*</sup>Equal contribution · <sup>†</sup>Corresponding author · Project lead: Wenzhen Li
</p>

<p align="center">
  <a href="https://primorlee.github.io/P-Space/"><b>Project Page</b></a> ·
  <b>arXiv</b> (coming soon) ·
  <a href="https://huggingface.co/wenqqqq/P-Space"><b>Weights</b></a> ·
  <a href="https://huggingface.co/datasets/wenqqqq/P-Space"><b>Data</b></a>
</p>

<p align="center">
  <img src="assets/teaser.jpg" width="100%" alt="A model that has learned gravity by the current standard is a clock">
</p>

Fine-tuned on falling balls, a video world model generates correct free fall at every gravity, yet on a ball thrown
sideways it only slows the whole motion: it has learned a **clock, not gravity**. The cause is mechanical similarity:
training installs the cheapest transformation that leaves every training video unchanged. The installed variables
span a low-dimensional physical subspace of the model, **P-space**, whose axes (time scale and Froude number) are
visible in the activations, and in which every physical parameter is a line.

## Release plan

Code, post-trained models and data will be released by the **end of December 2026**.

- [x] Project page
- [ ] arXiv paper
- [ ] Rendering, post-training and analysis code
- [ ] Post-trained world models
- [ ] Rendered video datasets

## Citation

```bibtex
@article{li2026pspace,
  title   = {P-Space: Can Post-Training Teach World Models Physics?},
  author  = {Li, Wenzhen and Wu, Xiaofang and Ma, Weitao and Huang, Haojian
             and Jia, Yunlong and Zhang, Chenxu and Huang, Qiang and Zhao, Qichao
             and Wang, Chenpeng and Wu, Peiwen and Li, Ming and Zhang, Lei
             and Zhi, Xinjie and Zhai, Wei and Yin, Dongfu},
  journal = {arXiv preprint},
  year    = {2026}
}
```
