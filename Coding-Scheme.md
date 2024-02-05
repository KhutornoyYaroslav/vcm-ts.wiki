The coding scheme is shown in figure below.
Abbreviations:
* FE - feature extraction
* FC - feature compression
* FD - feature decompression
* FG - frame generation

![vcm-ts-scheme](https://github.com/KhutornoyYaroslav/vcm-ts/assets/14371045/d3e017d3-ee48-4981-973f-bf5af50e4ab9)

There are three possible coding modes:
1. Only video layer. Compress video as usual by standard h265 encoder. Feature layer is disabled.
2. Only feature layer. Compress features for machine analytics by AI encoder. Video layer is disabled. Feature can also be decoded to low-quality video frames for human perception. Low rate, low visual quality, but high machine analytic accuracy.
3. Video layer + feature layer. Trade-off between (1) and (2) modes.
