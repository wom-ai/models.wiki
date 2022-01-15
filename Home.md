Welcome to the models wiki!

### Tensorflow V1 modified version
* https://github.com/wom-ai/models/wiki
### Trouble Shooting
* CPU Out of Memory Issue
  * CPU-OOM occurs after about 4 day training of MobilenetV3
  * `htop` show memory usage slighly increases
  * Memory Leak from `tensorflow`
### Reference
### Accuracy Evaluation
* Cannot reproduce mAP scores for ssd_mobilenetv2 model
  * https://github.com/tensorflow/models/issues/6636
  * https://www.gitmemory.com/issue/tensorflow/models/6636/505741335
* Tensorflow/models uses COCO 90 class ids although COCO has only 80 categories
  * https://stackoverflow.com/questions/50665110/tensorflow-models-uses-coco-90-class-ids-although-coco-has-only-80-categories

### Trained Models
* [frozen_model_ssdlite_mobilenet_v3_large_300x300_coco.tar.gz](https://drive.google.com/file/d/17vrBDTD5XzogVpC-cl1FHw85qw1zuT5q/view?usp=sharing)

