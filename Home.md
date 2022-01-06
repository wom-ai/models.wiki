Welcome to the models wiki!

### Tensorflow V1 modified version
* https://github.com/wom-ai/models/wiki
### Reference
### Accuracy Evaluation
* Cannot reproduce mAP scores for ssd_mobilenetv2 model
  * https://github.com/tensorflow/models/issues/6636
  * https://www.gitmemory.com/issue/tensorflow/models/6636/505741335
* Tensorflow/models uses COCO 90 class ids although COCO has only 80 categories
  * https://stackoverflow.com/questions/50665110/tensorflow-models-uses-coco-90-class-ids-although-coco-has-only-80-categories