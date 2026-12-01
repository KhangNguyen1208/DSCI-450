# WVU Symposium Poster Presentation

## Functional Data Analysis and Machine Learning Approaches to Visuo-Tactile Sensing

**Authors:** Khang Nguyen¹, Ignacio Segovia-Dominguez¹, Israel Martinez-Hernandez²
¹ School of Mathematical and Data Sciences, West Virginia University
² Lancaster University, United Kingdom

**Abstract:** Touch sensors that use a small camera to record how a soft gel deforms against an object are increasingly used in robotics, but they are built differently, and how their responses to the same touch compare is poorly understood. Their recordings are naturally continuous signals over time, which makes them well suited to functional data analysis, a branch of statistics that treats each curve as a single whole rather than as a list of separate measurements. This project asks how the signals of different touch sensors develop during a contact, and how these patterns differ from one sensor to another. Using a public dataset in which several camera-based sensors pressed the same objects, we convert each contact into a smooth curve and study both the curves and their rates of change. Functional principal component analysis is used to identify the main patterns of variation, which are then compared between sensors. Preliminary results indicate that the sensors differ not only in signal strength but also in how quickly a contact develops. More broadly, this work illustrates how functional data analysis can reduce complex sensor recordings to a few interpretable patterns, helping researchers compare and choose sensors.

**Data source:** Feng, R., Hu, J., Xia, W., Gao, T., Shen, A., Sun, Y., Fang, B., & Hu, D. (2025). AnyTouch: Learning unified static-dynamic representation across multiple visuo-tactile sensors. *International Conference on Learning Representations (ICLR 2025)*. arXiv: https://arxiv.org/abs/2502.12191
TacQuad dataset (fine subset; GelSight Mini, DIGIT, DuraGel), Hugging Face: https://huggingface.co/datasets/xxuan01/TacQuad
