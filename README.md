# Gen2-IC

**Gen2-IC: Bridging Generative Models and Image Codecs through Latent Transport**

Yinhuan Huang, Hao Cao, Pu Chen, Wenqi Guo, Jungong Han, and Zhijin Qin  
Tsinghua University · AAAI 2027 Main Technical Track

[Read the paper and technical appendix on arXiv](https://arxiv.org/abs/2606.21030)

Gen2-IC is an image codec for ultra-low bitrates. The encoder compresses an image in the latent space of a pretrained variational autoencoder. At the decoder, the reconstructed latent anchors a single update near the end of the generative model’s schedule. The VAE decoder then maps the refined latent back to an image.

The paper evaluates this approach with Stable Diffusion 2.1, SANA-1.5, FLUX.1-dev, and Qwen-Image-2512. Each backbone uses its native latent space and scheduler, and the generative backbone runs only during decoding.
